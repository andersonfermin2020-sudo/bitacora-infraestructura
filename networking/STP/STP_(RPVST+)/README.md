# Laboratorio STP: Rapid PVST+ (RPVST+) en una topología de tres capas

Segundo laboratorio de la serie sobre Spanning Tree Protocol. Se reutiliza la red de seis switches del laboratorio de PVST+ (núcleo, distribución y acceso, con enlaces redundantes) y se cambia el protocolo a Rapid PVST+. El laboratorio muestra qué cambia con RSTP (la velocidad de reconvergencia), qué no cambia (el árbol resultante) y qué condiciones necesita el protocolo para ser rápido: enlaces punto a punto y puertos de borde.

## Contenido

1. [Objetivo y alcance](#1-objetivo-y-alcance)
2. [Entorno](#2-entorno)
3. [Topología](#3-topología)
4. [Fundamentos de RSTP aplicados](#4-fundamentos-de-rstp-aplicados)
5. [Punto de partida](#5-punto-de-partida)
6. [Cambio de modo a Rapid PVST+](#6-cambio-de-modo-a-rapid-pvst)
7. [Tipo de enlace: de compartido a punto a punto](#7-tipo-de-enlace-de-compartido-a-punto-a-punto)
8. [Puertos de las PC: PortFast y puertos Edge](#8-puertos-de-las-pc-portfast-y-puertos-edge)
9. [Prueba de falla y recuperación](#9-prueba-de-falla-y-recuperación)
10. [Comparación entre PVST+ y RPVST+](#10-comparación-entre-pvst-y-rpvst)
11. [Conclusiones](#11-conclusiones)
12. [Limitaciones](#12-limitaciones)
13. [Estructura del repositorio y reproducción](#13-estructura-del-repositorio-y-reproducción)

---

## 1. Objetivo y alcance

El objetivo es comprobar en una red real emulada qué aporta RSTP frente al STP clásico, y no solo describirlo. Los puntos que se trabajan son cuatro:

- Verificar que el **árbol resultante no cambia** al pasar de PVST+ a RPVST+: los roles dependen del algoritmo y no de la versión del protocolo.
- Identificar y corregir lo que impide que RSTP converja rápido: los enlaces detectados como **compartidos**.
- Configurar los puertos de las PC como puertos de **borde (Edge)**.
- Repetir la **misma falla** del laboratorio de PVST+ y medir la reacción con los registros del switch, ya que a esta velocidad no se pueden capturar estados intermedios.

### Sobre Rapid PVST+

Rapid PVST+ es la implementación de Cisco de RSTP (IEEE 802.1w) con una instancia por VLAN. Se activa con `spanning-tree mode rapid-pvst` y `show spanning-tree` lo confirma con la línea `Spanning tree enabled protocol rstp`. En el laboratorio anterior esa misma línea decía `ieee`.

RSTP es compatible hacia atrás: un puerto que recibe BPDU del STP clásico (802.1D) de su vecino pasa a trabajar en modo de compatibilidad con él. Eso aparece en la salida de `show` como `Peer(STP)` y se observa en la sección 6.

## 2. Entorno

| Elemento | Detalle |
|---|---|
| Emulador | GNS3 |
| Switches | Cisco IOU/IOL de capa 2 (6 unidades) |
| Router | Cisco c2691 (forma parte de la topología, sin participar en las pruebas) |
| Equipos finales | 4 VPCS (sin participar en las pruebas) |
| Modo de STP | Rapid PVST+ (`rapid-pvst`) |
| Costo por interfaz | 100 (las interfaces Ethernet de IOU cuentan como 10 Mbps) |
| Dúplex de las interfaces | Half-duplex por defecto en el emulador (causa de los enlaces `Shr`, sección 7) |
| Base del proyecto | Copia del proyecto de PVST+, con la VLAN 10 y los troncales ya creados |

## 3. Topología

La topología física es idéntica a la del laboratorio de PVST+. Dos switches de núcleo unidos por dos enlaces paralelos, dos de distribución en malla completa con el núcleo y dos de acceso con dos subidas cada uno hacia la distribución. El router se conecta a SW-CORE1.

![Figura 01. Topología física en GNS3](capturas/01-topologia-gns3.png)

*Figura 01. Topología física en GNS3, con el título del lienzo "STP (RPVST+)".*

### Tabla de cableado

| Enlace | Extremo A | Extremo B |
|---|---|---|
| 1 | SW-CORE1 Et0/0 | SW-CORE2 Et0/0 |
| 2 | SW-CORE1 Et0/1 | SW-CORE2 Et0/1 |
| 3 | SW-CORE1 Et0/2 | SW-DIST1 Et0/0 |
| 4 | SW-CORE1 Et0/3 | SW-DIST2 Et0/0 |
| 5 | SW-CORE2 Et0/2 | SW-DIST1 Et0/1 |
| 6 | SW-CORE2 Et0/3 | SW-DIST2 Et0/1 |
| 7 | SW-DIST1 Et0/2 | SW-ACC1 Et0/0 |
| 8 | SW-DIST1 Et0/3 | SW-ACC2 Et0/0 |
| 9 | SW-DIST2 Et0/2 | SW-ACC1 Et0/1 |
| 10 | SW-DIST2 Et0/3 | SW-ACC2 Et0/1 |
| 11 | SW-ACC1 Et0/2 y Et0/3 | PC1 y PC2 |
| 12 | SW-ACC2 Et0/2 y Et0/3 | PC3 y PC4 |
| 13 | SW-CORE1 Et1/0 | R1 Fa0/0 |

Los diez enlaces entre switches siguen la misma regla de control que en PVST+: en cada árbol, cinco enlaces forman el árbol y el resto queda bloqueado en uno de sus extremos.

## 4. Fundamentos de RSTP aplicados

El algoritmo de elección (root bridge, root ports, designated ports) y los cuatro criterios de desempate son los mismos que en PVST+ y no se repiten aquí. Lo que cambia es el mecanismo para pasar de un estado a otro:

| Concepto | Qué aporta RSTP |
|---|---|
| Estados | Tres en lugar de cinco: Discarding, Learning y Forwarding. En la salida de Cisco, Discarding se muestra como `BLK`. |
| Roles | Se añade el rol **Alternate**: camino de respaldo hacia el root, ya calculado y bloqueado. Si el root port cae, el alterno lo reemplaza sin esperar temporizadores. |
| Proposal / agreement | Negociación entre dos switches vecinos para pasar un puerto a reenvío sin esperar. Un switch propone, el otro bloquea lo que podría crear un bucle (*sync*) y acepta. |
| Tipo de enlace | `P2p` (punto a punto) o `Shr` (compartido). La negociación solo se hace en enlaces `P2p`. El switch lo deduce del dúplex: full-duplex es `P2p`, half-duplex es `Shr`. |
| Puerto Edge | Puerto de un equipo final (PortFast): pasa directo a reenvío y no participa en la negociación. |
| Compatibilidad | Un puerto que recibe BPDU de STP clásico se pone en modo de compatibilidad (`Peer(STP)`). |

## 5. Punto de partida

El proyecto parte de la configuración final del laboratorio de PVST+, que se conserva sin cambios:

| Switch | Prioridad VLAN 1 | Prioridad VLAN 10 |
|---|---|---|
| SW-CORE1 | 4096 (root) | 8192 |
| SW-CORE2 | 8192 | 4096 (root) |
| SW-DIST2 | 32768 (defecto) | 16384 |
| SW-DIST1, SW-ACC1, SW-ACC2 | 32768 (defecto) | 32768 (defecto) |

Los puertos entre switches son troncales (en los de acceso, solo Et0/0 y Et0/1).

La Figura 02 muestra SW-CORE1 antes de cambiar el modo: protocolo `ieee` y los puertos todavía en `LIS` (Listening), es decir, la red aún estaba terminando de converger.

![Figura 02. SW-CORE1 en PVST+ antes del cambio](capturas/02-pvst-antes-core1-show.png)

*Figura 02. SW-CORE1 antes del cambio: `protocol ieee` y puertos en Listening. En la VLAN 10 el root es SW-CORE2 y Et0/1 está alterno.*

## 6. Cambio de modo a Rapid PVST+

El cambio se hace en los seis switches. El comando es el mismo en todos:

```
SW-CORE1# configure terminal
SW-CORE1(config)# spanning-tree mode rapid-pvst
SW-CORE1(config)# end
SW-CORE1# write memory
```

![Figura 03. Cambio de modo en SW-CORE1](capturas/03-cambio-modo-rapid-pvst-core1.png)

*Figura 03. Configuración de `spanning-tree mode rapid-pvst` en SW-CORE1 y guardado de la configuración.*

Después se comprobó en los seis switches que corrían en modo rapid-pvst con `show spanning-tree summary`.

### 6.1 Resultado

![Figura 04. SW-CORE1 en Rapid PVST+](capturas/04-rpvst-core1-show.png)

*Figura 04. SW-CORE1 con `protocol rstp`: los puertos están en reenvío sin haber pasado por Listening y la columna Type muestra `Shr Peer(STP)` en los puertos hacia otros switches.*

### 6.2 Análisis

- Los **roles no cambiaron**. SW-CORE1 sigue siendo root de la VLAN 1. En la VLAN 10 el root es SW-CORE2, con Et0/0 como root port y Et0/1 como alterno en SW-CORE1, igual que en PVST+. Cambiar de versión no cambia el árbol.
- La columna Type mostraba `Shr Peer(STP)` en los cuatro puertos hacia otros switches. Son dos señales distintas: `Peer(STP)` indica que el puerto detectó BPDU del STP clásico en el vecino, y `Shr` indica un enlace compartido. Ambas impiden que RSTP funcione a su velocidad. La sección 7 las resuelve.

## 7. Tipo de enlace: de compartido a punto a punto

### 7.1 El problema

RSTP solo hace la negociación *proposal/agreement* en enlaces punto a punto. Si el switch considera que el enlace es compartido (podría haber más de un equipo en el segmento), no se arriesga y vuelve a los temporizadores, con lo que la reconvergencia no sería más rápida que en PVST+.

El switch deduce el tipo del dúplex. En el emulador, las interfaces de los switches vienen en **half-duplex por defecto**, por lo que todos los enlaces aparecen como `Shr`. En equipos reales los enlaces entre switches son full-duplex y salen como `P2p` sin configurar nada. Esto es un artefacto del emulador y no del diseño.

### 7.2 Solución probada en un solo enlace

En lugar de depender del dúplex se declara el tipo de enlace de forma explícita con `spanning-tree link-type point-to-point`. Se probó primero en el enlace SW-CORE1 Et0/2 con SW-DIST1 Et0/0, en **ambos extremos**, porque la negociación necesita que los dos puertos sean punto a punto.

```
SW-DIST1# configure terminal
SW-DIST1(config)# interface ethernet0/0
SW-DIST1(config-if)# spanning-tree link-type point-to-point
SW-DIST1(config-if)# end
SW-DIST1# write memory
```

![Figura 05. Configuración del tipo de enlace en SW-DIST1](capturas/05-link-type-dist1-config.png)

*Figura 05. `spanning-tree link-type point-to-point` en la interfaz Et0/0 de SW-DIST1.*

![Figura 06. SW-DIST1 con Et0/0 en P2p](capturas/06-link-type-dist1-show.png)

*Figura 06. SW-DIST1: Et0/0 pasa a `P2p`. En la VLAN 1 es el root port y en la VLAN 10 es el alterno bloqueado.*

![Figura 07. SW-CORE1 con Et0/2 en P2p](capturas/07-link-type-core1-show.png)

*Figura 07. SW-CORE1: Et0/2 pasa a `P2p` en las dos VLAN. `Peer(STP)` ya no aparece en ningún puerto.*

El comando se aplica a la interfaz y no a una VLAN, así que el cambio vale para todos los árboles. Los roles y estados no cambiaron: el tipo de enlace no modifica el árbol, solo cómo reconverge.

`Peer(STP)` desapareció sin necesidad de forzar la redetección de protocolos (`clear spanning-tree detected-protocols`). Lo más probable es que fuera la detección heredada de cuando los vecinos aún estaban en PVST+, pero la causa exacta no se aisló.

### 7.3 Extensión a todos los enlaces entre switches

Con el comportamiento confirmado, se aplicó con `interface range` a todos los puertos que conectan switches:

| Switch | Interfaces |
|---|---|
| SW-CORE1, SW-CORE2, SW-DIST1, SW-DIST2 | `ethernet0/0 - 3` |
| SW-ACC1, SW-ACC2 | `ethernet0/0 - 1` |

```
SW-CORE1# configure terminal
SW-CORE1(config)# interface range ethernet0/0 - 3
SW-CORE1(config-if-range)# spanning-tree link-type point-to-point
SW-CORE1(config-if-range)# end
SW-CORE1# write memory
```

Se dejaron fuera Et1/0 de SW-CORE1 (hacia el router) y los puertos de las PC, que reciben otro tratamiento.

![Figura 08. Tipo de enlace en todo el rango de SW-CORE1](capturas/08-link-type-core1-rango.png)

*Figura 08. Configuración en el rango `ethernet0/0 - 3` de SW-CORE1.*

![Figura 09. SW-CORE2 con todos sus enlaces en P2p](capturas/09-link-type-core2-show.png)

*Figura 09. SW-CORE2: sus cuatro puertos hacia otros switches aparecen como `P2p` en las dos VLAN. Los puertos Et1/0 en adelante siguen como `Shr` porque no tienen cable.*

### 7.4 Análisis

- Los diez enlaces entre switches quedan como punto a punto, que es la condición para que la negociación funcione en cada salto.
- Los roles de SW-CORE2 siguen siendo los mismos: root port Et0/0 y alterno Et0/1 en la VLAN 1, y root de la VLAN 10.
- Forzar el tipo de enlace es una solución para el emulador. En un equipo real el mismo resultado se obtiene con full-duplex.

## 8. Puertos de las PC: PortFast y puertos Edge

Un puerto con una PC detrás no puede formar un bucle, porque no hay otro switch al otro lado. RSTP lo aprovecha con el tipo **Edge**: el puerto pasa directo a reenvío, no participa en la negociación y, si sube o baja, no genera un aviso de cambio de topología. En Cisco se activa con PortFast.

```
SW-ACC1# configure terminal
SW-ACC1(config)# interface range ethernet0/2 - 3
SW-ACC1(config-if-range)# spanning-tree portfast
SW-ACC1(config-if-range)# end
SW-ACC1# write memory
```

![Figura 10. PortFast en SW-ACC1](capturas/10-portfast-acc1-config.png)

*Figura 10. Configuración de PortFast en los puertos de las PC de SW-ACC1. IOS advierte que solo debe usarse con un único host y que no tiene efecto en puertos troncales.*

![Figura 11. SW-ACC2 con puertos Edge](capturas/11-portfast-acc2-show.png)

*Figura 11. SW-ACC2: Et0/2 y Et0/3 aparecen como `Shr Edge`. Et0/0 y Et0/1 siguen como `P2p`.*

La columna Type muestra `Shr Edge` por el half-duplex. No afecta, porque un puerto Edge no negocia y el tipo de enlace no le influye. La verificación de que solo los puertos de las PC son Edge (y no las subidas) está en la Figura 14.

## 9. Prueba de falla y recuperación

Se repite la falla del laboratorio de PVST+: apagar el enlace entre SW-CORE1 y SW-DIST1 desde SW-DIST1 (Et0/0), que era el root port de SW-DIST1 en la VLAN 1.

### 9.1 Método de medición

En PVST+ no se pudo medir la convergencia con un ping continuo, porque el equipo de pruebas se saturaba con los nodos encendidos. En RSTP, además, la reconvergencia dura fracciones de segundo y ya no es posible capturar un estado intermedio (`LIS`, `LRN`) como en la Figura 18 de aquel laboratorio.

Por eso se mide con los registros del switch: se activa la marca de tiempo con milisegundos y la depuración de eventos de STP. La diferencia entre el primer y el último evento da la duración del proceso.

```
SW-DIST1(config)# service timestamps debug datetime msec
SW-DIST1(config)# end
SW-DIST1# debug spanning-tree events
SW-DIST1# configure terminal
SW-DIST1(config)# interface ethernet0/0
SW-DIST1(config-if)# shutdown
```

### 9.2 Detección y reacción

![Figura 12. Registro de SW-DIST1 durante la falla](capturas/12-falla-debug-dist1.png)

*Figura 12. Registro de eventos de STP en SW-DIST1 tras el `shutdown` de Et0/0.*

| Hora | Evento | Significado |
|---|---|---|
| 22:24:00.041 | `root port Et0/0 going down` | SW-DIST1 detecta la falla al instante. |
| 22:24:00.041 | `Et0/1 is now root port` | El puerto alterno hacia SW-CORE2 toma el rol de root port. |
| 22:24:00.041 | `syncing port ...` | Primer paso del *proposal/agreement*: bloquea sus puertos designados mientras renegocia. |
| 22:24:00.046 | `Generating TC trap` | Aviso de cambio de topología. |
| 22:24:00.046 | `transmitting a proposal on Et0/2 y Et0/3` | Propone a los switches de acceso. |
| 22:24:00.047 | `received superior bpdu ... Et0/3 / Et0/2 is now alternate` | Ambos puertos de bajada pasan a alternos. |

Entre la detección y el nuevo árbol de SW-DIST1 pasan **unos 6 ms** (de 00.041 a 00.047). El valor equivalente en PVST+ era de 30 s, aunque como cifra teórica (15 s en Listening y 15 s en Learning), no medida.

El resto del registro son los puertos sin cable (Et1/0 a Et3/3): insisten con proposals cada 2 s sin recibir respuesta y a los 15 y 30 s aparece `fdwhile Expired`. Es ruido del emulador que no afecta al laboratorio y no se documenta.

### 9.3 Árbol durante la falla

![Figura 13. SW-DIST1 durante la falla](capturas/13-falla-dist1-show.png)

*Figura 13. SW-DIST1 con el enlace caído: root port en Et0/1 (costo 200) y Et0/2 y Et0/3 alternos. En la VLAN 10 el root port sigue siendo Et0/1, con costo 100.*

![Figura 14. SW-ACC1 durante la falla](capturas/14-falla-acc1-show.png)

*Figura 14. SW-ACC1 durante la falla: su root port pasa a Et0/1 (hacia SW-DIST2), con costo 200. Solo Et0/2 y Et0/3 aparecen como `Edge`.*

| Switch | Antes de la falla (VLAN 1) | Durante la falla (VLAN 1) |
|---|---|---|
| SW-DIST1 | Root port Et0/0, costo 100 | Root port Et0/1, costo 200; Et0/2 y Et0/3 alternos |
| SW-ACC1 | Root port Et0/0, costo 200 | Root port Et0/1, costo 200 |

- El estado coincide con el del laboratorio de PVST+: SW-DIST1 pasa de centro del árbol a una hoja colgada de SW-CORE2, y sus puertos de bajada quedan bloqueados porque los switches de acceso anuncian un mejor camino al root (Bridge ID menor).
- En SW-ACC1, Et0/0 aparece como `Desg FWD`. El enlace está bloqueado en el otro extremo (Et0/2 de SW-DIST1 es alterno): un enlace se bloquea de un solo lado.
- **La falla afectó de forma distinta a cada VLAN.** Como el enlace caído ya estaba bloqueado en la VLAN 10, el árbol de esa VLAN casi no cambió: SW-DIST1 conserva su root port Et0/1 con costo 100.

### 9.4 Recuperación

Se restableció el enlace con la depuración encendida.

```
SW-DIST1# debug spanning-tree events
SW-DIST1# configure terminal
SW-DIST1(config)# interface ethernet0/0
SW-DIST1(config-if)# no shutdown
```

![Figura 15. Registro de SW-DIST1 durante la recuperación](capturas/15-recuperacion-debug-dist1.png)

*Figura 15. Registro de eventos de STP en SW-DIST1 tras el `no shutdown`.*

| Hora | Evento | Significado |
|---|---|---|
| 22:35:45.279 | `Interface Ethernet0/0, changed state to up` | La interfaz sube. |
| 22:35:46.292 | `Et0/0 is now designated` (VLAN 1 y VLAN 10) | Todo puerto nuevo arranca como designado y envía un proposal. |
| 22:35:47.329 | `received superior bpdu on Et0/0` → `Et0/0 is now root port` | Llega el BPDU de SW-CORE1 y Et0/0 recupera el rol de root port. |
| 22:35:47.329 | `Et0/1 blocked by re-root` → `Et0/1 is now alternate` | El antiguo root port se bloquea antes de usar el nuevo camino. |
| 22:35:47.329 | `Et0/2 / Et0/3 is now designated` | Los puertos hacia el acceso vuelven a designados. |
| 22:35:47.330 | VLAN 10: `received superior bpdu` → `Et0/0 is now alternate` | El mismo enlace queda bloqueado en la VLAN 10. |
| 22:35:47.335 | `received an agreement on Et0/3 y Et0/2` | Los switches de acceso aceptan. |

### 9.5 Estado restaurado

![Figura 16. SW-DIST1 restaurado](capturas/16-restaurado-dist1-show.png)

*Figura 16. SW-DIST1 tras la recuperación: Et0/0 de nuevo como root port (costo 100) y Et0/1 como alterno en la VLAN 1. En la VLAN 10, Et0/0 queda alterno y Et0/1 es el root port.*

![Figura 17. SW-ACC2 restaurado](capturas/17-restaurado-acc2-show.png)

*Figura 17. SW-ACC2 tras la recuperación: root port en Et0/0 y alterno en Et0/1 en la VLAN 1, como antes de la falla.*

### 9.6 Análisis

- **Bloquear antes de abrir.** En el instante en que Et0/0 vuelve a ser root port, Et0/1 se bloquea (`blocked by re-root`). SW-DIST1 nunca tiene dos caminos activos hacia el root, y por eso no necesita pasar por Listening y Learning para evitar un bucle. Es la idea central del *sync* y del *proposal/agreement*.
- **Un mismo evento, dos resultados.** La interfaz que sube queda como root port en la VLAN 1 y como alterno en la VLAN 10: el reparto de carga por VLAN que se vio en PVST+ se observa ahora directamente en el registro.
- **Tiempos.** Entre el primer BPDU superior (47.329) y los *agreements* de acceso (47.335) pasan unos 6 ms, igual que en la falla. Desde que la interfaz subió (45.279) hasta ese BPDU pasan unos 2 s; ese tramo corresponde a la subida del enlace y a la espera del primer BPDU del vecino, no al cálculo de STP.
- **El árbol es el mismo.** Tras la recuperación, los roles coinciden con los previos a la falla: el árbol queda determinado por el algoritmo y no por cómo se llegó a él.

## 10. Comparación entre PVST+ y RPVST+

| Aspecto | PVST+ | RPVST+ |
|---|---|---|
| Línea de `show spanning-tree` | `protocol ieee` | `protocol rstp` |
| Estados | Blocking, Listening, Learning y Forwarding | Discarding (`BLK`), Learning y Forwarding |
| Reacción a la falla directa con alterno disponible | 30 s (valor teórico, 15 s en Listening y 15 s en Learning) | Unos 6 ms medidos en el registro de SW-DIST1 |
| Mecanismo de transición | Temporizadores | Proposal/agreement en enlaces punto a punto |
| Tipo de enlace | No influye | Necesita `P2p` para negociar; en el emulador hubo que declararlo |
| Compatibilidad con STP clásico | No aplica | Un puerto que recibe BPDU 802.1D pasa a modo de compatibilidad (`Peer(STP)`) |
| Árbol resultante | Idéntico | Idéntico |

La comparación de tiempos es de órdenes de magnitud: el valor de PVST+ es teórico y el de RPVST+ está medido desde un solo switch (ver limitaciones).

## 11. Conclusiones

- Pasar a RPVST+ **no cambia el árbol**: los roles, el root y los puertos bloqueados son los mismos que en PVST+. Lo que cambia es la velocidad de reconvergencia.
- La ventaja de RSTP **depende de la configuración del enlace**: con enlaces detectados como compartidos, el protocolo no puede negociar. En el emulador fue necesario declarar los enlaces como punto a punto.
- El rol **Alternate** hace que la caída del root port se resuelva en milisegundos: el camino de respaldo ya está calculado.
- El mecanismo *proposal/agreement* evita los bucles bloqueando antes de abrir, sin esperar temporizadores.
- Los puertos de las PC se configuran como **Edge** para que pasen directo a reenvío y no participen en la negociación.
- Una misma falla se comporta distinto en cada VLAN, según si el enlace formaba parte de su árbol.

## 12. Limitaciones

- **La medición es desde un solo switch.** Los 6 ms son lo que tarda SW-DIST1 en recalcular su árbol según su registro. No es una medición de extremo a extremo con tráfico (por ejemplo, un ping continuo entre PC), que no fue posible por la saturación del equipo de pruebas.
- **El valor de PVST+ es teórico.** Los 30 s no se midieron, así que la comparación es solo de órdenes de magnitud.
- **El registro no imprime el paso de los puertos a reenvío.** Esa parte se confirma con los `show` de las Figuras 13, 14, 16 y 17.
- **Verificación parcial de los estados final y de falla.** Tras la recuperación se capturaron SW-DIST1 y SW-ACC2, pero no SW-ACC1. Durante la falla se capturaron SW-DIST1 y SW-ACC1.
- **La causa de `Peer(STP)` no se aisló.** Desapareció sin forzar la redetección; se atribuye a la detección heredada de los vecinos en PVST+.
- **El tipo de enlace se forzó por el emulador.** Con interfaces full-duplex reales no haría falta `spanning-tree link-type point-to-point`.
- **Los puertos sin cable generan ruido en el registro** (proposals y `fdwhile Expired`), propio del emulador.
- **La captura "antes" (Figura 02) muestra puertos en Listening**, porque se tomó mientras la red terminaba de converger.
- **El router y los equipos finales no participaron en las pruebas.** STP se demuestra sin enrutar entre VLAN.
- **Rapid PVST+ es una variante de Cisco.** El árbol por VLAN es específico del fabricante; el resto de los conceptos pertenece al estándar IEEE 802.1w.

## 13. Estructura del repositorio y reproducción

```
STP/
└── STP_(RPVST+)/
    ├── README.md
    ├── Lab_RPVST+.gns3project
    └── capturas/
        ├── 01-topologia-gns3.png
        └── ... (17 imágenes)
```

Para reproducir el laboratorio:

1. Importar `Lab_RPVST+.gns3project` en GNS3 (menú File, Import portable project).
2. Disponer de las imágenes de los switches IOU/IOL de capa 2 y del router c2691 configuradas en GNS3.
3. Encender los switches y esperar a que STP converja.
4. Verificar con `show spanning-tree`, `show spanning-tree summary` y `show spanning-tree vlan 10`.
5. Repetir la prueba de falla con los comandos de la sección 9 (el registro aparece en la consola de SW-DIST1).

Siguiente etapa prevista: el mismo escenario con **MST**, para completar la comparación entre las tres versiones y armar el README general de la carpeta `STP/`.
