# Laboratorio OSPF de área única con dual stack (IPv4 e IPv6)

Laboratorio práctico en GNS3 que implementa OSPFv2 y OSPFv3 sobre una topología de 12 routers con núcleo redundante, LANs de acceso y un segmento de acceso múltiple, y que comprueba de forma experimental los conceptos vistos en clase.

**Autor:** Anderson
**Herramientas:** GNS3, routers Cisco emulados, switch IOU, VPCS
**Fecha:** diciembre de 2026

## Contenido

1. [Objetivo](#1-objetivo)
2. [Conceptos evaluados](#2-conceptos-evaluados)
3. [Topología](#3-topología)
4. [Plan de direccionamiento](#4-plan-de-direccionamiento)
5. [Configuración base](#5-configuración-base)
6. [OSPFv2: configuración y adyacencias](#6-ospfv2-configuración-y-adyacencias)
7. [Router ID y elección de DR y BDR](#7-router-id-y-elección-de-dr-y-bdr)
8. [Costo y ruta alterna](#8-costo-y-ruta-alterna)
9. [OSPFv3 para IPv6](#9-ospfv3-para-ipv6)
10. [Redundancia: corte y recuperación de un enlace](#10-redundancia-corte-y-recuperación-de-un-enlace)
11. [Base de datos de estado de enlace](#11-base-de-datos-de-estado-de-enlace)
12. [Conectividad final](#12-conectividad-final)
13. [Conclusiones](#13-conclusiones)
14. [Limitaciones y trabajo futuro](#14-limitaciones-y-trabajo-futuro)
15. [Estructura del repositorio](#15-estructura-del-repositorio)

---

## 1. Objetivo

Implementar OSPF en un único área (área 0) sobre una red dual stack y verificar, con evidencia en cada paso, el comportamiento del protocolo:

- Formación de adyacencias y estados de vecinos.
- Selección del Router ID por sus tres criterios.
- Elección de DR y BDR en una red de acceso múltiple, incluido el efecto de las prioridades y de la caída del DR.
- Cálculo del costo y su modificación manual para influir en la ruta elegida.
- Operación paralela de OSPFv2 (IPv4) y OSPFv3 (IPv6).
- Reconvergencia ante la caída y recuperación de un enlace del núcleo.

## 2. Conceptos evaluados

| Concepto | Dónde se evidencia |
|---|---|
| Formación de vecinos y estados de adyacencia | Sección 6.3 |
| Tablas de OSPF (vecinos, base de datos, enrutamiento) | Secciones 6 y 11 |
| Rutas de igual costo | Secciones 6.5 y 10 |
| Router ID: manual, loopback, interfaz física | Sección 7.1 |
| Elección de DR y BDR, prioridades y falta de apropiación | Secciones 7.2 a 7.5 |
| Métrica de costo y ruta alterna | Sección 8 |
| Rutas asimétricas | Sección 8.4 |
| OSPFv3 y dual stack | Sección 9 |
| Reconvergencia ante fallas | Sección 10 |
| Tipos de LSA (tipos 1 y 2, y tipos propios de OSPFv3) | Sección 11 |

## 3. Topología

![Topología del laboratorio en GNS3](capturas/01-topologia.png)

*Captura 01. Topología del laboratorio en GNS3.*

- **Núcleo:** R1, R2, R3 y R4 en anillo, unidos por enlaces seriales.
- **Borde:** R5, R6, R7 y R8, cada uno con doble enlace hacia dos routers distintos del núcleo, de modo que cualquier enlace del núcleo puede caer sin aislarlos.
- **LANs con PC:** R5 (PC1), R6 (PC2) y R7 (PC3), cada una con un PC conectado directamente al router.
- **Segmento de acceso múltiple:** R8 se conecta a un switch junto con R9, R10, R11 y R12, para un total de cinco routers en el mismo segmento.
- **Acceso:** R9 (PC5) y R10 (PC4) tienen una LAN con PC; R11 y R12 usan una loopback como LAN.
- Todos los routers pertenecen al área 0 y todos los enlaces tienen direccionamiento IPv4 e IPv6.

Los enlaces seriales son de tipo punto a punto por defecto, por lo que **solo el segmento del switch elige DR y BDR**.

## 4. Plan de direccionamiento

### 4.1 Enlaces punto a punto

El enlace N usa la red `10.0.N.0/30` en IPv4 y `2001:db8:10:N::/64` en IPv6. El primer extremo de cada fila toma `.1` (`::1`) y el segundo toma `.2` (`::2`).

| Enlace | Extremo .1 / ::1 | Extremo .2 / ::2 | IPv4 | IPv6 |
|---|---|---|---|---|
| L1 | R1 s1/0 | R2 s1/0 | 10.0.1.0/30 | 2001:db8:10:1::/64 |
| L2 | R2 s1/1 | R3 s1/1 | 10.0.2.0/30 | 2001:db8:10:2::/64 |
| L3 | R3 s1/0 | R4 s1/0 | 10.0.3.0/30 | 2001:db8:10:3::/64 |
| L4 | R4 s1/1 | R1 s1/1 | 10.0.4.0/30 | 2001:db8:10:4::/64 |
| L5 | R1 s1/2 | R5 s1/2 | 10.0.5.0/30 | 2001:db8:10:5::/64 |
| L6 | R2 s1/3 | R5 s1/3 | 10.0.6.0/30 | 2001:db8:10:6::/64 |
| L7 | R2 s1/5 | R6 s1/5 | 10.0.7.0/30 | 2001:db8:10:7::/64 |
| L8 | R3 s1/4 | R6 s1/4 | 10.0.8.0/30 | 2001:db8:10:8::/64 |
| L9 | R3 s1/3 | R7 s1/3 | 10.0.9.0/30 | 2001:db8:10:9::/64 |
| L10 | R4 s1/2 | R7 s1/2 | 10.0.10.0/30 | 2001:db8:10:10::/64 |
| L11 | R4 s1/3 | R8 s1/3 | 10.0.11.0/30 | 2001:db8:10:11::/64 |
| L12 | R1 s1/4 | R8 s1/4 | 10.0.12.0/30 | 2001:db8:10:12::/64 |

### 4.2 Segmento de acceso múltiple

Red `10.0.20.0/24` y `2001:db8:10:20::/64`, conectada al switch por la interfaz FastEthernet0/0 de cada router.

| Router | IPv4 | IPv6 |
|---|---|---|
| R8 | 10.0.20.1 | 2001:db8:10:20::1 |
| R9 | 10.0.20.2 | 2001:db8:10:20::2 |
| R10 | 10.0.20.3 | 2001:db8:10:20::3 |
| R11 | 10.0.20.4 | 2001:db8:10:20::4 |
| R12 | 10.0.20.5 | 2001:db8:10:20::5 |

### 4.3 LANs

La LAN del router n usa `192.168.n.0/24` y `2001:db8:20:n::/64`. El router toma `.1` (`::1`) y el PC toma `.10` (`::10`).

| Router | Interfaz | IPv4 | IPv6 | Equipo |
|---|---|---|---|---|
| R5 | f0/0 | 192.168.5.0/24 | 2001:db8:20:5::/64 | PC1 |
| R6 | f0/0 | 192.168.6.0/24 | 2001:db8:20:6::/64 | PC2 |
| R7 | f0/0 | 192.168.7.0/24 | 2001:db8:20:7::/64 | PC3 |
| R9 | f2/0 | 192.168.9.0/24 | 2001:db8:20:9::/64 | PC5 |
| R10 | f2/0 | 192.168.10.0/24 | 2001:db8:20:10::/64 | PC4 |
| R11 | Loopback | 192.168.11.0/24 | 2001:db8:20:11::/64 | Sin PC |
| R12 | Loopback | 192.168.12.0/24 | 2001:db8:20:12::/64 | Sin PC |

### 4.4 Router ID

| Router | Router ID | Origen |
|---|---|---|
| R1 a R8 | 1.1.1.1 a 8.8.8.8 (el número del router repetido) | Manual |
| R9 | 9.9.9.9 | Manual |
| R10 | Sin configurar | Automático |
| R11 | Sin configurar | Automático |
| R12 | 12.12.12.12 | Manual |

R10 y R11 se dejaron sin Router ID manual a propósito, para observar la selección automática (sección 7.1).

## 5. Configuración base

### 5.1 Enrutamiento IPv6 y direcciones

En cada router se habilitó el reenvío de IPv6 (desactivado por defecto) y se configuraron las direcciones IPv4 e IPv6 de cada interfaz, por ejemplo en la serial1/0 de R1:

```
ipv6 unicast-routing

interface Serial1/0
 ip address 10.0.1.1 255.255.255.252
 ipv6 address 2001:db8:10:1::1/64
```

![Habilitación de ipv6 unicast-routing en R1](capturas/02-activar_ipv6.png)

*Captura 02. Habilitación de `ipv6 unicast-routing` en R1.*

![Direcciones IPv4 e IPv6 en la serial1/0 de R1](capturas/03-asignar_direcciones.png)

*Captura 03. Direccionamiento dual stack en la serial1/0 de R1.*

### 5.2 Verificación previa a OSPF

Antes de activar OSPF se comprobó la conectividad local: R5 alcanza el PC de su LAN, pero todavía no alcanza la LAN de R6, porque solo conoce sus redes directamente conectadas.

![Ping de R5 al PC de su LAN](capturas/04-comunicacion_en_la_red_local.png)

*Captura 04. Ping de R5 a 192.168.5.10 (el primer intento pierde un paquete por la resolución ARP).*

![Ping de R5 a la LAN de R6 sin éxito](capturas/05-todavia_sin_comunicacion_entre_lan.png)

*Captura 05. Ping de R5 a 192.168.6.10 sin respuesta: aún no hay enrutamiento entre LANs.*

## 6. OSPFv2: configuración y adyacencias

### 6.1 Configuración del proceso

Configuración de R1, que tiene los enlaces L1, L4, L5 y L12:

```
router ospf 1
 router-id 1.1.1.1
 network 10.0.1.0 0.0.0.3 area 0
 network 10.0.4.0 0.0.0.3 area 0
 network 10.0.5.0 0.0.0.3 area 0
 network 10.0.12.0 0.0.0.3 area 0
```

- `router ospf 1`: crea el proceso. El número es local y no tiene que coincidir entre routers.
- `router-id`: fija el identificador del router.
- `network ... area 0`: activa OSPF en las interfaces cuya IP cae dentro del rango y anuncia esa red. `0.0.0.3` es la máscara wildcard de un /30 (la inversa de `255.255.255.252`).

![Configuración de OSPF en R1](capturas/06-ospf_en_r1.png)

*Captura 06. Configuración de OSPFv2 en R1.*

Al configurar R2 (Router ID 2.2.2.2, enlaces L1, L2, L6 y L7), la adyacencia con R1 llegó a `FULL` en cuanto se activó el primer `network`, porque R1 ya estaba enviando Hellos por ese enlace.

![Configuración de OSPF en R2 y adyacencia con R1](capturas/07-ospf_en_r2.png)

*Captura 07. Configuración de OSPFv2 en R2; el mensaje `LOADING to FULL` marca el final de la formación de la adyacencia con 1.1.1.1.*

### 6.2 Primera adyacencia y primeras rutas

![Tabla de vecinos y de rutas de R1](capturas/08-vecino_de_r1_y_tabla_enrutamiento.png)

*Captura 08. Vecino de R1 y rutas aprendidas de R2.*

- El vecino 2.2.2.2 aparece como `FULL/ -` con prioridad 0: en un enlace serial (punto a punto) no hay elección de DR ni BDR, así que no hay rol que mostrar.
- Las tres rutas aprendidas (10.0.2.0, 10.0.6.0 y 10.0.7.0) muestran `[110/128]`: 110 es la distancia administrativa de OSPF y 128 es el costo.
- El costo 128 sale de dos enlaces seriales: un serial declara 1544 Kbps, así que su costo es 100.000 Kbps ÷ 1544 Kbps = 64 (truncado), y 64 + 64 = 128.

### 6.3 Estados de adyacencia observados con debug

Se activó `debug ip ospf adj` en R2 antes de configurar OSPF en R3 (Router ID 3.3.3.3; enlaces L2, L3, L8 y L9).

![Configuración de OSPF en R3](capturas/09-ospf_en_r3.png)

*Captura 09. Configuración de OSPFv2 en R3.*

![Depuración de la formación de adyacencia entre R2 y R3](capturas/10-formacion_adyacencia_en_r2.png)

*Captura 10. Depuración de adyacencias en R2 durante la formación de la adyacencia con R3.*

| Estado | Evidencia en la depuración |
|---|---|
| 2-Way | `2 Way Communication to 3.3.3.3` |
| ExStart | `NBR Negotiation Done. We are the SLAVE`: R2 (2.2.2.2) es Slave porque su Router ID es menor que el de R3 (3.3.3.3) |
| Exchange | Intercambio de paquetes DBD y `Exchange Done with 3.3.3.3` |
| Full | `Synchronized with 3.3.3.3, state FULL` |

Además, `Rcv LS REQ from 3.3.3.3 ... LSA count 2` muestra que R3, que era nuevo en la red, pidió 2 LSA a R2. R2 no tenía nada que pedir y llegó a Full sin esperar.

### 6.4 Incorporación gradual de routers

Con R3 configurado, R1 ya aprende las redes de R3 por el único camino disponible en ese momento (por R2), con costo 192 (64 + 64 + 64), porque R4 aún no participaba en OSPF.

![Tabla de rutas de R1 con R3 incorporado](capturas/11-tabla_de_r1_ahora_con_r3.png)

*Captura 11. Rutas de R1 tras incorporar R3.*

Los routers con LAN o segmento añaden además esa red con su máscara wildcard `0.0.0.255` (por ejemplo, `network 192.168.5.0 0.0.0.255 area 0` en R5).

![Configuración de OSPF en R5](capturas/12-ospf_en_r5_se_ve_su_lan.png)

*Captura 12. Configuración de OSPFv2 en R5: dos adyacencias (1.1.1.1 y 2.2.2.2) y su LAN incluida en OSPF.*

![Configuración de OSPF en R8](capturas/13-ospf_en_r8.png)

*Captura 13. Configuración de OSPFv2 en R8: adyacencias con 4.4.4.4 y 1.1.1.1, y el segmento 10.0.20.0/24 incluido en OSPF.*

El resto de los routers (R4, R6, R7 y R9 a R12) se configuraron con el mismo patrón.

### 6.5 Tabla de rutas completa e interpretación de costos

![Tabla de rutas completa de R1](capturas/14-tabla_enrutamiento_completa_r1.png)

*Captura 14. Tabla de rutas completa de R1 con OSPF convergido.*

| Ruta en R1 | Costo | Desglose |
|---|---|---|
| 10.0.3.0/30, por R4 | 128 | 64 (serial R1 a R4) + 64 (interfaz de R4 en esa red) |
| 192.168.5.0/24 | 65 | 64 (serial a R5) + 1 (LAN FastEthernet de R5) |
| 192.168.6.0/24 | 129 | 64 (a R2) + 64 (R2 a R6) + 1 (LAN) |
| 10.0.20.0/24 | 65 | 64 (serial a R8) + 1 (FastEthernet de R8 al switch) |
| 192.168.9.0/24 | 66 | 64 (a R8) + 1 (R8 al switch) + 1 (LAN de R9) |

Observaciones:

- Varias redes (10.0.6.0, 10.0.8.0, 10.0.9.0 y 10.0.11.0) aparecen con **dos siguientes saltos**: son caminos de igual costo y OSPF instala ambos y reparte el tráfico.
- Las LANs de R11 y R12, configuradas como loopback con máscara /24, se anuncian como rutas /32 (192.168.11.1 y 192.168.12.1), porque OSPF trata las loopbacks como rutas a un solo host.

### 6.6 Conectividad de extremo a extremo

![Pings desde PC1 a la LAN de R6 y a la loopback de R11](capturas/15-pc_de_r5_ping_exitoso_a_demas_redes.png)

*Captura 15. Pings exitosos desde PC1 a 192.168.6.10 y a 192.168.11.1.*

El TTL permite contar los saltos: el PC parte de 64 y llega con 61 (tres routers: R5, R2 y R6); la loopback de R11 es un router que responde con TTL 255 y llega con 252 (tres routers: R5, R1 y R8).

## 7. Router ID y elección de DR y BDR

### 7.1 Router ID

El Router ID se elige así: primero el configurado manualmente, después la IP de loopback más alta y, por último, la IP más alta de las interfaces físicas activas.

| Router | Router ID observado | Criterio aplicado |
|---|---|---|
| R9 | 9.9.9.9 | Manual |
| R10 | 192.168.10.1 | IP física más alta (no tiene loopback; sus IPs son 10.0.20.3 y 192.168.10.1) |
| R11 | 192.168.11.1 | Loopback |
| R12 | 12.12.12.12 | Manual, aunque su loopback es 192.168.12.1 (el ID manual tiene prioridad) |

Los Router ID de R10 y R11 se ven en la columna *Neighbor ID* de las tablas de vecinos de las secciones 7.2 y 7.3.

> **Nota:** con este direccionamiento, la loopback de R11 también es numéricamente más alta que su IP física (10.0.20.4), por lo que el caso de R11 no permite distinguir entre "gana la loopback" y "gana la IP más alta". Esa distinción queda como trabajo futuro (sección 14).

### 7.2 Elección por orden de activación

Con todos los routers del segmento en prioridad 1 (valor por defecto), se activó OSPF primero en unos routers y después en otros.

![Vecinos de R8](capturas/16-vecinos_en_r8.png)

*Captura 16. Vecinos de R8 en el segmento: R9 es BDR y el resto son DROthers, todos en `FULL`; por tanto R8 es el DR.*

![Vecinos de R9](capturas/17-vecinos_en_r9.png)

*Captura 17. Vecinos de R9: R8 aparece como `FULL/DR`.*

R8, que ya estaba solo en el segmento, se quedó con el DR; R9, que entró después, tomó el BDR. Los routers que llegaron más tarde no pudieron quitarles el puesto: **la elección de DR y BDR no es apropiativa**.

### 7.3 Reinicio simultáneo del proceso

Para observar la regla pura (misma prioridad y el Router ID decide), se reinició el proceso OSPF en los cinco routers del segmento con pocos segundos de diferencia.

![Vecinos de R8 tras el reinicio](capturas/18-vecinos_corregidos_en_r8.png)

*Captura 18. Vecinos de R8 tras el reinicio: R11 es `FULL/DR`, R10 es `FULL/BDR` y R9 y R12 quedan en `2WAY/DROTHER`.*

![Vecinos de R11 tras el reinicio](capturas/19-vecinos_corregidos_en_r11.png)

*Captura 19. Vecinos de R11: está en `FULL` con todos, por ser el DR.*

Los Router ID se comparan como números de 32 bits, octeto por octeto, de modo que el orden es 192.168.11.1 > 192.168.10.1 > 12.12.12.12 > 9.9.9.9 > 8.8.8.8. Los dos primeros se quedan con los puestos. Entre DROthers (R8, R9 y R12) la relación es `2-Way`, que es el estado normal.

### 7.4 Control de la elección con prioridades

Se configuró la prioridad con `ip ospf priority` en la interfaz FastEthernet0/0 del segmento:

| Router | Prioridad | Intención |
|---|---|---|
| R9 | 200 | Ser el DR |
| R12 | 100 | Ser el BDR |
| R8 | 0 | No ser nunca DR ni BDR (router de borde) |
| R10 y R11 | 1 (por defecto) | Candidatos de menor rango |

La elección no se repite al cambiar una prioridad: hay que reiniciar el proceso (o que el DR caiga) para que se aplique.

Configuración de la prioridad en cada router del segmento:

![Prioridad 100 en R12](capturas/20-cambiar_prioridad.png)

*Captura 20. `ip ospf priority 100` en la interfaz FastEthernet0/0 de R12.*

![Prioridad 200 en R9](capturas/21-cambiar_prioridad.png)

*Captura 21. `ip ospf priority 200` en la interfaz FastEthernet0/0 de R9.*

![Prioridad 0 en R8](capturas/22-cambiar_prioridad.png)

*Captura 22. `ip ospf priority 0` en la interfaz FastEthernet0/0 de R8.*

Tras reiniciar el proceso en los cinco routers, el resultado fue el esperado:

![Vecinos de R8 con prioridades configuradas](capturas/23-despues_del_cambio_de_prioridad.png)

*Captura 23. Vecinos de R8: R9 (prioridad 200) es `FULL/DR` y R12 (prioridad 100) es `FULL/BDR`; R10 y R11 quedan en `2WAY/DROTHER`.*

![Estado de la interfaz FastEthernet0/0 de R9](capturas/24-estado_de_interfaz_r9.png)

*Captura 24. `show ip ospf interface` en R9.*

La captura 24 confirma: tipo de red `BROADCAST`, costo 1 (FastEthernet), estado `DR` con prioridad 200, DR 9.9.9.9 y BDR 12.12.12.12, temporizadores Hello 10, Dead 40 y Wait 40, y `Adjacent neighbor count is 4` (el DR está en Full con los cuatro vecinos del segmento).

### 7.5 Caída del DR

Se apagó la interfaz FastEthernet0/0 de R9 (el DR) y después se reactivó.

![Apagado de la interfaz de R9](capturas/25-apagar_interfaz.png)

*Captura 25. Apagado de la interfaz de R9: sus cuatro vecinos pasan de `FULL` a `DOWN`.*

![Vecinos de R8 tras la caída del DR](capturas/26-vecinos_despues_de_la_caida.png)

*Captura 26. Vecinos de R8 con R9 caído: R12 es `FULL/DR`, R11 es `FULL/BDR` y R10 es `2WAY/DROTHER`.*

- **R12 es el nuevo DR:** el BDR asciende de inmediato, sin nueva elección del DR.
- **R11 es el nuevo BDR:** entre los candidatos restantes (R10 y R11, ambos prioridad 1) desempata el Router ID más alto. R8 no participa porque su prioridad es 0.

![Vecinos de R9 tras reactivar la interfaz](capturas/27-r9_no_volvio_a_dr.png)

*Captura 27. R9 al volver: ve a R12 como `FULL/DR` y a R11 como `FULL/BDR`, y está en `2-Way` con R8 y R10. Es un DROther.*

Aunque R9 tiene prioridad 200, no recupera el DR: la prioridad solo cuenta cuando hay una elección.

## 8. Costo y ruta alterna

Objetivo: hacer que R5 deje de usar su enlace hacia R2 para llegar a la LAN de R6 (192.168.6.0/24).

### 8.1 Camino por defecto

![Trace de PC1 a PC2 antes del cambio](capturas/28-ping_camino_normal.png)

*Captura 28. `trace` de PC1 a 192.168.6.10 con costos por defecto.*

El camino es PC1, R5, R2 y R6 (saltos 192.168.5.1, 10.0.6.1 y 10.0.7.2), con costo 129 (64 + 64 + 1).

### 8.2 Cambio manual del costo

En la interfaz de R5 hacia R2 se fijó el costo a mano:

```
interface Serial1/3
 ip ospf cost 500
```

![Configuración del costo en R5](capturas/29-cambiar_costo.png)

*Captura 29. `ip ospf cost 500` en la serial1/3 de R5.*

### 8.3 Resultado

![Trace de PC1 a PC2 tras el cambio](capturas/30-ping_otra_vez_ruta_cambiada.png)

*Captura 30. `trace` de PC1 a 192.168.6.10 tras el cambio: el camino pasa ahora por R1 (saltos 192.168.5.1, 10.0.5.1, 10.0.1.2 y 10.0.7.2).*

![Tabla de rutas de R5 tras el cambio](capturas/31-tabla_enrutamiento_despues_del_cambio.png)

*Captura 31. Tabla de rutas de R5: la LAN de R6 tiene ahora costo 193 por 10.0.5.1.*

La ruta por R2 pasó a costar 500 + 64 + 1, y la alternativa por R1 y R2 cuesta 64 + 64 + 64 + 1 = 193, por lo que OSPF eligió la segunda. También cambiaron otras rutas que dependían del mismo enlace.

### 8.4 Ruta asimétrica

El costo de una interfaz solo afecta al tráfico que **sale** por ella, de modo que el camino de vuelta no cambió.

![Trace de PC2 a PC1](capturas/32-ping_desde_red_lan_de_r6.png)

*Captura 32. `trace` de PC2 a 192.168.5.10: vuelve por R6, R2 y R5 (saltos 192.168.6.1, 10.0.7.1 y 10.0.6.2), usando el enlace al que se le subió el costo.*

![Tabla de rutas de R6 tras el cambio](capturas/33-tabla_enrutamiento_r6_despues_del_cambio.png)

*Captura 33. Tabla de rutas de R6: la LAN de R5 sigue con costo 129 por R2.*

| Sentido | Camino |
|---|---|
| Ida (PC1 a PC2) | R5, R1, R2, R6 |
| Vuelta (PC2 a PC1) | R6, R2, R5 |

Para que el camino fuera simétrico habría que fijar el costo también en la interfaz de R2 hacia R5.

## 9. OSPFv3 para IPv6

### 9.1 Estado previo

![Tabla IPv6 de R1 antes de OSPFv3](capturas/34-antes_de_activar_ospfv3.png)

*Captura 34. Tabla de rutas IPv6 de R1 antes de OSPFv3: solo rutas conectadas (C) y locales (L), y sin vecinos OSPFv3.*

### 9.2 Configuración

OSPFv3 funciona por enlace y no por subred, por lo que **no existe el comando `network`**: el proceso se activa en cada interfaz. Configuración de R1:

```
ipv6 router ospf 1
 router-id 1.1.1.1
!
interface Serial1/0
 ipv6 ospf 1 area 0
interface Serial1/1
 ipv6 ospf 1 area 0
interface Serial1/2
 ipv6 ospf 1 area 0
interface Serial1/4
 ipv6 ospf 1 area 0
```

- `ipv6 router ospf 1` crea un proceso OSPFv3 **independiente** del de IPv4, con sus propios vecinos y su propia base de datos.
- El Router ID sigue siendo un número de 32 bits con formato IPv4.
- `ipv6 ospf 1 area 0` activa OSPFv3 en la interfaz y anuncia automáticamente los prefijos IPv6 configurados en ella.

![Configuración de OSPFv3 en R1](capturas/35-ospfv3_en_r1.png)

*Captura 35. Configuración de OSPFv3 en R1.*

![Configuración de OSPFv3 en R2](capturas/36-ospv3_en_r2.png)

*Captura 36. Configuración de OSPFv3 en R2; la adyacencia con 1.1.1.1 llega a `FULL`.*

### 9.3 Vecinos y rutas

![Tabla de vecinos OSPFv3 de R1](capturas/38-tabla_vecinos_r1_despues.png)

*Captura 38. `show ipv6 ospf neighbor` en R1.*

A diferencia de la tabla de IPv4, **no hay columna Address**: aparece *Interface ID*. OSPFv3 identifica a los vecinos por su Router ID y a cada enlace por un número de interfaz, no por una dirección IP. En el serial vuelve a aparecer `FULL/ -` con prioridad 0.

![Tabla de rutas IPv6 de R1 con OSPFv3](capturas/37-tabla_enrutamiento_r1_despues.png)

*Captura 37. Tabla de rutas IPv6 de R1 tras activar OSPFv3.*

- Aparecen las rutas `O` aprendidas de R2 con costo 128, igual que en IPv4: la fórmula y los anchos de banda son los mismos.
- El siguiente salto es una dirección **link-local** (`FE80::...`) y no una dirección global: OSPFv3 usa las link-local para comunicarse con sus vecinos y como siguiente salto.

### 9.4 Núcleo y bordes

![Tabla de rutas IPv6 de R5](capturas/39-tabla_enrutamiento_r5_sin_segmento_del_swich_aun.png)

*Captura 39. Tabla de rutas IPv6 de R5 con el núcleo y los bordes en OSPFv3.*

La LAN de R6 (2001:db8:20:6::/64) tiene costo 129 por R2, el mismo cálculo que en IPv4 (64 + 64 + 1). Varias rutas tienen dos siguientes saltos de igual costo, y los siguientes saltos link-local identifican a cada router vecino (una misma dirección link-local aparece en todas las interfaces seriales de un router).

### 9.5 Segmento del switch en IPv6

![Vecinos OSPFv3 de R8](capturas/41-vecinos_defecto.png)

*Captura 41. `show ipv6 ospf neighbor` en R8.*

![Vecinos OSPFv3 de R10](capturas/40-vecinos_defecto.png)

*Captura 40. `show ipv6 ospf neighbor` en R10.*

- Todos los vecinos tienen prioridad **1**, incluso R9 y R12 (200 y 100 en IPv4) y R8 (0 en IPv4): `ip ospf priority` pertenece a OSPFv2 y no afecta a OSPFv3, cuya prioridad se configura aparte con `ipv6 ospf priority`.
- Con prioridades iguales, el resultado lo decidió el orden: R8 es el DR y R9 el BDR (en R10, el vecino 8.8.8.8 aparece como `FULL/DR` y 9.9.9.9 como `FULL/BDR`).
- R10 y R11 eligieron los mismos Router ID que en IPv4 (192.168.10.1 y 192.168.11.1).

## 10. Redundancia: corte y recuperación de un enlace

Se apagó la interfaz serial1/0 de R1 (enlace L1 con R2) para observar la reconvergencia de OSPFv2 y OSPFv3.

### 10.1 Estado previo

![Tabla IPv6 de R1 antes de la caída](capturas/42-tabla_enrutamiento_r1_antes_de_caida.png)

*Captura 42. Tabla de rutas IPv6 de R1 antes de apagar el enlace.*

### 10.2 Corte del enlace

![Apagado de la serial1/0 de R1](capturas/43-apagar_interfaz_en_r1.png)

*Captura 43. Apagado de la serial1/0 de R1: la adyacencia con 2.2.2.2 pasa de `FULL` a `DOWN` en OSPFv3 y en OSPFv2 casi al mismo tiempo.*

La caída se detecta al instante porque la interfaz cae, sin esperar el Dead Interval.

### 10.3 Reconvergencia

![Tabla IPv6 de R1 tras la caída](capturas/44-tabla_de_r1_despues_de_caida.png)

*Captura 44. Tabla de rutas IPv6 de R1 con el enlace caído.*

| Destino (IPv6, desde R1) | Antes | Después |
|---|---|---|
| 2001:db8:10:2::/64 | 128, por R2 | 192, por R4 y por R5 (igual costo) |
| 2001:db8:20:6::/64 (LAN de R6) | 129, por R2 | 193, por R4 y por R5 (igual costo) |
| 2001:db8:10:6::/64 | 128, por R2 y por R5 | 128, solo por R5 |

La red encontró los caminos alternativos sin ninguna intervención.

### 10.4 Recuperación

![Reactivación de la serial1/0 de R1](capturas/45-volver_a_subir_interfaz.png)

*Captura 45. Reactivación de la interfaz: las adyacencias de OSPFv2 y OSPFv3 vuelven a `FULL` en unos 10 segundos.*

## 11. Base de datos de estado de enlace

![Base de datos OSPFv2 de R1](capturas/46-taba_base_de_datos_r1_ipv4.png)

*Captura 46. `show ip ospf database` en R1.*

- Hay **12 LSA tipo 1 (Router)**, uno por router. El *Link count* sigue una lógica clara: 8 en R1 a R4 (cuatro seriales con dos entradas cada uno: el enlace y su red), 5 en R5 a R8 y 2 en R9 a R12.
- Hay **un solo LSA tipo 2 (Network)**, generado por 9.9.9.9 con *Link ID* 10.0.20.2 (la dirección del DR en el segmento). Es el único porque el segmento del switch es la única red broadcast: los enlaces seriales punto a punto no generan LSA tipo 2.

![Base de datos OSPFv3 de R1](capturas/47-tabla_base_de_datos_r1_ipv6.png)

*Captura 47. `show ipv6 ospf database` en R1.*

- El LSA tipo 2 lo genera 8.8.8.8: el DR de IPv6 es R8, distinto del de IPv4, lo que confirma que ambos procesos eligen por separado.
- Aparecen tipos propios de OSPFv3: los **Link LSA (tipo 8)**, uno por enlace, y los **Intra-Area-Prefix LSA**. En OSPFv3 los LSA de router y de red describen solo la topología (por eso el *Link count* es 4 en el núcleo) y los prefijos viajan en LSA aparte.

## 12. Conectividad final

![Ping IPv6 desde PC2 a la LAN de R10](capturas/48-ping_exitoso_de_red_r6_a_red_r10.png)

*Captura 48. Ping IPv6 exitoso de PC2 (LAN de R6) a 2001:db8:20:10::10 (LAN de R10).*

![Ping IPv6 desde la loopback de R12 a R7](capturas/49-ping_exitoso_desde_loopback.png)

*Captura 49. Ping desde R12 con origen en su loopback hacia 2001:db8:20:7::1 (izquierda) y la depuración de R7 recibiendo las peticiones con origen 2001:db8:20:12::1 (derecha).*

Usar la loopback como origen demuestra que existe ruta de ida y de vuelta hacia ese prefijo.

## 13. Conclusiones

1. **Adyacencias:** los vecinos recorren Down, Init, 2-Way, ExStart, Exchange, Loading y Full, y Full es el estado normal. El Master/Slave se decide por el Router ID más alto.
2. **Tipo de red:** en los enlaces seriales (punto a punto) no hay DR ni BDR (`FULL/ -`, prioridad 0); en el segmento del switch sí.
3. **Costo:** con referencia de 100 Mbps, un serial (1544 Kbps) cuesta 64 y una FastEthernet cuesta 1, y el costo de una ruta suma el de cada interfaz de salida más el de la red de destino.
4. **Igual costo:** OSPF instala varios siguientes saltos de igual costo y reparte el tráfico.
5. **Router ID:** manual, luego loopback y luego la IP física más alta; los resultados de R10, R11 y R12 coinciden con esa regla.
6. **DR y BDR:** la elección no es apropiativa, de modo que el resultado depende del orden de activación; la prioridad y el Router ID solo cuentan cuando hay una elección. Al caer el DR asciende el BDR, y el DR original vuelve como DROther.
7. **Costo manual:** `ip ospf cost` en una interfaz solo afecta al tráfico que sale por ella, lo que puede producir rutas asimétricas.
8. **OSPFv3:** es independiente de OSPFv2 (sin comando `network`, prioridad propia con `ipv6 ospf priority`, vecinos por link-local, *Interface ID* y LSA adicionales), y puede elegir un DR distinto.
9. **Redundancia:** la red reconverge sola ante la caída de un enlace, en IPv4 y en IPv6, y se recupera al reactivarlo.

## 14. Limitaciones y trabajo futuro

**Limitaciones**

- GNS3 no aplica el ancho de banda real de los seriales: el costo depende del valor declarado por defecto (1544 Kbps).
- El caso de R11 no distingue entre "gana la loopback" y "gana la IP más alta" (sección 7.1).

**Trabajo futuro**

- Probar los parámetros que deben coincidir para formar adyacencia (Hello Interval, área, máscara) y diagnosticar su fallo.
- Modificar el valor de referencia de ancho de banda con `auto-cost reference-bandwidth` en todos los routers y comparar los costos.
- Configurar `ipv6 ospf priority` y repetir la elección de DR y BDR en IPv6.
- Probar una loopback con IP menor que la IP física más alta de su router, para confirmar que la loopback tiene prioridad sobre las interfaces físicas.
- Observar con detalle la diferencia entre las loopbacks anunciadas como /32 y el tipo de red de la interfaz.
- Extender el laboratorio a OSPF multiárea, con LSA de tipos 3 y 5 y rutas `IA`, `E1` y `E2`.

## 15. Estructura del repositorio

```
Lab_OSPF_area_unica/
├── README.md
├── Lab_OSPF_area_unica.gns3project
└── capturas/
    ├── 01-topologia_.png
    ├── 02-activar_ipv6.png
    ├── ...
    └── 49-ping_exitoso_desde_loopback.png
```

El archivo del proyecto de GNS3 permite reproducir el laboratorio completo.
