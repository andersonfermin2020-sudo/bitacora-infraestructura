# Spanning Tree Protocol: PVST+, Rapid PVST+ y MST

Serie de tres laboratorios sobre Spanning Tree Protocol en una red conmutada de seis switches Cisco, organizada en núcleo, distribución y acceso, con enlaces redundantes. Cada laboratorio usa la misma topología con una versión distinta del protocolo, para observar qué cambia entre versiones y qué no.

Este documento es el índice de la serie y su síntesis: explica las tres versiones, resume lo que se observó en cada laboratorio y los compara. El detalle de comandos, capturas y análisis está en el README de cada carpeta.

## Contenido

1. [Visión general de la serie](#1-visión-general-de-la-serie)
2. [La topología común](#2-la-topología-común)
3. [Qué problema resuelve STP](#3-qué-problema-resuelve-stp)
4. [Las tres versiones](#4-las-tres-versiones)
5. [Tabla comparativa](#5-tabla-comparativa)
6. [Resultados de los laboratorios](#6-resultados-de-los-laboratorios)
7. [Cuándo usar cada versión](#7-cuándo-usar-cada-versión)
8. [Lecciones de la serie](#8-lecciones-de-la-serie)
9. [Referencia rápida](#9-referencia-rápida)
10. [Limitaciones comunes](#10-limitaciones-comunes)
11. [Estructura del repositorio](#11-estructura-del-repositorio)

---

## 1. Visión general de la serie

| Laboratorio | Protocolo | Qué demuestra | Detalle |
|---|---|---|---|
| 1 | PVST+ | El algoritmo base: elección del root, roles, bloqueo de bucles, falla y un árbol por VLAN | [README](STP_%28PVST+%29/README.md) |
| 2 | Rapid PVST+ (RPVST+) | Que el árbol no cambia, pero la reconvergencia pasa de segundos a milisegundos si los enlaces están bien configurados | [README](STP_%28RPVST+%29/README.md) |
| 3 | MST | Que las VLAN pueden agruparse en instancias, con un árbol por instancia en lugar de uno por VLAN | [README](STP_%28MSTP%29/README.md) |

Los laboratorios se leen en ese orden: cada uno parte del anterior y se apoya en lo que ya se explicó.

## 2. La topología común

Dos switches de núcleo unidos por dos enlaces paralelos, dos de distribución en malla completa con el núcleo y dos de acceso con dos subidas cada uno hacia la distribución. El router se conecta a SW-CORE1 y cuatro equipos finales cuelgan de los switches de acceso.

![Topología común, captura del laboratorio MSTP](STP_%28MSTP%29/capturas/01-topologia-gns3.png)

*Topología común a los tres laboratorios (captura del laboratorio MSTP).*

Entre switches hay diez enlaces. En cada árbol, cinco forman el árbol (seis switches tienen N − 1 = 5 enlaces activos) y los demás quedan bloqueados en uno de sus extremos. Esa cuenta sirvió de comprobación en todos los laboratorios.

La tabla de cableado completa está en el README de cada laboratorio.

## 3. Qué problema resuelve STP

Un bucle en una red de capa 2 hace que las tramas circulen indefinidamente, porque no tienen TTL. Las redes con enlaces redundantes necesitan un mecanismo que mantenga los enlaces físicos pero deje activo solo un camino lógico sin bucles. STP lo hace construyendo un árbol y bloqueando el resto.

### El algoritmo (igual en las tres versiones)

STP toma tres decisiones en orden, y cada una depende de la anterior:

1. Elegir el **root bridge**.
2. Elegir el **root port** de cada switch que no es root.
3. Elegir el **designated port** de cada enlace. Los puertos restantes quedan bloqueados.

En cualquier decisión se aplican, en este orden y solo si hay empate, estos criterios:

1. Root Bridge ID más bajo.
2. Costo de ruta más bajo hacia el root.
3. Bridge ID más bajo del switch que emite el BPDU.
4. Port ID más bajo del puerto que emite el BPDU.

El Bridge ID se compone de la prioridad, un identificador (VLAN o instancia) y la MAC. Como la prioridad se evalúa antes que la MAC, bajar la prioridad de un switch vence a cualquier desempate por MAC.

**Esto es lo que no cambia entre versiones.** Las tres eligen los mismos roots, root ports y bloqueos si reciben la misma información. Lo que cambia es cómo se llega a ese resultado y cómo se organizan los árboles.

## 4. Las tres versiones

### 4.1 PVST+

Es el modo por defecto de los switches Cisco. Ejecuta **una instancia de STP por VLAN**, con el comportamiento del STP clásico (IEEE 802.1D) en cada una. Con una sola VLAN equivale al STP original, y la salida lo confirma con `Spanning tree enabled protocol ieee`.

- **Cómo abre un puerto:** con temporizadores. Un puerto que pasa de bloqueado a reenvío recorre Listening (15 s) y Learning (15 s). El switch espera sin preguntar a nadie, porque es la única forma de asegurar que no se forma un bucle.
- **Cómo detecta una falla indirecta:** esperando el Max Age (20 s) sin recibir BPDU.
- **Árboles:** uno por VLAN, lo que permite repartir carga con root distintos.

### 4.2 Rapid PVST+ (RPVST+)

Es la implementación de Cisco de RSTP (IEEE 802.1w, que se incorporó después al estándar 802.1D), con una instancia por VLAN. Se activa con `spanning-tree mode rapid-pvst` y la salida muestra `protocol rstp`. Usa el mismo algoritmo, pero cambia el mecanismo para pasar a reenvío:

- **Proposal/agreement.** En lugar de esperar, un switch propone a su vecino activar un enlace. El vecino bloquea temporalmente sus otros puertos (el *sync*), responde con un *agreement* y el enlace pasa a reenvío al instante. La negociación se repite hacia abajo, switch por switch.
- **Roles y estados.** Se añade el rol **Alternate**: un camino de respaldo hacia el root, ya calculado y bloqueado, que reemplaza al root port sin esperar. Los estados se reducen a tres: Discarding, Learning y Forwarding.
- **Tipos de enlace.** La negociación solo funciona en enlaces punto a punto (`P2p`). Si el switch deduce un enlace compartido (`Shr`), vuelve a los temporizadores.
- **Puertos Edge.** Los puertos de equipos finales (PortFast) pasan directo a reenvío.
- **Detección de fallas.** Cada switch genera sus propios BPDU, y da por perdido a un vecino tras tres hellos sin recibirlo, en lugar de esperar el Max Age.

### 4.3 MST

Es el estándar abierto IEEE 802.1s (integrado después en 802.1Q), y se activa con `spanning-tree mode mst`. Funciona sobre RSTP: los roles, los estados, el proposal/agreement, los tipos de enlace y los puertos Edge son los mismos. Lo nuevo es cómo se agrupan las VLAN:

- **Instancias.** Un árbol agrupa varias VLAN. La instancia 0 (IST) existe siempre y recibe las VLAN no asignadas; las instancias 1 en adelante las crea el administrador.
- **Región.** Los switches que comparten instancias deben tener idénticos el nombre, la revisión y el mapeo de VLAN a instancia (que se compara mediante un *digest*). Si uno difiere, ese switch pasa a ser otra región sin avisar.
- **Un solo BPDU por enlace** que lleva la información de todas las instancias.
- **Max hops.** Un contador de saltos (20 por defecto) reemplaza al Max Age.
- **Costo largo.** Un enlace de 10 Mbps vale 2.000.000, frente a 100 en el método corto de PVST+ y RPVST+.

## 5. Tabla comparativa

| Aspecto | PVST+ | RPVST+ | MST |
|---|---|---|---|
| Origen | Cisco | Cisco (basado en 802.1w) | Estándar IEEE 802.1s |
| Árboles | Uno por VLAN | Uno por VLAN | Uno por instancia (agrupa VLAN) |
| Línea de `show spanning-tree` | `protocol ieee` | `protocol rstp` | Una sección por instancia (`MST0`, `MST1`, ...) |
| Estados | Blocking, Listening, Learning, Forwarding | Discarding, Learning, Forwarding | Discarding, Learning, Forwarding |
| Rol Alternate | No (non-designated) | Sí | Sí |
| Cómo pasa a reenvío | Temporizadores | Proposal/agreement | Proposal/agreement |
| Falla directa con alterno disponible | 30 s (valor teórico) | Milisegundos (medido: unos 6 ms) | Milisegundos (medido: de 1 a 30 ms; un puerto tardó 1,2 s) |
| Falla indirecta | Hasta 50 s (valor teórico) | Hasta unos 6 s (valor teórico, tres hellos) | Hasta unos 6 s (valor teórico, tres hellos) |
| BPDU | Uno por VLAN y enlace | Uno por VLAN y enlace | Uno por enlace |
| Costo de un enlace de 10 Mbps | 100 | 100 | 2.000.000 |
| Reparto de carga | Por VLAN | Por VLAN | Por instancia |
| Carga en la CPU | Crece con el número de VLAN | Crece con el número de VLAN | Crece con el número de instancias |
| Configuración adicional | Prioridad por VLAN | Tipo de enlace y puertos Edge | Región idéntica y mapeo de VLAN |
| Error típico | Mezclar modos | Enlaces en half-duplex | Un switch con la región distinta |
| Árbol resultante | Igual | Igual | Igual |

Los tiempos de falla indirecta no se probaron en los laboratorios: se citan como valores teóricos del protocolo. Los de falla directa de RPVST+ y MST se midieron desde un solo switch (ver limitaciones).

## 6. Resultados de los laboratorios

### 6.1 PVST+

- Con la configuración por defecto, el root lo decide la **MAC más baja** y quedó en un switch de acceso (SW-ACC1). Fijar la prioridad en el núcleo coloca el root donde conviene y hace el árbol predecible.
- Los cuatro criterios de desempate se vieron funcionar en la red real, incluido el Port ID en los enlaces paralelos.
- La caída de **un solo enlace** reorganizó buena parte del árbol: SW-DIST1 pasó de ser un switch central a una hoja colgada de SW-CORE2.
- Con una segunda VLAN con otro root, **8 de los 10 enlaces cambiaron de estado** entre una VLAN y la otra. Con un solo árbol, 5 de 10 enlaces llevaban tráfico; con dos VLAN, 9 de 10.
- Prueba central: un mismo puerto tiene estados opuestos según la VLAN.
- El tiempo de recuperación citado (30 s) es el valor teórico.

### 6.2 RPVST+

- Al pasar de PVST+ a RPVST+ **el árbol no cambió**: mismos roots, root ports y bloqueos.
- Los enlaces aparecían como compartidos (`Shr`) porque las interfaces emuladas vienen en half-duplex, lo que impide la negociación rápida. Se corrigió con `spanning-tree link-type point-to-point` en los diez enlaces entre switches.
- Los puertos de las PC se configuraron como Edge con PortFast.
- Ante la falla del mismo enlace, SW-DIST1 recalculó su árbol en **unos 6 ms**, según su registro, con el alterno tomando el relevo al instante.
- En la recuperación, el antiguo root port se bloqueó antes de activar el nuevo camino (`blocked by re-root`): el principio de *bloquear antes de abrir*.
- La falla afectó de forma distinta a cada VLAN: en la VLAN 10 el árbol casi no cambió, porque el enlace ya estaba bloqueado en ella.

### 6.3 MST

- Cuatro VLAN en **dos instancias** (VLAN 10 y 20 en una, VLAN 30 y 40 en otra), cada una con su propio root.
- La región se verificó con el digest, que coincidió entre los switches comparados.
- Sin prioridades configuradas, el root de las tres instancias resultó ser SW-ACC1 por su MAC. Hubo que fijar las prioridades en todas las instancias, incluida la 0.
- Un mismo puerto físico reenvía en una instancia y bloquea en otra, lo que da reparto de carga por instancia.
- Para equilibrar también la capa de acceso hizo falta bajar la prioridad de SW-DIST2 en una instancia: con costos iguales, desempata la prioridad antes que la MAC.
- Ante la falla, reaccionaron las instancias 0 y 1 y la 2 quedó intacta, porque el enlace apagado era un alterno en ella. SW-DIST1 reasignó su root port en aproximadamente 1 ms y negoció con el acceso en unos 30 ms, salvo un puerto que tardó 1,2 s (causa sin determinar).

## 7. Cuándo usar cada versión

Esta sección es una guía general y no se deduce de los laboratorios, que se hicieron en una sola topología emulada.

| Escenario | Opción habitual |
|---|---|
| Red pequeña o heredada, solo con equipos Cisco y pocas VLAN | PVST+ puede bastar, aunque reconverge lento |
| Red solo Cisco que necesita reconvergencia rápida y control del árbol por VLAN | RPVST+ |
| Muchas VLAN, o equipos de distintos fabricantes | MST, por ser estándar y por agrupar VLAN en pocas instancias |

Y con una condición común a las versiones rápidas: los enlaces entre switches deben ser punto a punto (full-duplex en equipos reales) y los puertos de equipos finales deben configurarse como Edge.

## 8. Lecciones de la serie

- **Sin diseño, el resultado es impredecible.** El root lo decide la MAC más baja y puede acabar en un switch de acceso. En las tres versiones hay que fijar las prioridades.
- **El algoritmo es el mismo; cambia cómo se aplica.** Las tres versiones eligen igual los roots, root ports y bloqueos. La diferencia es el tiempo de convergencia y la organización de los árboles.
- **La velocidad de RSTP depende de la configuración.** Con enlaces compartidos, vuelve a los temporizadores. Fue la sorpresa principal del laboratorio de RPVST+.
- **Bloquear antes de abrir.** El proposal/agreement evita los bucles sin esperar, porque ningún puerto reenvía hasta que se cierran los caminos alternativos.
- **El estado es por VLAN o instancia, no por puerto.** Un mismo puerto puede reenviar unas VLAN y bloquear otras, y eso permite repartir carga.
- **Un enlace se bloquea de un solo lado.** El extremo con peor Bridge ID es el que queda bloqueado, y el otro aparece como designado y reenviando.
- **Prioridad antes que MAC.** Cuando los costos empatan, bajar la prioridad de un switch decide el camino. Así se equilibraron los accesos en PVST+ y en MST.
- **Predecir antes de verificar.** En cada laboratorio se anticipó el resultado con el algoritmo y se comprobó en los equipos. Es la forma de saber que se entiende el protocolo y no solo que se obtuvo un resultado.
- **Una falla afecta de forma distinta a cada árbol.** Depende de si el enlace caído formaba parte de la VLAN o la instancia.

## 9. Referencia rápida

### Cómo leer la salida de `show spanning-tree`

| Columna | Valores |
|---|---|
| Role | `Root`, `Desg` (designado), `Altn` (alterno), `Back` (respaldo) |
| Sts | `FWD` (reenvío), `BLK` (bloqueado o Discarding), `LIS` (Listening), `LRN` (Learning) |
| Type | `P2p` (punto a punto), `Shr` (compartido), `Edge` (puerto de borde), `Peer(STP)` (vecino con STP clásico) |

### Comandos

| Función | Comando |
|---|---|
| Modo PVST+ | `spanning-tree mode pvst` |
| Modo RPVST+ | `spanning-tree mode rapid-pvst` |
| Modo MST | `spanning-tree mode mst` |
| Prioridad por VLAN | `spanning-tree vlan 10 priority 4096` |
| Región MST | `spanning-tree mst configuration`, y dentro `name`, `revision` e `instance 1 vlan 10,20` |
| Prioridad por instancia | `spanning-tree mst 1 priority 4096` |
| Enlace punto a punto | `spanning-tree link-type point-to-point` |
| Puerto de borde | `spanning-tree portfast` |
| Redetectar vecinos | `clear spanning-tree detected-protocols` |
| Ver el árbol | `show spanning-tree` (PVST+ y RPVST+), `show spanning-tree mst` (MST) |
| Ver la región y su digest | `show spanning-tree mst configuration` y `show spanning-tree mst configuration digest` |
| Ver el modo | `show spanning-tree summary` |
| Registro con milisegundos | `service timestamps debug datetime msec` |
| Depurar PVST+ y RPVST+ | `debug spanning-tree events` |
| Depurar MST | `debug spanning-tree mstp roles` y `debug spanning-tree mstp proposals` |

La depuración de eventos en modo MST imprime poco, por lo que se usaron las variantes propias de MST.

## 10. Limitaciones comunes

- **Los tiempos se midieron desde un solo switch.** No hay una medición de extremo a extremo con tráfico, que no fue posible por la saturación del equipo de pruebas.
- **Los tiempos de PVST+ y los de falla indirecta son valores teóricos**, no medidos.
- **Es una sola topología emulada.** Las conclusiones sobre cuándo usar cada versión son generales y no surgen de comparar redes distintas.
- **Artefactos del emulador:** los enlaces en half-duplex por defecto (que obligó a forzar el tipo de enlace) y el ruido de los puertos sin cable en los registros.
- **No se probó la interoperabilidad** entre regiones MST ni con equipos de otros fabricantes, ni la mezcla de modos entre switches.
- **El router y los equipos finales no participaron en las pruebas.** STP se demuestra sin enrutar entre VLAN.
- **PVST+ y RPVST+ son variantes de Cisco.** La parte del árbol por VLAN es específica de ese fabricante; el resto de los conceptos pertenece a los estándares IEEE.
- **Los costos de MST (2.000.000) no son comparables con los de PVST+ y RPVST+ (100).** Usan escalas distintas, aunque la proporción entre enlaces es la misma.

## 11. Estructura del repositorio

```
STP/
├── README.md
├── STP_(PVST+)/
│   ├── README.md
│   ├── Lab_PVST+.gns3project
│   └── capturas/        (33 imágenes)
├── STP_(RPVST+)/
│   ├── README.md
│   ├── Lab_RPVST+.gns3project
│   └── capturas/        (17 imágenes)
└── STP_(MSTP)/
    ├── README.md
    ├── Lab_MSTP.gns3project
    └── capturas/        (22 imágenes)
```

Cada laboratorio se puede reproducir de forma independiente importando su proyecto en GNS3 (menú File, Import portable project) y siguiendo la sección de reproducción de su README.

### Posibles ampliaciones

Temas que quedan fuera de esta serie y que complementarían el estudio de STP: protecciones como BPDU Guard, Root Guard y Loop Guard, la agregación de enlaces con EtherChannel y el comportamiento de STP en redes con varias regiones MST.
