# Guía de despliegue multimáquina

Esta guía explica cómo ejecutar el sistema DSM en dos o más computadoras Linux, configurar direcciones y puertos, verificar regiones compartidas y consultar el estado global. Incluye pruebas de caída y reincorporación, aplicaciones de la API pública y ajustes de duración desde la terminal.

Cada participante ejecuta su propio proceso DSM. A inicia el sistema como semilla; B y C se incorporan por su dirección. Las direcciones se ingresan mediante variables para utilizar la red disponible en cada ejecución.

## 1. Topología y direcciones de red

| Nodo | Variable | TCP DSM | UDP heartbeat | Función |
|---|---|---:|---:|---|
| A | `IP_A` | 27400 | 27401 | Semilla y dueño de región. |
| B | `IP_B` | 27400 | 27401 | Participante y dueño de región. |
| C | `IP_C` | 27400 | 27401 | Participante y dueño de región; se utiliza para la prueba de caída. |

En cada equipo, consulte sus direcciones desde la terminal **Bash de Linux**:

```sh
ip -br -4 address
```

Identifique una IPv4 asignada al entorno donde corre DSM y alcanzable desde los otros equipos. No use loopback para comunicar computadoras distintas. Si hay varias interfaces, acuerde la dirección de la red común entre los participantes; no se elige automáticamente la primera dirección que aparezca.

Ingrese las direcciones actuales en la misma terminal donde ejecutará los comandos. `read` pregunta el valor: escriba la IPv4 correspondiente y presione Enter.

**En A:**

```bash
read -r -p "IPv4 actual de A (este equipo): " IP_A
```

**En B:**

```bash
read -r -p "IPv4 actual de A (semilla): " IP_A
read -r -p "IPv4 actual de B (este equipo): " IP_B
```

**En C:**

```bash
read -r -p "IPv4 actual de A (semilla): " IP_A
read -r -p "IPv4 actual de C (este equipo): " IP_C
```

Las variables se sustituyen en `--bind`, `--bootstrap`, las consultas y los archivos `.conf` de esta guía. En otra terminal deben ingresarse de nuevo las variables necesarias; no se comparten automáticamente entre terminales. Si cambia una IP, actualice su variable y regenere el `.conf` antes de iniciar el siguiente proceso: cambiar una variable no modifica un archivo ya creado ni un nodo en ejecución.

Los puertos pueden ser iguales porque son computadoras distintas. En localhost cada instancia sí necesita su propio puerto. Esta guía mantiene TCP 27400 y UDP 27401 en cada equipo remoto.

## 2. Preparación

Necesita Linux x86-64, Bash, un compilador C++17, Binutils y Python 3 para la suite completa. La instalación de herramientas se detalla en [build.md](build.md).

En **cada computadora**, abra una terminal Linux, entre a la carpeta del repositorio y compile la misma revisión:

```sh
./build_manual.sh
./test_manual.sh
```

La compilación actual utiliza estos scripts, sin CMake ni CTest. El resumen de aceptación de la suite es:

```text
PASS: 16 | FAIL: 0 | SKIP: 0 | Total: 16
```

Todos los participantes deben utilizar el mismo `page_size` (4096 en la configuración distribuida) y la misma versión de protocolo (6).

La red debe permitir **TCP 27400 y UDP 27401 entre todos los equipos, en ambos sentidos**. Descubrimiento, páginas, invalidaciones y consultas comparten el puerto TCP. El heartbeat utiliza UDP.

En equipos administrados con UFW, habilite los puertos de entrada:

```sh
sudo ufw allow 27400/tcp
sudo ufw allow 27401/udp
```

En otros firewalls aplique las reglas equivalentes. Si utiliza WSL2, una máquina virtual o un contenedor, compruebe también las reglas y el recorrido de red del host. La conectividad debe funcionar entre cada par de participantes, no solamente hacia la semilla.

Para cambiar los puertos del script utilice `--tcp-port` y `--heartbeat-port` en cada nodo, y actualice los puertos correspondientes en las semillas, consultas, archivos de configuración y reglas de firewall. Si omite `--heartbeat-port`, el script utiliza TCP más uno. En un despliegue remoto conviene usar un puerto UDP fijo; `heartbeat_port=0` solicita un puerto efímero y dificulta definir las reglas.

Si necesita comprobar la dirección y los puertos desde Linux:

```sh
ip -br -4 address
ss -lntup | grep -E '27400|27401'
```

Antes de iniciar DSM es normal que todavía no aparezca su listener. En WSL2 o virtualización, compruebe también la conectividad desde las otras computadoras y las reglas del host. `--bind` debe pertenecer al entorno Linux que ejecuta DSM y ser alcanzable desde sus pares; la IP de Windows y una IP interna de WSL no son intercambiables automáticamente.

## 3. Validación remota de tres nodos

Ejecute `scripts/demo_remote.sh` una vez en cada computadora. El script genera su configuración desde `config/remote-node.conf.template` y ejecuta `build/dsm_validate`. Cada proceso ya contiene los servicios DSM; otro `dsm_node` en los mismos puertos produciría un conflicto.

### 3.1 Computadora A: iniciar la semilla

```sh
bash scripts/demo_remote.sh \
    --name A \
    --bind "$IP_A" \
    --nodes 3 \
    --peers 2 \
    --hold-ms 300000
```

A inicia sin `--bootstrap` y sin `--node-addresses`: es el primer participante. En el código actual, una lista de `node_addresses` se trata como una lista de semillas a las que debe incorporarse; dejarla vacía evita que A intente unirse a un nodo que todavía no arrancó.

### 3.2 Computadora B

```sh
bash scripts/demo_remote.sh \
    --name B \
    --bind "$IP_B" \
    --bootstrap "$IP_A:27400" \
    --nodes 3 \
    --peers 2 \
    --hold-ms 300000
```

### 3.3 Computadora C

```sh
bash scripts/demo_remote.sh \
    --name C \
    --bind "$IP_C" \
    --bootstrap "$IP_A:27400" \
    --nodes 3 \
    --peers 2 \
    --hold-ms 300000
```

Inicie B y C después de A, dentro de los 30 segundos de espera de incorporación del script. `--hold-ms 300000` mantiene cada proceso activo durante **cinco minutos después de completar su validación**; no amplía el plazo inicial para iniciar los otros nodos.

| Parámetro | Valor y efecto |
|---|---|
| `--nodes 3` | Espera conocer tres participantes en total. |
| `--peers 2` | Verifica regiones de otros dos dueños. |
| `--hold-ms 300000` | Deja tiempo para consultas y la prueba de caída tras `RESULT OK`. |
| TCP / UDP | 27400 / 27401, valores predeterminados del script. |
| Regiones / páginas / hilos | Una región, cuatro páginas y dos hilos por dueño, valores predeterminados. |
| Semilla del patrón | La predeterminada del script, igual para todos los nodos. |

Cada equipo debe mostrar un checksum local, dos remotos y:

```text
[validate] RESULT OK
```

Compare por **identificador de región**: el checksum de la región de A debe coincidir cuando lo leen A, B y C; lo mismo para cada una de las otras regiones. Los checksums de regiones diferentes pueden ser distintos.

### 3.4 Ejecución con dos computadoras

Con dos equipos utilice `--nodes 2 --peers 1` en ambos. Ingrese las variables de A y B según la sección 1 y ejecute primero A:

```sh
# En A.
bash scripts/demo_remote.sh \
    --name A --bind "$IP_A" \
    --nodes 2 --peers 1 --hold-ms 300000
```

Después, en B:

```sh
# En B.
bash scripts/demo_remote.sh \
    --name B --bind "$IP_B" --bootstrap "$IP_A:27400" \
    --nodes 2 --peers 1 --hold-ms 300000
```

Cada nodo verifica su región y la del otro participante. La consulta global completa debe informar dos nodos conocidos y dos respuestas. Para incorporar más dueños, ajuste en todos `--nodes` al total y `--peers` al número de otros dueños cuyas regiones se verificarán. Un observador con cero regiones no cuenta como dueño para `--peers`.

## 4. Consultas locales y globales

Abra otra terminal en una computadora con los binarios compilados. Ingrese allí `IP_A` con el `read` de la sección 1 y consulte a A:

```sh
./build/dsm_status "$IP_A" 27400 --nodes
./build/dsm_status "$IP_A" 27400 --global
./build/dsm_status "$IP_A" 27400 --global --pages --stats
```

En la ejecución de tres nodos, la consulta global debe incluir:

```text
global_nodes_known=3
global_nodes_responded=3
global_nodes_unavailable=0
global_partial=no
```

También puede consultar directamente a B o C, ingresando primero `IP_B` o `IP_C` con `read` en esa terminal:

```sh
./build/dsm_status "$IP_B" 27400 --global
./build/dsm_status "$IP_C" 27400 --global
```

Los totales suman valores locales de quienes respondieron. Las páginas compartidas pueden contarse varias veces, una por copia local; no son páginas lógicas únicas ni una medida de RAM física residente.

## 5. Caída de C y reincorporación

Para comprobar la detección de indisponibilidad, termine C mientras A y B permanecen activos. C posee una región: al finalizar abruptamente su proceso se pierde ese dueño. La sección 5.4 presenta una variante con un observador sin regiones propias para mantener disponibles las regiones de los dueños.

### 5.1 Identificar y terminar el proceso de C

En una segunda terminal de la computadora C:

```sh
pgrep -af '[d]sm_validate'
```

Identifique el PID de la instancia de `dsm_validate` que desea terminar. Si hay más de una instancia, contraste el archivo de configuración que aparece en la línea con el que imprimió el script al arrancar. Sustituya `PID_C` por el PID actual:

```sh
kill -9 PID_C
```

El PID cambia al repetir la prueba. Utilice el que obtuvo de la instancia actual, no uno tomado de una captura anterior.

### 5.2 Comprobar la consulta parcial

Espere alrededor de seis segundos: el timeout predeterminado es 5000 ms y se añade un intervalo de heartbeat de 1000 ms para declarar `UNAVAILABLE`. Consulte desde una terminal donde A siga activo:

```sh
./build/dsm_status "$IP_A" 27400 --global
```

Mientras A y B continúen vivos, se espera:

```text
global_nodes_known=3
global_nodes_responded=2
global_nodes_unavailable=1
global_partial=si
```

C debe figurar como `NO CONSULTADO`. El cliente devuelve código **2** para una consulta global parcial; esto permite conservar los resultados disponibles. Las consultas completas devuelven 0 y los errores iniciales devuelven 1.

### 5.3 Volver a incorporar C

Antes de que termine la espera de A y B, repita en C el comando completo de la sección 3.3. La nueva instancia debe descubrir A y B, crear una región nueva y verificar las regiones disponibles de esos dos dueños.

El proceso reiniciado recibe otro `NodeId`; no restaura la región anterior de C. A y B pueden conservar la identidad antigua como caída y agregar la nueva, por lo que una consulta posterior puede seguir siendo parcial, ahora con tres respuestas y cuatro identidades conocidas. Los procesos A y B ya terminaron su fase de checksum: su permanencia de cinco minutos no inicia otra validación automática de la región nueva de C.

La reincorporación crea una identidad y regiones nuevas; no recupera los datos de la región anterior de C. Para iniciar una ejecución con tres identidades conocidas, finalice los procesos y vuelva a iniciar A, B y C.

### 5.4 Variante con un observador sin regiones propias

Para probar una caída manteniendo las regiones de A, B y C, utilice un cuarto equipo D como observador. Inicie una ejecución nueva de los dueños con los comandos de la sección 3, cambiando `--nodes 3` por `--nodes 4` y conservando `--peers 2`. El observador verifica a los tres dueños y no crea regiones.

En D, ingrese las direcciones y arranque dentro del plazo de incorporación de los dueños:

```bash
read -r -p "IPv4 actual de A (semilla): " IP_A
read -r -p "IPv4 actual de D (este equipo): " IP_D
bash scripts/demo_remote.sh \
    --name D --bind "$IP_D" --bootstrap "$IP_A:27400" \
    --nodes 4 --peers 3 --regions 0 --hold-ms 300000 \
    --config-out /tmp/d.conf
```

Cuando todos indiquen `RESULT OK`, identifique el PID del ejecutable de D con `pgrep -af '[d]sm_validate'`, contrastando `/tmp/d.conf`, y termine solamente ese proceso con `kill -9 PID_D`. Tras el umbral de heartbeat, una consulta global a A debe informar cuatro identidades conocidas, tres respuestas y resultado parcial.

Vuelva a ejecutar el comando de D antes de que termine la espera de los dueños. La nueva instancia debe verificar las tres regiones. La identidad anterior puede permanecer como caída y mantener parcial una consulta posterior. Compare los checksums por región antes y después de la reincorporación.

El mismo flujo está automatizado para procesos en una sola máquina en `scripts/demo_final.sh`. La ejecución remota requiere comprobar además las direcciones y los puertos entre equipos.

## 6. Preparar las aplicaciones públicas con `/tmp/a.conf` y `/tmp/b.conf`

Después de terminar la validación de tres nodos, cierre sus procesos antes de ejecutar otra aplicación en los mismos puertos. Las siguientes pruebas utilizan A como creador y B como adjunto. Cada aplicación inicia su propio nodo DSM.

Genere `/tmp/a.conf` en A y `/tmp/b.conf` en B a partir de `config/dsm.conf`. Ambos archivos deben conservar el mismo tamaño de página. La configuración de A deja vacías sus semillas y la de B apunta a A.

### 6.1 Configuración en A

Desde la raíz del repositorio, en A y con `IP_A` definida según la sección 1:

```sh
sed -E \
    -e '/^[[:space:]]*node_name[[:space:]]*=/d' \
    -e '/^\[general\]$/a node_name=A' \
    -e "s/^[[:space:]]*bind_address[[:space:]]*=.*/bind_address=$IP_A/" \
    -e 's/^[[:space:]]*tcp_port[[:space:]]*=.*/tcp_port=27400/' \
    -e 's/^[[:space:]]*heartbeat_port[[:space:]]*=.*/heartbeat_port=27401/' \
    -e 's/^[[:space:]]*bootstrap_nodes[[:space:]]*=.*/bootstrap_nodes=/' \
    -e 's/^[[:space:]]*node_addresses[[:space:]]*=.*/node_addresses=/' \
    config/dsm.conf > /tmp/a.conf
```

### 6.2 Configuración en B

Desde la raíz del repositorio, en B y con `IP_A` e `IP_B` definidas según la sección 1:

```sh
sed -E \
    -e '/^[[:space:]]*node_name[[:space:]]*=/d' \
    -e '/^\[general\]$/a node_name=B' \
    -e "s/^[[:space:]]*bind_address[[:space:]]*=.*/bind_address=$IP_B/" \
    -e 's/^[[:space:]]*tcp_port[[:space:]]*=.*/tcp_port=27400/' \
    -e 's/^[[:space:]]*heartbeat_port[[:space:]]*=.*/heartbeat_port=27401/' \
    -e "s/^[[:space:]]*bootstrap_nodes[[:space:]]*=.*/bootstrap_nodes=$IP_A:27400/" \
    -e 's/^[[:space:]]*node_addresses[[:space:]]*=.*/node_addresses=/' \
    config/dsm.conf > /tmp/b.conf
```

Cada archivo está en su propia computadora. A y B mantienen TCP 27400 y UDP 27401 porque tienen IP distintas. Compruebe los archivos con `cat /tmp/a.conf` en A y `cat /tmp/b.conf` en B.

## 7. Aplicación de un número

Primero en A:

```sh
./build/dsm_app /tmp/a.conf
```

A muestra el valor 42 y los campos `Nodo:` y `Region:`. Manténgalo abierto sin presionar Enter. En B, sustituya `REGION_ID` por `Region:` y `OWNER_ID` por `Nodo:`:

```sh
./build/dsm_app /tmp/b.conf REGION_ID OWNER_ID
```

B debe leer 42, escribir 43 y terminar. Después presione Enter en A: debe mostrar `Valor final: 43` y cerrar. Los identificadores cambian en cada ejecución.

## 8. Aplicación del arreglo de 256 elementos

Primero en A:

```sh
./build/dsm_array /tmp/a.conf --create 256 60000
```

Copie `region=` y `owner=`. Antes de que termine el minuto, ejecute en B:

```sh
./build/dsm_array /tmp/b.conf --attach REGION_ID OWNER_ID 256
```

Los elementos contienen 1 a 256 y la suma es **32896**. B debe mostrar `sum=32896` y `wrote=32896`. Cuando termine la espera, A debe mostrar:

```text
[array] final result=32896
```

El resultado se escribe en una **casilla adicional al final del arreglo**, posición 256. Los 256 elementos originales se conservan.

## 9. Aplicación de la matriz 4×8

Cree una matriz de **4 filas y 8 columnas**. Primero en A:

```sh
./build/dsm_matrix /tmp/a.conf --create 4 8 60000
```

Con los nuevos identificadores y antes de que venza la espera, ejecute en B:

```sh
./build/dsm_matrix /tmp/b.conf --attach REGION_ID OWNER_ID 4 8
```

La matriz contiene 1 a 32 en orden por filas:

| Fila, desde cero | Valores | Suma |
|---:|---|---:|
| 0 | 1 a 8 | 36 |
| 1 | 9 a 16 | 100 |
| 2 | 17 a 24 | 164 |
| 3 | 25 a 32 | 228 |
| Total | 1 a 32 | **528** |

B debe mostrar `total=528` y `wrote=528`. A debe terminar con:

```text
[matrix] final total=528
```

El total se devuelve en una casilla adicional después de las 32 posiciones de datos. Si B muestra la suma correcta pero A termina con cero, revise si la escritura se completó antes del cierre del dueño y si hubo errores de acceso.

## 10. Cambiar la duración y ampliar los límites desde la terminal

### 10.1 Elegir cuánto permanece abierta la aplicación

La duración se expresa en **milisegundos**: `60000` es un minuto, `300000` son cinco minutos y `600000` son diez minutos.

| Programa | Dónde se cambia la espera | Límite original |
|---|---|---|
| `scripts/demo_remote.sh` | Argumento `--hold-ms`; por ejemplo, `--hold-ms 300000`. El script tiene además el valor predeterminado `hold_ms=5000`. | Lo valida `apps/dsm_validate.cpp`: hasta 600000 ms. |
| `dsm_array` | Último argumento de `--create`: `--create 256 60000`. | `apps/dsm_array.cpp`: comparación `hold_ms > 60000`. |
| `dsm_matrix` | Último argumento de `--create`: `--create 4 8 60000`. | `apps/dsm_matrix.cpp`: comparación `hold_ms > 60000`. |
| `dsm_app` | Presionar Enter en el creador para finalizar. | No tiene argumento `hold-ms`. |

En la demo de tres nodos ya se usan cinco minutos mediante `--hold-ms 300000`; para ese valor no hace falta modificar el código. En cambio, poner `300000` directamente en el arreglo o la matriz originales produce `hold-ms demasiado grande`: primero se debe ampliar su validación de máximo.

Los ejemplos de las secciones 8 y 9 usan `60000` para funcionar con el código original. Tras el ajuste siguiente puede cambiar ese último argumento a `300000`.

### 10.2 Ampliar el máximo del arreglo y la matriz a diez minutos

Los archivos que se modifican son **`apps/dsm_array.cpp` y `apps/dsm_matrix.cpp`**. La sección correspondiente es:

```cpp
if (create && hold_ms > 60000) throw std::invalid_argument("hold-ms demasiado grande");
```

Desde la raíz del repositorio, localice las líneas:

```sh
grep -n 'hold_ms >' apps/dsm_array.cpp apps/dsm_matrix.cpp
```

Para permitir esperas de hasta `600000` ms, ejecute:

```sh
sed -i 's/hold_ms > 60000)/hold_ms > 600000)/' \
    apps/dsm_array.cpp apps/dsm_matrix.cpp
```

Compruebe el cambio y **recompile**:

```sh
grep -n 'hold_ms >' apps/dsm_array.cpp apps/dsm_matrix.cpp
./build_manual.sh
```

La comparación debe quedar como `hold_ms > 600000` en los dos archivos. Este cambio amplía el máximo aceptado: **no fija automáticamente una espera de diez minutos**. La duración efectiva sigue siendo el argumento que pase al ejecutar la aplicación. Repetir el `sed` no agrega otro cero porque el patrón incluye el paréntesis de cierre.

Aplique el mismo ajuste y recompilación en los equipos que vayan a usar esta versión modificada. Cambiar el fuente sin recompilar deja el binario anterior con su límite de un minuto.

Ahora puede dejar A abierto **cinco minutos** para conectar B:

```sh
# En A: prueba del arreglo, ejecutar por separado de la matriz.
./build/dsm_array /tmp/a.conf --create 256 300000
```

O bien:

```sh
# En A: prueba de la matriz, una vez terminada la prueba anterior.
./build/dsm_matrix /tmp/a.conf --create 4 8 300000
```

Los comandos de B con `--attach` son los de las secciones 8 y 9; no reciben un argumento de espera. Utilice los identificadores impresos por la nueva instancia de A. Para dejar diez minutos utilice `600000` como último argumento, después de ampliar el límite.

Si desea volver al máximo original de un minuto:

```sh
sed -i 's/hold_ms > 600000)/hold_ms > 60000)/' \
    apps/dsm_array.cpp apps/dsm_matrix.cpp
./build_manual.sh
```

### 10.3 Dar más tiempo para iniciar los tres nodos

El tiempo de incorporación es distinto del tiempo que permanece abierto un nodo **después** de `RESULT OK`. En `scripts/demo_remote.sh` se pasan estas opciones al validador:

```sh
--membership-timeout-ms 30000
--verify-timeout-ms 30000
```

Si necesita más de 30 segundos para preparar los equipos, desde la raíz puede ampliar ambos plazos a cinco minutos:

```sh
sed -i \
    -e 's/--membership-timeout-ms 30000 /--membership-timeout-ms 300000 /' \
    -e 's/--verify-timeout-ms 30000 /--verify-timeout-ms 300000 /' \
    scripts/demo_remote.sh
```

Los espacios del patrón hacen que el comando cambie los valores originales sin agregar ceros si se repite. Compruebe el resultado:

```sh
grep -nE -- '--membership-timeout-ms|--verify-timeout-ms|hold_ms=' scripts/demo_remote.sh
```

Al ser un script Bash, este ajuste no requiere recompilar; se utiliza la próxima vez que lo lance. Hágalo en los equipos participantes que necesiten la espera ampliada. El validador admite hasta 600000 ms en estos dos plazos.

`request_timeout_ms` del `.conf` controla solicitudes internas de páginas/control. Modificarlo no amplía el `hold-ms` del arreglo o la matriz ni sustituye los plazos de incorporación y verificación de esta sección.

## 11. Consultas y evidencia de las aplicaciones

Mientras el dueño A esté activo, desde otra terminal con `IP_A` ingresada:

```sh
./build/dsm_status "$IP_A" 27400 --global --all
```

Para guardar HTML, inicie el bloque desde la raíz del proyecto:

```sh
DSM_STATUS_BIN="$PWD/build/dsm_status"
mkdir -p /tmp/dsm-informes
cd /tmp/dsm-informes
"$DSM_STATUS_BIN" "$IP_A" 27400 --global --all --html
```

El nombre generado es `dsm-global-<IP_A>-27400.html`, sustituyendo `<IP_A>` por la dirección consultada. Ábralo con un navegador o agregue `--open` si dispone de escritorio y `xdg-open`. Una consulta posterior sobre el mismo destino sobrescribe ese nombre: renombre el archivo para conservar distintas mediciones. Regrese a la carpeta del proyecto antes de ejecutar otros comandos relativos.

El cliente global comparte un plazo total de cinco segundos entre descubrimiento y consultas; no mantiene una tabla propia de heartbeat. La consola de `dsm_node` utiliza la disponibilidad local y los plazos de `NetworkManager`. Si ejecuta la consola en lugar de una aplicación, use su `.conf` y cierre antes la instancia anterior: no pueden compartir el mismo puerto.

Para la evidencia conserve la revisión de Git, IP y puertos, salida por nodo, los IDs de cada ejecución, checksums o sumas, consulta completa y parcial y códigos de salida. En el arreglo y la matriz, capture también el resultado final del dueño, no solamente el cálculo del adjunto.

## 12. Comprobaciones rápidas

| Situación | Qué revisar |
|---|---|
| A intenta unirse antes de que exista el cluster | A debe iniciar sin `--bootstrap` y sin lista de semillas `--node-addresses`. |
| Un nodo no alcanza tres participantes | Revise la conectividad e inicie los tres dentro del plazo de incorporación, o amplíelo según la sección 10.3. `hold-ms` se aplica después del éxito. |
| `bind` falla | Compruebe que la IPv4 pertenezca al equipo y que no siga otra aplicación usando TCP 27400 o UDP 27401. |
| Conexiones a `127.0.0.1` desde otra máquina | Configure la IPv4 alcanzable en `bind_address`; `0.0.0.0` anuncia loopback en esta implementación. |
| B no encuentra la región | Compruebe que A continúe vivo, la semilla, las IP y los identificadores recién impresos. |
| `hold-ms demasiado grande` en arreglo o matriz | El binario original admite 60000. Para cinco minutos amplíe el límite y recompile según la sección 10.2. |
| Un participante vivo aparece caído | Compruebe UDP 27401, pausas del proceso y conectividad bidireccional. |
| Consulta parcial después de reiniciar C | Puede conservarse la identidad anterior; el reinicio genera otro `NodeId`. |
| Un dueño cae | Su región anterior no se recupera; la reincorporación crea una nueva. |

Consulte [api.md](api.md) para desarrollar aplicaciones con la interfaz pública y el [manual de usuario](manual_usuario.md) para las operaciones generales y los ejemplos locales. Los comandos de esta guía se ejecutan sobre computadoras distintas, con una dirección alcanzable por participante.
