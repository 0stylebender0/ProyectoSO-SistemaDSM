# Manual de usuario

## 1. Propósito y forma de uso

El sistema permite que aplicaciones en distintos procesos compartan regiones lógicas de memoria. Cada región tiene un dueño y un identificador; otros nodos la adjuntan y leen o escriben sus datos. Las páginas se transfieren cuando hacen falta y MSI mantiene la coherencia.

Este manual cubre la instalación, la consola, las cuatro aplicaciones de la API pública y las consultas. Todos los comandos de terminal se escriben en **Bash dentro de Linux**, desde la raíz del repositorio. En Windows, abra Ubuntu en WSL2. Los bloques indicados como comandos de consola se escriben dentro de `dsm_node`, sin anteponer `./build/`.

Cada instancia de `dsm_app`, `dsm_array`, `dsm_matrix` o `dsm_validate` **ya inicia su propio nodo**. No ejecute además `dsm_node` con la misma configuración: ambos intentarían utilizar el mismo puerto. El cliente `dsm_status` solo consulta y no se incorpora como participante.

## 2. Instalación y primera comprobación

Necesita Linux x86-64, compilador C++17, Bash, Binutils y Python 3. En Ubuntu/Debian:

```sh
sudo apt update
sudo apt install build-essential python3 git
git clone https://github.com/0stylebender0/ProyectoSO-SistemaDSM.git
cd ProyectoSO-SistemaDSM
bash build_manual.sh
bash test_manual.sh
```

La compilación termina con `Compilacion completada.`. La prueba completa termina con:

```text
PASS: 16 | FAIL: 0 | SKIP: 0 | Total: 16
```

Si ya tiene el repositorio, entre a su carpeta y ejecute los dos scripts; no necesita clonarlo de nuevo. La [guía de compilación](build.md) explica los productos generados y cómo enlazar otra aplicación.

## 3. Preparar configuraciones locales

Para los ejemplos de dos procesos, cree los archivos siguientes una sola vez. A será la semilla en TCP 27400 y B utilizará TCP 27410. Cada uno tiene 16 MiB y heartbeat UDP efímero:

```sh
cat > /tmp/dsm-A.conf <<'EOF'
[general]
node_name=A
memory_size=16777216
page_size=4096
[network]
bind_address=127.0.0.1
tcp_port=27400
heartbeat_port=0
[discovery]
bootstrap_nodes=
node_addresses=
[heartbeat]
interval_ms=1000
timeout_ms=5000
[network_workers]
worker_count=2
max_connections=64
[paging]
request_timeout_ms=5000
EOF

sed -e 's/^node_name=A$/node_name=B/' \
    -e 's/^tcp_port=27400$/tcp_port=27410/' \
    -e 's/^bootstrap_nodes=$/bootstrap_nodes=127.0.0.1:27400/' \
    /tmp/dsm-A.conf > /tmp/dsm-B.conf
```

No cambie el archivo de A mientras su proceso está activo esperando que eso cambie su configuración: se lee al inicializar. Para reiniciar una prueba, cierre ambas aplicaciones y vuelva a iniciarlas.

| Parámetro | Qué controla |
|---|---|
| `node_name` | Nombre legible. La identidad real es el `NodeId`, generado al iniciar. |
| `memory_size` | Capacidad virtual local en bytes; no es la suma de RAM física de los equipos. |
| `page_size` | Página DSM en bytes. Debe ser igual entre participantes, potencia de dos y múltiplo de la página del SO. |
| `bind_address` | Dirección local de escucha y dirección anunciada. Use `127.0.0.1` para localhost y la IPv4 real para máquinas distintas. |
| `tcp_port` | Descubrimiento, transferencia, coherencia y consultas. Debe estar libre por instancia. |
| `heartbeat_port` | Puerto UDP. Cero solicita uno efímero; para máquinas distintas conviene fijarlo y abrirlo en el firewall. |
| `bootstrap_nodes` | Semilla `host:puerto_TCP`; vacío en el primer nodo. |
| `node_addresses` | Otras semillas, separadas por coma; se prueban al incorporarse si una dirección falla. |
| `interval_ms`, `timeout_ms` | Intervalo del heartbeat y umbral de sospecha. `UNAVAILABLE` llega tras timeout más un intervalo. |
| `worker_count`, `max_connections` | Hilos de red por grupo y límite de conexiones. |
| `request_timeout_ms` | Plazo de solicitudes internas de páginas y control. No aumenta la duración de las aplicaciones. |

La configuración distribuida `config/dsm.conf` usa 100 MiB, TCP 27400 y UDP efímero. Su `bind_address=0.0.0.0` sirve para pruebas locales, pero anuncia loopback: para varias máquinas use la plantilla remota.

## 4. Consola administrativa

Abra dos terminales en la carpeta del proyecto. En la primera:

```sh
./build/dsm_node --config /tmp/dsm-A.conf
```

En la segunda:

```sh
./build/dsm_node --config /tmp/dsm-B.conf
```

Cuando aparezca la lista de comandos, escriba dentro de cualquiera de las consolas:

```text
nodes
nodes --active
memory
memory --global
pages
pages --global
stats
stats --global
history
info
```

| Comando | Interpretación |
|---|---|
| `nodes` | Participantes conocidos, dirección, estado y tiempo desde el último contacto. |
| `nodes --active` | Excluye los `UNAVAILABLE`; incluye los `SUSPECT`. |
| `memory` / `memory --global` | Capacidad configurada y reservada; páginas asignadas y libres. |
| `pages` / `pages --global` | Registros de páginas y estados I, S y M, localmente o por participante. |
| `stats` / `stats --global` | Fallos, transferencias, tráfico e invalidaciones. |
| `history` | Incorporaciones, salidas y cambios de disponibilidad registrados localmente. |
| `info` | Configuración, identidad, puertos y resumen local. |
| `quit` | Cierre ordenado de esa consola. |

Iniciar la consola sin `--demo-app` no crea datos por sí solo: es normal que `pages` esté vacío. Para un ejercicio automático con datos y secuencia de incorporación A, B, C, A, cierre estas consolas y ejecute:

```sh
bash scripts/demo_local.sh
```

Esta demo utiliza la aplicación interna del nodo; las aplicaciones de las secciones siguientes usan la API pública.

## 5. Compartir un número entre dos aplicaciones

Cierre las consolas anteriores para liberar sus puertos. En la terminal A:

```sh
./build/dsm_app /tmp/dsm-A.conf
```

A crea una página, escribe **42** y muestra `Nodo:` y `Region:`. Mantenga esa terminal abierta sin presionar Enter. En B sustituya `REGION_ID` y `OWNER_ID` por esos números, respectivamente:

```sh
./build/dsm_app /tmp/dsm-B.conf REGION_ID OWNER_ID
```

B debe imprimir:

```text
Valor remoto: 42
Nuevo valor: 43
```

Cuando B termine, vuelva a A y presione Enter. A debe imprimir `Valor final: 43`, liberar la región y cerrar. Después de cada ejecución puede comprobar `echo $?`; cero indica éxito. Los identificadores cambian al repetir la prueba: no reutilice los de una ejecución anterior.

## 6. Arreglo con suma remota

En A, cree 256 enteros y deje 60 segundos para conectar B:

```sh
./build/dsm_array /tmp/dsm-A.conf --create 256 60000
```

Copie `region=` y `owner=` de la salida. Antes de terminar la espera, ejecute en B:

```sh
./build/dsm_array /tmp/dsm-B.conf --attach REGION_ID OWNER_ID 256
```

El arreglo contiene los números del 1 al 256. Ambos calculan **32896**. B escribe ese resultado en una casilla adicional después del arreglo, y A debe terminar con:

```text
[array] final result=32896
```

B también informa `faults=` y `transfers=`. El número exacto depende de la ejecución. La casilla del resultado está en la posición 256; no se sobrescribe el primer elemento. Si A imprime cero como resultado final, B no escribió el resultado antes del cierre o la operación falló; revise los errores de B.

## 7. Matriz con suma por fila y total remoto

En A:

```sh
./build/dsm_matrix /tmp/dsm-A.conf --create 4 4 60000
```

La matriz contiene 1 a 16 en orden por filas. Mantenga A activo y ejecute en B con los identificadores recién impresos:

```sh
./build/dsm_matrix /tmp/dsm-B.conf --attach REGION_ID OWNER_ID 4 4
```

Las sumas esperadas son:

| Fila, desde cero | Valores | Suma |
|---:|---|---:|
| 0 | 1, 2, 3, 4 | 10 |
| 1 | 5, 6, 7, 8 | 26 |
| 2 | 9, 10, 11, 12 | 42 |
| 3 | 13, 14, 15, 16 | 58 |
| Total | 1 a 16 | 136 |

B escribe **136** en una casilla adicional después de la matriz. A debe terminar con `[matrix] final total=136`. La matriz se almacena como un arreglo de enteros de 64 bits; B debe usar las mismas dimensiones que A.

### Tiempo disponible para conectar otro proceso

`dsm_array` y `dsm_matrix` aceptan como máximo **60000 ms** en el argumento opcional `hold-ms`. Un valor como `300000` produce `hold-ms demasiado grande`. `request_timeout_ms` del `.conf` no modifica este límite. Prepare la terminal B y use 60000; vuelva a crear la región si se vence el tiempo. Para una práctica sin límite de espera por Enter, use `dsm_app`; para una validación de hasta diez minutos, `dsm_validate` admite `--hold-ms 600000`.

## 8. Validación con varias páginas e hilos

Una comprobación local de cuatro páginas, dos hilos y una región:

```sh
./build/dsm_validate /tmp/dsm-A.conf --pages 4 --threads 2 --regions 1 --seed 424242
```

La aplicación escribe un patrón determinista, verifica sus bytes, calcula checksums y muestra las páginas verificadas. El éxito se indica con `[validate] RESULT OK` y código 0. Para comparar la misma región entre nodos, todos deben utilizar la misma semilla. Los checksums de regiones distintas no tienen por qué coincidir, porque el patrón incluye el identificador de región.

Para la validación final reproducible de cuatro nodos:

```sh
bash scripts/demo_final.sh
echo $?
```

La demo realiza tres fases:

1. A, B y C crean una región cada uno, con cuatro páginas y dos hilos. D observa. Compara 12 observaciones de checksum: cada región se ve desde cuatro nodos.
2. Mata a D con `SIGKILL`, comprueba su detección y muestra una consulta global parcial con tres respuestas de cuatro nodos conocidos.
3. Inicia D2 con identidad nueva, verifica las tres regiones y espera el cierre de los dueños.

La última salida debe incluir `Demo final completada` y `Checksums: 3 regiones, todos coincidentes.`. El código debe ser 0. D cae como observador para conservar los datos de los dueños. Esta prueba verifica reincorporación, no recuperación del contenido de un dueño perdido.

Por defecto utiliza TCP 28400, 28410, 28420 y 28430, y los UDP consecutivos. Si están ocupados, cierre la ejecución anterior o elija otra base que deje esos puertos libres:

```sh
bash scripts/demo_final.sh 29400
```

El script elimina sus archivos temporales al terminar. Para conservar la salida en otro lugar:

```sh
set -o pipefail
bash scripts/demo_final.sh 29400 2>&1 | tee /tmp/demo-final.log
```

## 9. Consultar un proceso en ejecución

Mientras A esté activo, abra otra terminal:

```sh
./build/dsm_status 127.0.0.1 27400 --nodes
./build/dsm_status 127.0.0.1 27400 --memory --pages --stats
./build/dsm_status 127.0.0.1 27400 --global
./build/dsm_status 127.0.0.1 27400 --global --all
```

El primer comando solo consulta la lista conocida. `--global` descubre participantes con `NODE_LIST_REQUEST` y consulta a cada uno con `STATUS_REQUEST`. Sin secciones explícitas muestra memoria, páginas y estadísticas; `--all` añade historial y nodos. `--global --nodes` sirve para comprobar participantes que respondieron, sin agregar los contadores de memoria o páginas.

| Salida | Significado |
|---|---|
| `global_partial=no` | Respondieron correctamente todos los participantes descubiertos. |
| `global_partial=si` | Falta al menos una respuesta o alguna fue inválida. |
| `global_nodes_known` | Participantes descubiertos en la consulta. |
| `global_nodes_responded` | Respuestas válidas utilizadas. |
| `global_nodes_unavailable` | Participantes no consultados correctamente; no equivale necesariamente a caídas confirmadas por heartbeat. |
| `NO CONSULTADO` | La fila se conserva con la causa y se excluye de los totales. |
| `total_*` | Suma de los valores locales de quienes respondieron. |

El código de salida de `dsm_status` es **0** para una consulta completa, **2** para una global parcial y **1** para errores de argumentos, descubrimiento o consulta inicial. Un código 2 no invalida las respuestas disponibles.

`memory_reserved` representa una reserva de direcciones virtuales; `memory_pages_used` cuenta páginas asignadas a regiones, incluidas las adjuntas, aunque no se hayan traído a RAM. Los totales de páginas cuentan copias locales: una página lógica compartida por tres nodos puede aparecer tres veces. No son métricas de consumo físico único ni snapshots simultáneos de todo el cluster.

### Exportar un informe HTML

Ejecute el binario por su ruta absoluta desde una carpeta de evidencias fuera del repositorio:

```sh
DSM_STATUS_BIN="$PWD/build/dsm_status"
mkdir -p /tmp/dsm-informes
cd /tmp/dsm-informes
"$DSM_STATUS_BIN" 127.0.0.1 27400 --global --all --html
```

Se genera `dsm-global-127.0.0.1-27400.html`. Ábralo con un navegador; `--open` solicita abrirlo con `xdg-open` si hay escritorio disponible. El mismo nombre se sobrescribe al repetir la consulta: renómbrelo si necesita conservar varias mediciones. Regrese a la carpeta del proyecto antes de continuar con comandos relativos.

## 10. Uso en dos o más computadoras

Compile la misma revisión en cada equipo y use la IPv4 que los otros puedan alcanzar. Cada participante necesita un puerto TCP y otro UDP de entrada. No utilice `127.0.0.1` ni el `0.0.0.0` de la configuración local como dirección anunciada para un despliegue remoto.

La [guía multimáquina](remote.md) contiene los comandos para dos, tres y cuatro equipos, apertura de puertos, plantilla y comprobaciones. En WSL2, compruebe también el recorrido de red desde la otra computadora y las reglas de Windows; un acceso exitoso desde el propio host no demuestra conectividad bidireccional entre participantes.

## 11. Cierre y solución de problemas

En consola use `quit`; en `dsm_app`, termine B y después presione Enter en A. El arreglo, la matriz y la validación concluyen automáticamente tras su espera. No mate al dueño mientras otro nodo necesita devolverle páginas. `SIGKILL` se reserva para la prueba de caída y no constituye una salida limpia.

| Problema | Acción |
|---|---|
| `No such file or directory` al ejecutar un binario | Entre a la raíz y compile con `bash build_manual.sh`. |
| Error de `bind` o puerto ocupado | Cierre la instancia anterior o cambie el TCP y el UDP fijo de esa instancia. |
| B no encuentra la región | Confirme que A siga activo, que B se incorporó y que utiliza los IDs de la ejecución actual. |
| Error de página o tamaño incompatible | Iguale `page_size` en todos los nodos y use una configuración válida para el SO. |
| `hold-ms demasiado grande` | En arreglo/matriz el máximo es 60000; prepare B antes de iniciar A. |
| Suma remota correcta pero resultado final de A en cero | B terminó tarde o no escribió la casilla final; repita dentro del tiempo de A. |
| Nodo marcado caído aunque siga abierto | Revise UDP, dirección anunciada y `heartbeat_port`; un proceso pausado también deja de enviar heartbeat. |
| Consulta global parcial | Lea la fila `NO CONSULTADO`; compruebe proceso, TCP, UDP y tiempo de espera. |
| `shutdown` devuelve error de red | Termine consumidores antes del dueño y revise conectividad. En aplicaciones propias, conserve el runtime para reintentar el cierre. |

El sistema no conserva datos tras terminar los procesos y no recupera una región si desaparece su dueño. Su API no proporciona permisos de solo lectura, transacciones ni sincronización distribuida de operaciones compuestas. Para desarrollar otra aplicación consulte el [manual de API](api.md).
