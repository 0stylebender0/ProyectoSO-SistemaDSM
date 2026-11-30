# Guía de compilación y ejecución

## 1. Requisitos

- Linux x86-64; en Windows, utilizar una distribución Linux en WSL2.
- Compilador compatible con C++17, biblioteca estándar de C++, Bash y `ar` de Binutils.
- Herramientas habituales de GNU: `timeout`, `sed`, `grep` y `mktemp`.
- Python 3 para las pruebas de consola y aplicaciones.
- Sockets IPv4 TCP/UDP y soporte de `mmap`, `mprotect`, señales y semáforos POSIX.

En Ubuntu/Debian se pueden instalar las herramientas con:

```sh
sudo apt update
sudo apt install build-essential python3 git
```

Los comandos siguientes se ejecutan en Bash, desde la raíz del proyecto. En WSL2 conviene clonar dentro del sistema de archivos Linux, por ejemplo en `~/ProyectoSO-SistemaDSM`.

## 2. Obtener y compilar

```sh
git clone https://github.com/0stylebender0/ProyectoSO-SistemaDSM.git
cd ProyectoSO-SistemaDSM
bash build_manual.sh
```

El script compila con `-std=c++17 -Wall -Wextra -Wpedantic -pthread`, crea los objetos en `build/manual_obj/` y los reúne en `build/libdsm.a`. Luego enlaza las aplicaciones y las doce pruebas C++. No necesita CMake, paquetes de Python ni dependencias descargadas durante la compilación.

Se puede elegir otro compilador mediante `CXX`, si está instalado:

```sh
CXX=clang++ bash build_manual.sh
```

`CXX` es el nombre o la ruta de un ejecutable, no una cadena con opciones. El script actual no consume `CXXFLAGS` ni `LDFLAGS`. Para instrumentación, consulte [las instrucciones de sanitizers](testing.md#4-ejecución-con-asan-y-ubsan).

## 3. Productos generados

| Ruta | Uso |
|---|---|
| `build/libdsm.a` | Biblioteca estática para aplicaciones C++. |
| `build/dsm_node` | Nodo con consola administrativa y demo interna opcional. |
| `build/dsm_app` | Aplicación pública de un número: lectura 42 y escritura remota 43. |
| `build/dsm_array` | Arreglo de enteros y suma remota. |
| `build/dsm_matrix` | Matriz, sumas por fila y total remoto. |
| `build/dsm_validate` | Validación de varias páginas e hilos mediante patrón y checksum. |
| `build/dsm_status` | Cliente de consultas locales/globales y exportación HTML. |
| `build/test_*` | Doce ejecutables de pruebas C++. |

Los binarios no requieren instalación en el sistema. Las rutas de configuración se resuelven respecto al directorio desde donde se ejecuta el comando.

## 4. Comprobar la instalación

```sh
bash test_manual.sh
```

El resumen correcto es:

```text
PASS: 16 | FAIL: 0 | SKIP: 0 | Total: 16
```

Si falta Python 3 se omiten tres grupos y el script devuelve error: una suite incompleta no se considera aprobada. Los scripts crean procesos y puertos temporales; evite ejecutar dos suites o demos simultáneamente con los mismos puertos.

Para repetir una parte:

```sh
./build/test_api ./build/dsm_app
./build/test_global
./build/test_heartbeat
./build/test_release
python3 tests/test_apps.py ./build/dsm_array ./build/dsm_matrix
bash scripts/demo_final.sh
```

## 5. Ejecutar y enlazar aplicaciones

```sh
./build/dsm_node --config config/dsm.conf --name A
```

Escriba `info` o `nodes` en la consola y `quit` para salir. Para compartir datos entre dos nodos, siga el [manual de usuario](manual_usuario.md). Para varias máquinas, siga la [guía remota](remote.md).

Una aplicación externa se compila sin incluir cabeceras internas:

```sh
g++ -std=c++17 -Iinclude apps/dsm_app.cpp build/libdsm.a -pthread -o /tmp/dsm_app
/tmp/dsm_app config/dsm.conf
```

El orden de enlace importa: el archivo fuente u objeto de la aplicación va antes de `libdsm.a`. Para un proyecto ubicado en otra carpeta, use las rutas absolutas a `include/` y a la biblioteca. Véase el [manual de API](api.md).

## 6. Revisión de entrega

```sh
git diff --check
bash build_manual.sh
bash test_manual.sh
git status --short
```

`build/` está ignorado por Git. Los registros de evidencia se guardan explícitamente bajo `docs/evidence/`; los informes HTML y las configuraciones personales deben guardarse fuera del repositorio. No se deben agregar binarios, direcciones particulares ni salidas temporales a la entrega.
