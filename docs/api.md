# Manual de la API pública C++

## 1. Interfaz y contrato

La cabecera para consumidores es `include/dsm.hpp`; su implementación está en `src/dsm.cpp`. Se enlaza `build/libdsm.a` con `-pthread`. Las aplicaciones `dsm_app`, `dsm_array`, `dsm_matrix` y `dsm_validate` incluyen únicamente esta cabecera del proyecto.

Hay un runtime por proceso. `DSM::initialize()` prepara el hilo inicial, la memoria, las señales, el pager y los servicios TCP/UDP. `DSM::shutdown()` debe ejecutarse en ese mismo hilo, después de reunir los hilos adicionales y destruir sus guardias `DSMThread`.

La interfaz final usa copias acotadas `read()` y `write()`. No implementa `data()`, `as<T>()` ni `DSM::register_thread()`. La guardia implementada es `DSMThread`. `READ` y `WRITE` existen en el enum, pero se rechazan: solo `READ_WRITE` está soportado. Esta decisión evita prometer permisos por región que MSI todavía no impone.

## 2. Tipos públicos

| Tipo | Campos o valores | Significado |
|---|---|---|
| `DSMRegionId`, `DSMNodeId` | Alias de `uint64_t` | Identificadores lógicos; no son direcciones de memoria. |
| `DSMAccess` | `READ`, `WRITE`, `READ_WRITE` | Solo `READ_WRITE` es válido al crear. |
| `DSMNodeInfo` | `id`, `node_name`, `ip_address`, `tcp_port`, `heartbeat_port`, `memory_size`, `page_size` | Identidad, endpoints y capacidad de un participante. No incluye estado de heartbeat. |
| `DSMRegionInfo` | `id`, `owner_id`, `size`, `page_size` | Descriptor de una región. |
| `DSMStatistics` | Véase la tabla siguiente | Snapshot de contadores y ocupación locales. |
| `DSMRegion` | Handle copiable | Acceso a una región propia o adjuntada. |
| `DSMThread` | Guardia no copiable | Registro temporal de un hilo para la pila alternativa y el tratamiento de fallos. |

| Campo de `DSMStatistics` | Interpretación |
|---|---|
| `pages_owned` | Páginas asignadas a regiones propias. |
| `pages_shared` | Páginas locales en estado compartido. |
| `page_faults` | Fallos procesados por el pager. |
| `coalesced_faults` | Fallos concurrentes que reutilizan una resolución pendiente. |
| `page_requests` | Solicitudes de página registradas. |
| `page_transfers` | Transferencias de página registradas. |
| `bytes_sent`, `bytes_received` | Tráfico contabilizado por pager y red. |
| `invalidations_sent`, `invalidations_received` | Invalidaciones enviadas y recibidas. |

Estos valores pertenecen al runtime local. `get_statistics()` no ejecuta una consulta global. Los totales de `dsm_status --global` son sumas de valores locales, sin deduplicación de páginas lógicas.

## 3. Clase `DSM`

Todas sus funciones son estáticas. Una operación exitosa normalmente establece `last_error()` en `SUCCESS`; consulte el error inmediatamente después de la llamada que se desea comprobar.

| Firma | Comportamiento |
|---|---|
| `DSMError initialize(const std::string& config_path)` | Carga y valida la configuración, reserva memoria e inicia los servicios. Una segunda inicialización devuelve `ALREADY_INITIALIZED`. |
| `DSMRegion create_region(std::size_t size, DSMAccess access = DSMAccess::READ_WRITE)` | Crea una región propia y redondea su tamaño hacia arriba a páginas completas. Cero bytes es inválido. Devuelve un handle inválido al fallar. |
| `DSMRegion attach_region(DSMRegionId region_id, DSMNodeId owner_id)` | Consulta al dueño conocido y reserva una representación local. Si ya está adjuntada, reutiliza el handle local y comprueba el dueño. Los datos se solicitan bajo demanda. |
| `DSMError release_region(DSMRegionId region_id)` | Libera la región propia o desadjunta la copia remota. Invalida todas las copias locales del handle al completar. |
| `DSMError shutdown()` | Libera regiones, detiene servicios y señales y libera memoria. Sin runtime devuelve `SUCCESS`; debe llamarse desde el hilo de inicialización. |
| `DSMStatistics get_statistics()` | Snapshot de estadísticas locales. |
| `DSMNodeInfo get_local_node()` | Identidad y puertos reales del nodo local. |
| `std::vector<DSMNodeInfo> get_nodes()` | Nodos conocidos, incluido el local; puede incluir participantes caídos. No equivale a `nodes --active`. |
| `std::vector<DSMRegionInfo> get_regions()` | Regiones propias y copias remotas ya adjuntadas, ordenadas por identificador. |
| `std::vector<DSMRegionInfo> get_remote_regions(DSMNodeId owner_id)` | Regiones propias de ese dueño, filtradas y ordenadas. Consulta TCP al par; para el dueño local utiliza la tabla local. |
| `DSMError last_error()` | Último código de error del hilo llamante. |
| `std::string last_error_message()` | Descripción del último error de ese hilo. |

Las consultas requieren un runtime inicializado. Al fallar pueden devolver estructuras con ceros o vectores vacíos; compruebe `last_error()`. Una lista vacía con `SUCCESS` significa que la consulta se completó sin elementos, no un error.

### Liberación y cierre

La aplicación debe detener sus accesos a una región antes de liberarla y coordinar el cierre con sus consumidores remotos. Desadjuntar una copia devuelve datos modificados mediante `PAGE_RELEASE`. Liberar en el dueño invalida copias y elimina su descriptor; no convierte sus handles remotos en un mecanismo de notificación.

El pager limpia las páginas liberadas y fusiona rangos libres contiguos para reutilizarlos. Una región nueva recibe un identificador nuevo. Si `release_region()` falla por una operación pendiente o por red, no se debe asumir que la región quedó liberada: conserve el identificador, lea el error y coordine el reintento.

`shutdown()` devuelve `BUSY` mientras haya guardias `DSMThread` o llamadas que no concluyen dentro del plazo. Si no puede devolver una región remota, puede devolver `NETWORK_ERROR` y conservar el runtime para reintentar. Un cierre fallido puede haber liberado otras regiones; no es una transacción que restaure todo el estado anterior.

## 4. Clase `DSMRegion`

| Firma | Resultado |
|---|---|
| `DSMRegion()` | Handle vacío. |
| `DSMRegionId get_id() const` | Identificador; cero para un handle vacío. |
| `std::size_t get_size() const` | Tamaño asignado, redondeado; cero para un handle vacío. |
| `bool read(std::size_t offset, void* buffer, std::size_t size) const` | Copia `size` bytes de la región hacia el buffer. |
| `bool write(std::size_t offset, const void* buffer, std::size_t size)` | Copia `size` bytes del buffer hacia la región. |
| `bool valid() const` | Indica si el handle local sigue activo. No comprueba conectividad ni existencia remota. |

`offset` y `size` están expresados en **bytes**. El rango completo debe caber en `get_size()` y el buffer debe ser válido para el tamaño indicado. Un buffer nulo con tamaño distinto de cero es rechazado. El usuario conserva la responsabilidad sobre la memoria del buffer.

Las operaciones devuelven `false` por handle inválido, rango incorrecto o fallo de paginación. No garantizan una copia atómica de toda la región ni deshacen bytes ya escritos si una página posterior falla. Para compartir objetos use representaciones de datos acordadas, como enteros de tamaño fijo o arreglos de bytes; no copie `std::string`, punteros o estructuras con direcciones del proceso como si fueran datos portables.

Copiar un `DSMRegion` comparte su estado. Destruir un handle no libera la región. Una liberación exitosa o un cierre exitoso invalidan todas sus copias locales. `get_id()` y `get_size()` pueden conservar los metadatos de un handle invalidado; compruebe `valid()` y el resultado de cada acceso.

## 5. Hilos

El hilo que llama a `initialize()` queda preparado automáticamente. Cada hilo adicional crea y destruye su guardia en ese mismo hilo:

```cpp
std::thread worker([region]() mutable {
    DSMThread guard;
    if (!guard.valid()) {
        std::cerr << DSM::last_error_message() << '\n';
        return;
    }
    uint64_t value = 7;
    if (!region.write(0, &value, sizeof(value))) {
        std::cerr << DSM::last_error_message() << '\n';
    }
});
worker.join(); // La guardia ya fue destruida; ahora se puede liberar/apagar.
```

Este fragmento presupone un runtime inicializado y un `region` válido; requiere `<thread>`, `<iostream>` y `<cstdint>`. Los errores pertenecen a cada hilo: comunique explícitamente al principal el resultado de los workers si debe decidir el éxito de la aplicación.

MSI da coherencia de páginas; no ofrece un mutex distribuido ni hace atómica una secuencia de lectura, cálculo y escritura. Los hilos del mismo proceso deben coordinar accesos conflictivos. Entre procesos se debe acordar un protocolo de aplicación. No se debe mover una guardia a otro hilo ni cerrar el runtime con workers activos. `SIGUSR1` queda reservado para el mecanismo interno; no sustituya los manejadores de señales durante el uso de DSM.

## 6. Errores

| `DSMError` | Situación |
|---|---|
| `SUCCESS` | Operación completada. |
| `INITIALIZATION_ERROR` | Configuración o preparación inicial inválida. |
| `OUT_OF_MEMORY` | Reserva o creación de región sin capacidad suficiente; también se utiliza al fallar la creación interna. |
| `INVALID_REGION` | Región desconocida, tamaño cero, identificadores o rango de copia inválidos. |
| `INVALID_ACCESS` | Modo distinto de `READ_WRITE`. |
| `NETWORK_ERROR` | Fallo de consulta, transferencia o devolución por red. |
| `NODE_UNAVAILABLE` | Dueño desconocido o no disponible en consultas que lo comprueban explícitamente. |
| `PAGE_FAULT_ERROR` | Falló un acceso acotado o la preparación del hilo. |
| `INTERNAL_ERROR` | Valor definido en la interfaz; no representa una garantía de diagnóstico exhaustivo. |
| `NOT_INITIALIZED` | Operación que requiere runtime antes de inicializar o después de cerrar. |
| `ALREADY_INITIALIZED` | Inicialización repetida. |
| `BUSY` | Ciclo de vida cambiando, región ocupada, guardias o llamadas pendientes. |
| `INVALID_THREAD` | `shutdown()` llamado desde otro hilo. |

El mismo problema remoto puede aparecer como `NETWORK_ERROR` en `attach_region()` o `release_region()`, y como `PAGE_FAULT_ERROR` durante `read()`/`write()`. Lea también `last_error_message()`; no suponga que cualquier caída siempre produce `NODE_UNAVAILABLE`.

## 7. Ejemplo completo local

Guarde este código fuera del repositorio como `/tmp/ejemplo_dsm.cpp`:

```cpp
#include "dsm.hpp"
#include <cstdint>
#include <iostream>

int main(int argc, char** argv) {
    if (argc != 2) return 1;
    if (DSM::initialize(argv[1]) != DSMError::SUCCESS) {
        std::cerr << DSM::last_error_message() << '\n';
        return 1;
    }
    auto region = DSM::create_region(sizeof(uint64_t));
    bool ok = region.valid();
    uint64_t written = 42, read_back = 0;
    if (ok) ok = region.write(0, &written, sizeof(written));
    if (ok) ok = region.read(0, &read_back, sizeof(read_back));
    if (!ok) std::cerr << DSM::last_error_message() << '\n';
    ok = ok && read_back == written;
    if (region.valid() &&
        DSM::release_region(region.get_id()) != DSMError::SUCCESS) {
        std::cerr << DSM::last_error_message() << '\n';
        ok = false;
    }
    if (DSM::shutdown() != DSMError::SUCCESS) {
        std::cerr << DSM::last_error_message() << '\n';
        ok = false;
    }
    if (ok) std::cout << "Valor verificado: " << read_back << '\n';
    return ok ? 0 : 1;
}
```

Compile y ejecute desde la raíz del proyecto, sin otra instancia usando los puertos de esa configuración:

```sh
g++ -std=c++17 -Iinclude /tmp/ejemplo_dsm.cpp build/libdsm.a -pthread -o /tmp/ejemplo_dsm
/tmp/ejemplo_dsm config/dsm.conf
```

Debe imprimir `Valor verificado: 42` y terminar con código 0. El ejemplo remoto completo está implementado en `apps/dsm_app.cpp` y se reproduce en el [manual de usuario](manual_usuario.md#5-compartir-un-número-entre-dos-aplicaciones).
