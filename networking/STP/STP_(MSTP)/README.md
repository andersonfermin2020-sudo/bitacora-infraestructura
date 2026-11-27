# Laboratorio STP: Multiple Spanning Tree (MSTP) en una topología de tres capas

Tercer laboratorio de la serie sobre Spanning Tree Protocol. Se reutiliza la red de seis switches de los laboratorios de PVST+ y RPVST+ y se cambia el protocolo a MST, el estándar IEEE 802.1s. La diferencia con los dos anteriores no está en la velocidad de reconvergencia, que MST hereda de RSTP, sino en cómo se organizan los árboles: en lugar de uno por VLAN, hay uno por **instancia**, y cada instancia agrupa varias VLAN.

## Contenido

1. [Objetivo y alcance](#1-objetivo-y-alcance)
2. [Entorno](#2-entorno)
3. [Topología](#3-topología)
4. [Fundamentos de MST aplicados](#4-fundamentos-de-mst-aplicados)
5. [Diseño del laboratorio](#5-diseño-del-laboratorio)
6. [Preparación: VLAN nuevas y limpieza de prioridades](#6-preparación-vlan-nuevas-y-limpieza-de-prioridades)
7. [Definición de la región MST](#7-definición-de-la-región-mst)
8. [Activación de MST y estado sin prioridades](#8-activación-de-mst-y-estado-sin-prioridades)
9. [Prioridades por instancia en el núcleo](#9-prioridades-por-instancia-en-el-núcleo)
10. [Equilibrio de carga en la capa de acceso](#10-equilibrio-de-carga-en-la-capa-de-acceso)
11. [Prueba de falla](#11-prueba-de-falla)
12. [Comparación entre PVST+, RPVST+ y MST](#12-comparación-entre-pvst-rpvst-y-mst)
13. [Conclusiones](#13-conclusiones)
14. [Limitaciones](#14-limitaciones)
15. [Estructura del repositorio y reproducción](#15-estructura-del-repositorio-y-reproducción)

---

## 1. Objetivo y alcance

El objetivo es comprobar en la red emulada qué aporta MST frente a PVST+ y RPVST+, y no solo describirlo. Los puntos que se trabajan son cinco:

- Agrupar cuatro VLAN en **dos instancias**, cada una con su propio root bridge.
- Definir una **región MST** y verificar que los seis switches la comparten.
- Observar qué ocurre cuando las prioridades **no** se configuran (el root lo decide la MAC más baja).
- Lograr **reparto de carga por instancia**, tanto entre núcleo y distribución como en el acceso.
- Provocar la misma falla de los laboratorios anteriores y comprobar qué instancias reaccionan.

### Sobre MST

MST (IEEE 802.1s, integrado después en 802.1Q) es el estándar abierto frente a PVST+ y Rapid PVST+, que son variantes de Cisco con una instancia por VLAN. En Cisco se activa con `spanning-tree mode mst`. Funciona sobre RSTP: los roles, los estados, la negociación proposal/agreement, los tipos de enlace y los puertos Edge son los mismos que en RPVST+. Lo nuevo es la forma de agrupar las VLAN y el concepto de región.

## 2. Entorno

| Elemento | Detalle |
|---|---|
| Emulador | GNS3 |
| Switches | Cisco IOU/IOL de capa 2 (6 unidades) |
| Router | Cisco c2691 (forma parte de la topología, sin participar en las pruebas) |
| Equipos finales | 4 VPCS (sin participar en las pruebas) |
| Modo de STP | MST (`mst`) |
| Costo por interfaz | 2.000.000 (MST usa el método largo de costos, a diferencia del 100 de PVST+ y RPVST+) |
| Base del proyecto | Copia del proyecto de RPVST+: se conservan los troncales, `link-type point-to-point` y PortFast |

## 3. Topología

La topología física es idéntica a la de los laboratorios anteriores: dos switches de núcleo unidos por dos enlaces paralelos, dos de distribución en malla completa con el núcleo y dos de acceso con dos subidas cada uno hacia la distribución. El router se conecta a SW-CORE1.

![Figura 01. Topología física en GNS3](capturas/01-topologia-gns3.png)

*Figura 01. Topología física en GNS3, con el título del lienzo "STP (MSTP)".*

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

## 4. Fundamentos de MST aplicados

| Concepto | Qué significa |
|---|---|
| **Instancia** | Un árbol de expansión que agrupa varias VLAN. Cada instancia tiene su propio root bridge y sus propios puertos bloqueados. |
| **IST (instancia 0)** | Existe siempre. Es la instancia donde caen todas las VLAN que no se asignan a otra, y la que lleva el BPDU de la región. |
| **MSTI (instancias 1 en adelante)** | Las que crea el administrador. |
| **Región** | Conjunto de switches que comparten tres datos idénticos: nombre, revisión y mapeo de VLAN a instancia. |
| **Digest** | Huella del mapeo de VLAN a instancia. Los switches la comparan para saber si pertenecen a la misma región. No cubre el nombre ni la revisión. |
| **Un BPDU por enlace** | El BPDU de la región transporta la información de todas las instancias, en lugar de uno por VLAN. |
| **Max hops** | MST usa un contador de saltos (20 por defecto) en lugar del Max Age. En `show` aparece como `rem hops`. |
| **Estado por instancia** | Un mismo puerto puede reenviar en una instancia y estar bloqueado en otra. |

El algoritmo de elección y los criterios de desempate son los mismos que en PVST+ (costo, Bridge ID del emisor y Port ID del emisor), con la diferencia de que se aplican por instancia.

## 5. Diseño del laboratorio

Se parte de las VLAN 10 (ya existente) y se crean las VLAN 20, 30 y 40. Las VLAN 10 y 20 forman una instancia y las VLAN 30 y 40 forman otra, cada una con su root.

**Región** (idéntica en los seis switches): nombre `LAB-MST`, revisión `1`.

| Instancia | VLAN | Root (prioridad 4096) | Secundario (prioridad 8192) |
|---|---|---|---|
| 0 (IST) | 1 y todas las no asignadas | SW-CORE1 | SW-CORE2 |
| 1 | 10 y 20 | SW-CORE1 | SW-CORE2 |
| 2 | 30 y 40 | SW-CORE2 | SW-CORE1 |

Las prioridades se fijan explícitamente en **las tres instancias**, incluida la 0. Si no se hiciera, el IST elegiría el root por la MAC más baja, y la más baja de la red es la de SW-ACC1 (`aabb.cc00.0100`). La sección 8 lo demuestra.

## 6. Preparación: VLAN nuevas y limpieza de prioridades

### 6.1 Creación de las VLAN

Las VLAN 20, 30 y 40 se crean en los seis switches, porque las instancias las agrupan por número y todos los switches deben conocerlas.

```
SWITCH# configure terminal
SWITCH(config)# vlan 20,30,40
SWITCH(config-vlan)# end
SWITCH# write memory
```

![Figura 02. Creación de las VLAN en SW-DIST1](capturas/02-vlans-creacion-dist1.png)

*Figura 02. SW-DIST1 antes (VLAN 1 y 10) y después de crear las VLAN 20, 30 y 40.*

![Figura 03. Verificación de las VLAN en SW-CORE1](capturas/03-vlans-verificacion-core1.png)

*Figura 03. SW-CORE1 con las VLAN 10, 20, 30 y 40 activas.*

### 6.2 Limpieza de las prioridades por VLAN

El laboratorio de RPVST+ dejó prioridades definidas por VLAN. En MST la prioridad se define por instancia, así que esas líneas quedarían como configuración sin efecto. Se quitan mientras los switches siguen en rapid-pvst, que es cuando esos comandos son válidos.

```
SW-CORE1# show running-config | include spanning-tree vlan
SW-CORE1# configure terminal
SW-CORE1(config)# no spanning-tree vlan 1 priority
SW-CORE1(config)# no spanning-tree vlan 10 priority
SW-CORE1(config)# end
SW-CORE1# write memory
```

| Switch | Prioridades encontradas |
|---|---|
| SW-CORE1 | VLAN 1 en 4096, VLAN 10 en 8192 |
| SW-CORE2 | VLAN 1 en 8192, VLAN 10 en 4096 |
| SW-DIST2 | VLAN 10 en 16384 |

![Figura 04. Limpieza en SW-CORE1](capturas/04-limpieza-prioridades-core1.png)

*Figura 04. SW-CORE1: prioridades encontradas, comandos `no` y comprobación de que ya no queda ninguna.*

![Figura 05. Limpieza en SW-CORE2](capturas/05-limpieza-prioridades-core2.png)

*Figura 05. SW-CORE2: mismo procedimiento.*

![Figura 06. Limpieza en SW-DIST2](capturas/06-limpieza-prioridades-dist2.png)

*Figura 06. SW-DIST2: mismo procedimiento.*

## 7. Definición de la región MST

La región se define en los seis switches **antes de activar MST**, para poder comprobar que las seis configuraciones son idénticas sin afectar a la red.

```
SWITCH# configure terminal
SWITCH(config)# spanning-tree mst configuration
SWITCH(config-mst)# name LAB-MST
SWITCH(config-mst)# revision 1
SWITCH(config-mst)# instance 1 vlan 10,20
SWITCH(config-mst)# instance 2 vlan 30,40
SWITCH(config-mst)# show pending
SWITCH(config-mst)# exit
SWITCH(config)# end
SWITCH# write memory
```

`show pending` muestra lo definido antes de aplicarlo. La instancia 0 no se mapea: recibe sola las VLAN no asignadas.

![Figura 07. Configuración de la región](capturas/07-region-config.png)

*Figura 07. Definición de la región `LAB-MST` en un switch.*

### 7.1 Verificación

Se comparan el mapeo y el digest en los switches más alejados entre sí.

```
show spanning-tree mst configuration
show spanning-tree mst configuration digest
```

![Figura 08. Región y digest en SW-CORE2](capturas/08-region-digest-core2.png)

*Figura 08. SW-CORE2: nombre `LAB-MST`, revisión 1, tres instancias y digest `0xCA136A23...A68F`.*

![Figura 09. Región y digest en SW-ACC1](capturas/09-region-digest-acc1.png)

*Figura 09. SW-ACC1: mismo mapeo y mismo digest que SW-CORE2.*

### 7.2 Análisis

- La instancia 0 recibe todas las VLAN menos la 10, 20, 30 y 40 (incluye la VLAN 1), la instancia 1 recibe la 10 y la 20, y la instancia 2 recibe la 30 y la 40.
- El aviso `% Switch is not in mst mode` es el esperado: la región está definida, pero los switches siguen en rapid-pvst.
- El digest solo es la huella del mapeo de VLAN. El nombre y la revisión se comparan aparte, así que un error de escritura en el nombre no cambiaría el digest. Por eso se revisaron también a simple vista.
- `Pre-std Digest` es una huella con el método anterior al estándar que Cisco muestra por compatibilidad. No se usa en el laboratorio.

## 8. Activación de MST y estado sin prioridades

Con la región definida y verificada, se activa el modo en los seis switches. Lo configurado en el laboratorio anterior (`link-type point-to-point`, PortFast y troncales) sigue valiendo, porque MST funciona sobre RSTP.

```
SWITCH# configure terminal
SWITCH(config)# spanning-tree mode mst
SWITCH(config)# end
SWITCH# write memory
```

![Figura 10. Activación del modo MST](capturas/10-activacion-mst.png)

*Figura 10. Activación de `spanning-tree mode mst`.*

### 8.1 Resultado sin prioridades configuradas

Se predijo que SW-ACC1 sería el root de todas las instancias, por tener la MAC más baja con las prioridades por defecto.

![Figura 11. SW-CORE1 sin prioridades](capturas/11-sin-prioridades-core1-show.png)

*Figura 11. SW-CORE1: el root de las tres instancias es `aabb.cc00.0100` (SW-ACC1). Su root port es Et0/2 y Et0/3 es alterno.*

![Figura 12. SW-ACC1 sin prioridades](capturas/12-sin-prioridades-acc1-show.png)

*Figura 12. SW-ACC1: dice `this switch` para el root de MST0, MST1 y MST2, con todos sus puertos como designados.*

### 8.2 Análisis

- Con prioridades iguales (32768 más el número de instancia, de ahí los 32768, 32769 y 32770) desempata la MAC, y la más baja es la de SW-ACC1.
- Las tres instancias tienen exactamente el mismo árbol, porque comparten root y prioridades. No hay reparto de carga.
- Un switch de acceso como root es un mal diseño, ya que el camino entre cualquier par de switches pasaría por el borde de la red. Esto justifica fijar las prioridades.
- Los costos aparecen como 2.000.000 por enlace: MST usa el método largo, donde un enlace de 10 Mbps vale 2.000.000. La proporción entre enlaces es la misma que con el 100 de los laboratorios anteriores.
- En CORE1, Et0/3 es alterno porque los dos caminos hacia ACC1 (por DIST1 y por DIST2) cuestan lo mismo, y desempata el Bridge ID del vecino: DIST1 (`0300`) gana a DIST2 (`0400`).
- `rem hops 18` indica que CORE1 está a dos saltos del root, de los 20 permitidos.

## 9. Prioridades por instancia en el núcleo

Según el diseño, SW-CORE1 es root de las instancias 0 y 1, y SW-CORE2 lo es de la 2. Cada núcleo es el secundario de las instancias donde el otro es root.

```
SW-CORE1(config)# spanning-tree mst 0 priority 4096
SW-CORE1(config)# spanning-tree mst 1 priority 4096
SW-CORE1(config)# spanning-tree mst 2 priority 8192

SW-CORE2(config)# spanning-tree mst 0 priority 8192
SW-CORE2(config)# spanning-tree mst 1 priority 8192
SW-CORE2(config)# spanning-tree mst 2 priority 4096
```

![Figura 13. Prioridades en SW-CORE1](capturas/13-prioridades-core1-config.png)

*Figura 13. Prioridades por instancia en SW-CORE1.*

![Figura 14. Prioridades en SW-CORE2](capturas/14-prioridades-core2-config.png)

*Figura 14. Prioridades por instancia en SW-CORE2.*

### 9.1 Verificación en SW-DIST1

![Figura 15. SW-DIST1 con las prioridades aplicadas](capturas/15-prioridades-dist1-show.png)

*Figura 15. SW-DIST1: root de MST0 y MST1 es SW-CORE1 (`0500`) y root de MST2 es SW-CORE2 (`0600`).*

| Instancia | VLAN | Root | Root port de SW-DIST1 | Puerto alterno |
|---|---|---|---|---|
| MST0 | 1 y no asignadas | SW-CORE1, prioridad 4096 | Et0/0 | Et0/1 |
| MST1 | 10 y 20 | SW-CORE1, prioridad 4097 | Et0/0 | Et0/1 |
| MST2 | 30 y 40 | SW-CORE2, prioridad 4098 | **Et0/1** | **Et0/0** |

### 9.2 Análisis

- El root port es distinto en cada instancia porque cada una tiene su propio root, y cada switch elige el camino más corto hacia el suyo. El enlace directo con el root cuesta 2.000.000, mientras que ir por el otro núcleo costaría al menos 4.000.000.
- **Un mismo puerto físico reenvía unas VLAN y bloquea otras.** Et0/1 de SW-DIST1 está bloqueado en MST0 y MST1, pero es root port en MST2: las VLAN 30 y 40 viajan por Et0/1 y las VLAN 1, 10 y 20 por Et0/0.
- Las prioridades aparecen como 4096, 4097 y 4098: el valor configurado más el número de instancia.

## 10. Equilibrio de carga en la capa de acceso

Hasta aquí solo se configuró el núcleo, así que el reparto de carga existe entre núcleo y distribución, pero no en el acceso.

![Figura 16. SW-ACC1 antes del equilibrio](capturas/16-acceso-antes-acc1-show.png)

*Figura 16. SW-ACC1: en las tres instancias el root port es Et0/0 (hacia SW-DIST1) y Et0/1 (hacia SW-DIST2) es alterno.*

Los dos caminos hacia el root cuestan lo mismo (4.000.000), y el desempate pasa al Bridge ID del vecino, que se compara primero por prioridad y después por MAC. Como SW-DIST1 y SW-DIST2 tienen la misma prioridad por defecto, decide la MAC (`0300` frente a `0400`) y gana SW-DIST1. Resultado: los enlaces de subida hacia SW-DIST2 quedan bloqueados para las tres instancias.

Para que MST2 suba por el lado derecho de la red (SW-DIST2 y SW-CORE2) basta una prioridad menor en SW-DIST2 para esa instancia:

```
SW-DIST2(config)# spanning-tree mst 2 priority 16384
```

![Figura 17. Prioridad en SW-DIST2 para MST2](capturas/17-acceso-dist2-config.png)

*Figura 17. Configuración de la prioridad de MST2 en SW-DIST2.*

![Figura 18. SW-ACC1 después del equilibrio](capturas/18-acceso-despues-acc1-show.png)

*Figura 18. SW-ACC1: MST0 y MST1 siguen subiendo por Et0/0 y MST2 sube ahora por Et0/1 (hacia SW-DIST2).*

| Instancia | VLAN | Antes (Figura 16) | Después (Figura 18) |
|---|---|---|---|
| MST0 | 1 y no asignadas | Root port Et0/0 | Igual |
| MST1 | 10 y 20 | Root port Et0/0 | Igual |
| MST2 | 30 y 40 | Root port Et0/0, alterno Et0/1 | **Root port Et0/1, alterno Et0/0** |

El costo sigue en 4.000.000 por los dos caminos: el cambio se debe al desempate, ya que SW-DIST2 anuncia ahora la prioridad 16386 (16384 más el número de instancia) frente a los 32770 de SW-DIST1.

**Resultado:** las VLAN 10 y 20 suben por el lado izquierdo (SW-ACC1, SW-DIST1, SW-CORE1) y las VLAN 30 y 40 por el lado derecho (SW-ACC1, SW-DIST2, SW-CORE2). Los dos enlaces de subida de SW-ACC1 trabajan, cada uno para un grupo de VLAN, con un único comando.

## 11. Prueba de falla

Se repite la falla de los laboratorios anteriores: apagar el enlace entre SW-CORE1 y SW-DIST1 desde SW-DIST1 (Et0/0). Ese enlace es el root port de SW-DIST1 en MST0 y MST1, y un alterno bloqueado en MST2. Se predijo que MST2 no reaccionaría.

### 11.1 Primer intento: depuración de eventos

Se usó el mismo método que en RPVST+: marca de tiempo con milisegundos y `debug spanning-tree events`.

```
SW-DIST1(config)# service timestamps debug datetime msec
SW-DIST1# debug spanning-tree events
SW-DIST1(config)# interface ethernet0/0
SW-DIST1(config-if)# shutdown
```

![Figura 19. Primer intento con depuración de eventos](capturas/19-falla-intento-events-dist1.png)

*Figura 19. Con `debug spanning-tree events` en modo MST solo aparecen avisos de cambio de topología.*

En modo MST esa depuración imprime muy poco: solo avisos de cambio de topología (`Generating TC trap`) de `STP[0]` y `STP[1]`, que corresponden a las instancias 0 y 1, en Et0/1 (el antiguo alterno, que pasó a reenviar). No aparece ningún aviso de `STP[2]`, lo que concuerda con la predicción, pero el registro no permite medir tiempos ni ver la negociación.

### 11.2 Segundo intento: depuración específica de MST

Se repitió la falla con las depuraciones propias de MST.

```
SW-DIST1# debug spanning-tree mstp roles
SW-DIST1# debug spanning-tree mstp proposals
SW-DIST1# configure terminal
SW-DIST1(config)# interface ethernet0/0
SW-DIST1(config-if)# shutdown
```

![Figura 20. Registro de SW-DIST1 durante la falla](capturas/20-falla-debug-mstp-dist1.png)

*Figura 20. Registro de roles y proposals de SW-DIST1 tras el `shutdown` de Et0/0.*

| Hora | Mensaje | Significado |
|---|---|---|
| 07:38:39.234 | `MST[1]` y `MST[0]`: `root port Et0/0 going down` y `Et0/1 is now root port` | SW-DIST1 reacciona al instante en las instancias 0 y 1: el alterno toma el relevo. |
| 07:38:39.234 a .237 | `sending proposal on Et0/2 y Et0/3` | Propone a los switches de acceso. |
| 07:38:39.235 | `MST[1]` y `MST[2]: updt roles, CIST reconcile` | Las instancias 1 y 2 recalculan al cambiar el CIST. En MST2 no hay cambio de root port ni proposals. |
| 07:38:39.264 | `received superior bpdu` en Et0/3 (MST0 y MST1) y en Et0/2 (MST1); los puertos pasan a `alternate port` | Los switches de acceso responden con un camino mejor y SW-DIST1 cierra esos puertos. |
| 07:38:40.419 | `MST[0]: received superior bpdu on Et0/2` y `Et0/2 is now alternate port` | El último puerto de la instancia 0 se cierra 1,185 s después. |

### 11.3 Estado durante la falla

![Figura 21. SW-DIST1 durante la falla](capturas/21-falla-dist1-show.png)

*Figura 21. SW-DIST1 con el enlace caído: root port en Et0/1 en las tres instancias. En MST0 y MST1 el costo es 4.000.000 y Et0/2 y Et0/3 son alternos. En MST2 todo sigue igual (costo 2.000.000, Et0/2 y Et0/3 designados).*

![Figura 22. SW-ACC1 durante la falla](capturas/22-falla-acc1-show.png)

*Figura 22. SW-ACC1 durante la falla: root port en Et0/1 (hacia SW-DIST2) en las tres instancias.*

| Switch | Instancia | Antes de la falla | Durante la falla |
|---|---|---|---|
| SW-DIST1 | MST0 y MST1 | Root port Et0/0, costo 2.000.000 | Root port Et0/1, costo 4.000.000; Et0/2 y Et0/3 alternos |
| SW-DIST1 | MST2 | Root port Et0/1, costo 2.000.000 | Sin cambio |
| SW-ACC1 | MST0 y MST1 | Root port Et0/0 | **Et0/1** (hacia SW-DIST2) |
| SW-ACC1 | MST2 | Root port Et0/1 | Sin cambio |

El costo de 4.000.000 en SW-DIST1 es ir por SW-CORE2 y después por el enlace entre núcleos hasta el root SW-CORE1 (2.000.000 más 2.000.000). SW-ACC1 cambia de camino porque ir por SW-DIST1 costaría ahora 6.000.000 y por SW-DIST2 se mantiene en 4.000.000.

### 11.4 Análisis

- **La falla movió dos instancias y dejó una intacta.** En MST0 y MST1 el enlace apagado era el root port de SW-DIST1 y hubo reconvergencia. En MST2 era un alterno bloqueado y no cambió nada, igual que ocurrió con la VLAN 10 en RPVST+.
- **El alterno toma el relevo al instante.** SW-DIST1 reasigna su root port en aproximadamente 1 ms (de .234 a .235), con el mismo mecanismo que en RPVST+. MST no es más lento que RPVST+ al reconverger, porque funciona sobre RSTP.
- **La negociación con el acceso termina a los 30 ms** para casi todos los puertos (de .234 a .264). Hay un rezagado: Et0/2 en MST0 tardó 1,185 s. La causa no se pudo determinar con este registro, que solo muestra el lado de SW-DIST1; lo más probable es que SW-ACC1 tardara en anunciar su nuevo camino en el IST.
- **En SW-ACC1, Et0/0 queda `Desg FWD` en MST0 y MST1.** El enlace se bloquea solo del lado de SW-DIST1, el mismo patrón visto en PVST+ y RPVST+.
- **El orden de magnitud es de milisegundos frente a los 30 s teóricos de PVST+.**

### 11.5 Recuperación

La recuperación del enlace no se repitió con la depuración de MST ni se capturó el estado final. Hay dos indicios indirectos de que el árbol vuelve al estado anterior. En el primer intento (Figura 19) el enlace se restableció y los avisos de cambio de topología aparecen solo para las instancias 0 y 1. Y el registro del segundo intento (Figura 20) muestra que SW-DIST1 partía con Et0/0 como root port en MST0 y MST1, es decir, el primer ensayo había devuelto la red a su estado original.

## 12. Comparación entre PVST+, RPVST+ y MST

| Aspecto | PVST+ | RPVST+ | MST |
|---|---|---|---|
| Origen | Cisco | Cisco (basado en 802.1w) | Estándar IEEE 802.1s |
| Árboles | Uno por VLAN | Uno por VLAN | Uno por instancia (agrupa VLAN) |
| Línea de `show spanning-tree` | `protocol ieee` | `protocol rstp` | Una sección por instancia (`MST0`, `MST1`, `MST2`) |
| Reacción a la falla directa con alterno disponible | 30 s (valor teórico) | Milisegundos medidos | Milisegundos medidos (1 ms a 30 ms; un puerto tardó 1,2 s) |
| BPDU | Uno por VLAN y enlace | Uno por VLAN y enlace | Uno por enlace (todas las instancias) |
| Configuración adicional | Prioridad por VLAN | Tipo de enlace y puertos Edge | Región idéntica y mapeo de VLAN a instancia |
| Costo de un enlace de 10 Mbps | 100 | 100 | 2.000.000 |
| Reparto de carga | Por VLAN | Por VLAN | Por instancia |
| Carga en la CPU | Crece con el número de VLAN | Crece con el número de VLAN | Crece con el número de instancias |
| Error típico | Mezclar modos | Enlaces en half-duplex | Un switch con la región distinta |

La comparación de tiempos es de órdenes de magnitud: el valor de PVST+ es teórico y los de RPVST+ y MST se midieron desde un solo switch (ver limitaciones).

## 13. Conclusiones

- MST **no cambia la velocidad de reconvergencia**, que hereda de RSTP. Lo que cambia es cómo se organizan los árboles: agrupa las VLAN en instancias y cada instancia tiene su root y sus bloqueos.
- Con cuatro VLAN solo hacen falta **dos árboles**. Con cientos de VLAN la diferencia en carga de CPU y en BPDU frente a PVST+ y RPVST+ sería mayor, aunque eso no se midió en este laboratorio.
- La **región** es la regla crítica: nombre, revisión y mapeo deben ser idénticos en todos los switches, y el digest permite comprobarlo (el nombre y la revisión se revisan aparte).
- **Las prioridades hay que fijarlas en todas las instancias**, incluida la 0. Sin ellas, el root lo decide la MAC más baja y puede acabar en un switch de acceso.
- Un mismo puerto físico puede reenviar unas VLAN y estar bloqueado para otras, lo que permite el reparto de carga por instancia.
- El equilibrio en el acceso requiere ajustar también la prioridad de uno de los switches de distribución: al empatar el costo, desempata la prioridad antes que la MAC.
- Una misma falla reacciona de forma distinta en cada instancia, según si el enlace formaba parte de su árbol.
- Al ser un estándar abierto, MST es la opción para interoperar con switches de otros fabricantes (no probado en este laboratorio).

## 14. Limitaciones

- **La medición es desde un solo switch.** Los tiempos son los del registro de SW-DIST1. No hay una medición de extremo a extremo con tráfico, que no fue posible por la saturación del equipo de pruebas.
- **El valor de PVST+ es teórico.** Los 30 s no se midieron, por lo que la comparación es de órdenes de magnitud.
- **La causa del puerto rezagado (1,185 s en MST0) no se determinó.** El registro solo muestra un lado de la negociación.
- **La recuperación del enlace no se repitió con depuración de MST** ni se capturó su estado final (sección 11.5).
- **La depuración `spanning-tree events` en MST es insuficiente.** Fue necesario usar las variantes `mstp roles` y `mstp proposals`.
- **No se probó una VLAN sin asignar.** Se afirma que cae en la instancia 0 por el diseño de MST, pero no se creó una VLAN adicional para comprobarlo.
- **No se probó la interoperabilidad entre regiones ni con otros fabricantes.**
- **La región se verificó con el digest en dos switches** (SW-CORE2 y SW-ACC1) y no en los seis.
- **Los puertos sin cable generan ruido en el registro** (proposals repetidos en la instancia 0), propio del emulador.
- **El router y los equipos finales no participaron en las pruebas.** STP se demuestra sin enrutar entre VLAN.
- **Los costos de MST (2.000.000) no son comparables con los de los laboratorios anteriores (100).** Usan escalas distintas, aunque la proporción entre enlaces es la misma.

## 15. Estructura del repositorio y reproducción

```
STP/
└── STP_(MSTP)/
    ├── README.md
    ├── Lab_MSTP.gns3project
    └── capturas/
        ├── 01-topologia-gns3.png
        └── ... (22 imágenes)
```

Para reproducir el laboratorio:

1. Importar `Lab_MSTP.gns3project` en GNS3 (menú File, Import portable project).
2. Disponer de las imágenes de los switches IOU/IOL de capa 2 y del router c2691 configuradas en GNS3.
3. Encender los switches y esperar a que STP converja.
4. Verificar con `show spanning-tree mst`, `show spanning-tree mst configuration` y `show vlan brief`.
5. Repetir la prueba de falla con los comandos de la sección 11 (el registro aparece en la consola de SW-DIST1).

Siguiente etapa prevista: un README general de la carpeta `STP/` con la comparación de las tres versiones del protocolo.
