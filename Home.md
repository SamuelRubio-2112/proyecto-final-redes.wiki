# Proyecto Final RCD 2026-2 – Diseño e implementación de una red empresarial

**Equipo:** Isabela Benítez · Karen Pinilla · Vanessa González · Samuel Rubio
**Dominio:** `ikvs.net` · **Herramienta:** Cisco Packet Tracer 9.0.1 · **Archivo final:** [`packet_tracer/Cisco_FINAL_ikvs_SNMP.pkt`](../blob/main/packet_tracer/Cisco_FINAL_ikvs_SNMP.pkt)

Contenido: 1. Metodología · 2. Direccionamiento · 3. Configuración y verificación · 4. Respuestas a las preguntas guía · 5. Resultados y análisis · 6. Retos · 7. Conclusiones y recomendaciones · 8. Roles y contribuciones · 9. Uso de IA · 10. Referencias

---

## 1. Metodología

1. **Diseño estructurado:** conteo de hosts por subred (VLAN, DMZ, enlaces WAN), plan IPv6 por sede con el valor X del equipo y subneteo IPv4 VLSM para la Internet.
2. **Montaje:** topología de la Figura 1 con routers 2811, switches 2960 y un switch multicapa 3650 en Madrid.
3. **Configuración por capas:** básica → VLAN y trunks → enrutamiento → servicios (DNS, Web, DHCPv6) → seguridad (ACL, túnel, IPsec) → gestión (SNMP) → aplicación (Employee Tracker).
4. **Verificación:** después de cada fase, `show` en los equipos, pings, pruebas desde los navegadores y el modo Simulation con filtros de protocolo. Se guardó, se volvió a abrir el archivo y se repitieron pruebas.

## 2. Direccionamiento

Las intranets y la DMZ son **solo IPv6**; la Internet es **solo IPv4** (`86.106.76+X.0/24`, X = 1). Tablas completas en [`direccionamiento/`](../tree/main/direccionamiento).

### 2.1 Subredes IPv6

| Sede | VLAN | Nombre | Terminales | Prefijo | Gateway | Asignación |
|---|---|---|---|---|---|---|
| BOG | 10 | INVITADOS | PC1, PC3 | 2001:1200:EA11:10::/64 | ::1 (R1_BOG Fa0/1.10) | SLAAC + DHCPv6 sin estado |
| BOG | 20 | INTERNOS | PC2, PC4 | 2001:1200:EA11:20::/64 | ::1 (R1_BOG Fa0/1.20) | SLAAC + DHCPv6 sin estado |
| BOG | 30 | SERVIDORES_IMPRESORAS | DHCP_Server, Printer0, Printer1 | 2001:1200:EA11:30::/64 | ::1 | Fija |
| BOG | 99 | NATIVA | — | 2001:1200:EA11:99::/64 | ::1 | Fija |
| MAD | 10 | INVITADOS | PC5, PC8 | 2001:1200:EB21:10::/64 | ::1 (SVI Vlan10) | SLAAC + DHCPv6 sin estado |
| MAD | 20 | INTERNOS | PC6, PC7 | 2001:1200:EB21:20::/64 | ::1 (SVI Vlan20) | SLAAC + DHCPv6 sin estado |
| MAD | 30 | SERVIDORES_IMPRESORAS | Printer2, Printer3 | 2001:1200:EB21:30::/64 | ::1 | Fija |
| MAD | 99 | NATIVA | — | 2001:1200:EB21:99::/64 | ::1 | Fija |
| DMZ | 40 | DMZ_IPV6 | Web ::10, DNS ::11, Tracker ::12 | 2001:1200:EC11:1::/64 | ::1 (R1_BOG Fa0/0) | Fija |
| Tránsito MAD | — | R2_ESP – MLSW_MAD | — | 2001:1200:ED21:1::/64 | — | Fija |
| Túnel | — | R1_BOG – R2_ESP | — | 2001:1200:EC11:100::/64 | — | ::1 / ::2 |
| Loopbacks | — | R1, R2, MLSW | — | 2001:1200:ED11::1-3/128 | — | Fija |

### 2.2 Subneteo IPv4 de Internet (VLSM, /30)

| Enlace | Red | Host A | Host B | Broadcast | Protocolo |
|---|---|---|---|---|---|
| ISP_NET – ISP_BOG | 86.106.77.0/30 | .1 | .2 | .3 | EIGRP |
| ISP_NET – ISP_ESP | 86.106.77.4/30 | .5 | .6 | .7 | EIGRP |
| ISP_NET – ISP_FL | 86.106.77.8/30 | .9 | .10 | .11 | EIGRP |
| ISP_BOG – ISP_FL | 86.106.77.12/30 | .13 | .14 | .15 | OSPFv2 |
| ISP_ESP – ISP_FL | 86.106.77.16/30 | .17 | .18 | .19 | OSPFv2 |
| ISP_BOG – ISP_ESP | 86.106.77.20/30 | .21 | .22 | .23 | OSPFv2 |
| ISP_BOG – R1_BOG | 86.106.77.24/30 | .25 | .26 (R1) | .27 | OSPFv2 |
| ISP_ESP – R2_ESP | 86.106.77.28/30 | .29 | .30 (R2) | .31 | OSPFv2 |

Máscara de todos los enlaces: 255.255.255.252.

### 2.3 Red IPv4 de gestión (servicio adicional para SNMP)

| Sede | VLAN | Red | Agente SNMP | PCs |
|---|---|---|---|---|
| BOG | 20 (internos) | 10.1.20.0/24 | R1_BOG 10.1.20.1 | PC2 .12, PC4 .14 |
| BOG | 10 (invitados) | 10.1.10.0/24 | R1_BOG 10.1.10.1 | PC1 .11, PC3 .13 |
| MAD | 20 (internos) | 10.2.20.0/24 | MLSW_MAD 10.2.20.1 | PC6 .16, PC7 .17 |
| MAD | 10 (invitados) | 10.2.10.0/24 | MLSW_MAD 10.2.10.1 | PC5 .15, PC8 .18 |

## 3. Configuración y verificación

Las `running-config` exportadas de todos los routers, switches y servicios están en [`configuraciones/`](../tree/main/configuraciones).

| Servicio | Dónde | Configuración | Verificación |
|---|---|---|---|
| VLAN y trunks 802.1Q | SW1–SW5, SW_DMZ, MLSW_MAD | VLAN 10, 20, 30 y 99 (nativa); VLAN 40 en DMZ | `show vlan brief`, `show interfaces trunk`, ping misma VLAN |
| Inter-VLAN Bogotá | R1_BOG | Router-on-a-stick, subinterfaces `dot1Q` | Ping entre VLAN 10 y 20 |
| Inter-VLAN Madrid | MLSW_MAD (3650) | SVI + `ip routing` / `ipv6 unicast-routing` | Ping entre VLAN |
| Enrutamiento Internet | ISPs | EIGRP AS 101 y OSPFv2 área 0; redistribución solo en ISP_BOG | `show ip route` |
| Enrutamiento IPv6 | R1_BOG, R2_ESP, MLSW_MAD | OSPFv3 proceso 10 área 0 (por el túnel y en Madrid) | `show ipv6 ospf neighbor` FULL, `show ipv6 route` |
| Migración IPv6 | R1_BOG ↔ R2_ESP | Túnel `ipv6ip` (6in4) entre 86.106.77.26 y .30 | Ping IPv6 entre intranets |
| VPN | R1_BOG ↔ R2_ESP | IPsec: ISAKMP AES-256/SHA/DH5/PSK, transform-set ESP-AES-256 + SHA-HMAC, crypto map RCDVPN en Serial0/3/0 | `show crypto isakmp sa` = QM_IDLE, `show crypto ipsec sa` contadores crecientes |
| DNS | DNS_server | AAAA `www.ikvs.net` → 2001:1200:EC11:1::10; CNAME `ikvs.net` | Navegador de PC5/PC6 |
| Web | Web_server | Página personalizada, HTTP y HTTPS | Navegador |
| Filtros web | R1_BOG Fa0/0 salida | ACL IPv6 `WEB_DMZ_V6` | Matriz de 8 pruebas (ver 5.2) |
| DHCPv6 sin estado | R1_BOG, MLSW_MAD | Pool `DNS_IKVS` (DNS + dominio), `ipv6 nd other-config-flag` | `show ipv6 dhcp pool` |
| SNMP | R1_BOG, MLSW_MAD | Comunidades `IKVS_RO` (RO) e `IKVS_RW` (RW); ACL `SNMP_GESTION` en VLAN de invitados | MIB Browser get/set (ver 5.4) |
| Employee Tracker | PC4, Tracker_server, PC7, IoT0 | Apps JavaScript con sockets TCP | Serial Outputs + Simulation TCP (ver 5.3) |

## 4. Respuestas a las preguntas guía

**1) Esquema de direccionamiento.** Se usó el diseño estructurado: se contaron los terminales de cada VLAN y enlace, se asignó un /64 por subred IPv6 dentro del espacio /48 de cada sede (EA1X BOG, EB2X MAD, EC1X DMZ, ED1X loopbacks) y /30 con VLSM para los 8 enlaces IPv4 de Internet, porque solo necesitan 2 hosts.

**2) Switch L3 (MLSW).** En Madrid el 3650 crea una SVI por VLAN con su dirección de gateway y enruta entre ellas con `ip routing` e `ipv6 unicast-routing`; el enlace hacia R2_ESP es un puerto enrutado (`no switchport`).

**3) ¿Qué método de asignación y en qué terminales?** PCs: **SLAAC** (el router anuncia el prefijo) + **DHCPv6 sin estado** desde el router/switch L3 para entregar el DNS y el dominio. Servidores, impresoras e interfaces de red: **direcciones fijas**, porque otros equipos dependen de ellas (DNS, Web, Relay).

**4) ¿Qué servicio para los filtros? ¿Dónde las ACL?** **Listas de control de acceso (ACL) extendidas IPv6.** Se ubicó `WEB_DMZ_V6` en la salida de R1_BOG hacia la DMZ: es el único punto por donde pasa todo el tráfico de ambas sedes hacia el servidor web, así una sola ACL controla los cuatro casos. Las reglas de invitados se evalúan antes que las generales de cada sede.

**5) Protocolos intra/inter-VLAN y enrutamiento.** Trunks **IEEE 802.1Q** con VLAN nativa 99; router-on-a-stick en Bogotá y SVI en Madrid. En Internet **EIGRP** (ISP_NET) y **OSPFv2** (resto) con redistribución mutua solo en ISP_BOG, que es donde se encuentran. En IPv6 **OSPFv3**. No se usó RIP ni RIPng.

**6) Migración y comunicación segura.** Como la Internet es solo IPv4, se configuró un **túnel IPv6 sobre IPv4 (6in4)** entre los routers de borde R1_BOG y R2_ESP; así Madrid llega a la DMZ IPv6. El túnel se protege con una **VPN IPsec** sobre las interfaces seriales de salida, porque Packet Tracer no aplica IPsec directo sobre IPv6.

**7) ¿Qué servicio para denegar SNMP a las demás VLAN?** Una **ACL extendida** (`SNMP_GESTION`) que niega UDP 161 en la entrada de la VLAN de invitados. Packet Tracer no permite asociar una ACL a la comunidad, por eso el filtro va en la interfaz.

**8) Servicio adicional.** (a) **Red IPv4 de gestión** (doble pila) en las VLAN de usuarios: el MIB Browser de Packet Tracer solo acepta direcciones IPv4 y las intranets son IPv6. No se anuncia por Internet, así una sede no gestiona a la otra. (b) **DHCPv6 sin estado** para entregar el DNS. No se requiere **NAT/PAT**: no hay IPv4 privada que deba salir a Internet y las intranets usan IPv6 global.

**9) Employee Tracker.** Ver 5.3.

**10) Documentación de configuraciones.** Ver [`configuraciones/`](../tree/main/configuraciones).

## 5. Resultados y análisis

### 5.1 Conectividad
- Ping IPv6 PC2 (BOG) → PC6 (MAD): 3/3 respuestas a través del túnel.
- OSPFv3 FULL R1_BOG–R2_ESP (Tunnel0) y R2_ESP–MLSW_MAD.
- IPsec: ISAKMP **QM_IDLE**, SA ESP **ACTIVE** y contadores `encrypt/decrypt` crecientes.

### 5.2 Filtros web

| Cliente | Sede y grupo | HTTP 80 | HTTPS 443 |
|---|---|---|---|
| PC2 | Bogotá, interno | Bloqueado | Permitido |
| PC1 | Bogotá, invitado | Permitido | Bloqueado |
| PC6 | Madrid, interno | Bloqueado | Permitido |
| PC5 | Madrid, invitado | Permitido | Bloqueado |

Las cuatro reglas `deny` de `WEB_DMZ_V6` acumularon coincidencias, lo que confirma que el bloqueo lo hizo la ACL y no un fallo de red.

### 5.3 Flujo bidireccional del Employee Tracker

```
IoT0 (beacon BLE) --Bluetooth--> PC4 Tracker App --TCP 5100--> Tracker_server (Relay, DMZ) --TCP 5101--> PC7 Dashboard
PC4  <------------------------ "ACK <seq>" -------------------- Relay <------------------------------ PC7
```

- **Mensaje:** una línea JSON por segundo, p. ej. `{"id":"BLE-01","seq":120,"time":…,"x":60,"y":86,"activity":1}` (0 = En reposo, 1 = En movimiento, 2 = Alta actividad).
- **Sockets:** el Relay (`2001:1200:EC11:1::12`) es servidor TCP en 5100 y 5101; PC4 y PC7 son clientes. El Relay desacopla origen y destino: ninguno conoce la dirección del otro.
- **Simulation (filtro TCP):** se observa el saludo de tres vías **SYN → SYN-ACK → ACK** al abrir cada conexión; luego cada lectura viaja con **PSH+ACK** de PC4 al Relay (puerto 5100) y del Relay a PC7 (5101), y el ACK de aplicación recorre el camino inverso. Cada segmento TCP es confirmado por la bandera ACK del receptor. Entre sedes, el tráfico va encapsulado en el túnel 6in4 y cifrado con IPsec (ESP).
- **Alertas en PC7:** zona restringida = rectángulo 70–90 m en X e Y. Se generó "ALERTA: más de 60 s en zona restringida" y "ALERTA: cambio repentino de reposo a alta actividad" con el modo de prueba del beacon (`testAlerts = true`).
- **Código:** [`codigo_employee_tracker/`](../tree/main/codigo_employee_tracker).

### 5.4 Flujo SNMP (get y set sobre `sysName`)
- PC2 (interno BOG) → R1_BOG `10.1.20.1`, comunidad `IKVS_RO`: el PC envía **GetRequest** (UDP 161) y el agente responde **GetResponse** con `R1_BOG`.
- Con `IKVS_RW` se envía **SetRequest** con un nuevo valor de sysName; el agente responde y el cambio se ve en la CLI. Luego se restauró el nombre.
- En Madrid, PC6 → MLSW_MAD `10.2.20.1` responde `MLSW_MAD`.
- PC1 (invitado) → la solicitud llega a R1_BOG y es **descartada** por `SNMP_GESTION` (contador de la regla `deny` aumenta). Entre sedes no hay ruta hacia la red de gestión remota.

## 6. Retos y cómo se resolvieron

| Reto | Solución |
|---|---|
| Internet solo IPv4 y DMZ/intranets solo IPv6 | Túnel 6in4 entre routers de borde + OSPFv3 sobre el túnel |
| Packet Tracer no combina IPsec con IPv6 | IPsec sobre el paquete IPv4 exterior (interfaces seriales) |
| Al reabrir el archivo la VPN quedaba en `MM_SA_SETUP` | Reaplicar `crypto map RCDVPN` en Serial0/3/0 de ambos routers |
| El MIB Browser no acepta IPv6 y no se puede asociar ACL a la comunidad SNMP | Red IPv4 de gestión + ACL de interfaz |
| SLAAC no entrega el DNS | DHCPv6 sin estado |
| Conexiones TCP del Tracker que fallaban mientras la red convergía | Reintento automático de conexión en PC4 y PC7 |

## 7. Conclusiones y recomendaciones

- Un diseño estructurado previo (conteo de hosts, prefijos por sede) facilitó configurar y depurar la red.
- La convivencia IPv4/IPv6 se resolvió con túneles; la seguridad entre sedes, con IPsec sobre el transporte IPv4.
- Ubicar la ACL en el punto de paso común hacia la DMZ simplificó la política web.
- El simulador tiene límites (SNMP sobre IPv6, IPsec+IPv6); hay que verificarlos en la versión usada antes de diseñar.
- Recomendación: esperar la convergencia (SLAAC, OSPF, IPsec) tras abrir el archivo y repetir la primera prueba antes de diagnosticar un fallo.

## 8. Roles y contribuciones

| Integrante | Rol | Contribuciones |
|---|---|---|
| Isabela Benítez | Persona 1 – Infraestructura y enrutamiento | Montaje de la topología, configuración básica, VLAN, trunks, inter-VLAN, EIGRP/OSPF y redistribución |
| Karen Pinilla | Persona 2 – Direccionamiento, DHCP, SNMP e integración | Tablas IPv4/IPv6, asignación de direcciones, SNMP, integración de la Wiki |
| Vanessa González | Persona 3 – Web, DNS, ACL, migración y VPN | DNS, servidor web, ACL, túnel IPv6 sobre IPv4 e IPsec |
| Samuel Rubio | Persona 4 – Employee Tracker y servicio adicional | Protocolo y apps del Tracker (App, Relay, Dashboard), alertas, pruebas TCP en Simulation, servicio adicional |

## 9. Uso de Inteligencia Artificial

**Herramientas:** Claude (Anthropic) y Codex (OpenAI).

**Para qué se usaron:**
- Explicar términos y conceptos (glosario de TCP, SYN/ACK/PSH/FIN/RST, Relay, DMZ, SNMP, IPsec, VLSM, etc.).
- Guías paso a paso de tareas poco intuitivas en Packet Tracer (MIB Browser, Simulation con filtros, registros DNS AAAA).
- Asistencia en la configuración y verificación de equipos en Packet Tracer (túnel, IPsec, DNS, ACL, SNMP) y en el código de las aplicaciones del Tracker, con revisión del equipo.
- Guion del video y borrador de esta Wiki.

**Ejemplos de instrucciones enviadas (Claude):**
> "Realiza un análisis detallado de todo el proyecto y de lo que le corresponde específicamente a mi rol (Persona 4)… Proporciona un glosario completo de términos técnicos…"
> "No entiendo qué es ACK, Relay, SYN, PSH, FIN, RST, DMZ."
> "Necesito el guion… no solo con lo que debemos decir, sino con lo que debemos hacer, paso a paso."

**Cómo se validó:** se revisaron las configuraciones con comandos `show` en los equipos, se repitieron pings y pruebas de navegador, se comprobaron las asociaciones IPsec y las sesiones TCP (`netstat`), y se observaron los mensajes en modo Simulation. Las explicaciones se contrastaron con la documentación de Cisco y las RFC citadas. El equipo revisó y es responsable de sustentar cada resultado.

## 10. Referencias

[1] S. Deering y R. Hinden, "Internet Protocol, Version 6 (IPv6) Specification," RFC 8200, IETF, 2017.
[2] S. Thomson, T. Narten y T. Jinmei, "IPv6 Stateless Address Autoconfiguration," RFC 4862, IETF, 2007.
[3] W. Eddy, Ed., "Transmission Control Protocol (TCP)," RFC 9293, IETF, 2022.
[4] E. Nordmark y R. Gilligan, "Basic Transition Mechanisms for IPv6 Hosts and Routers," RFC 4213, IETF, 2005.
[5] S. Kent y K. Seo, "Security Architecture for the Internet Protocol," RFC 4301, IETF, 2005.
[6] J. Case, M. Fedor, M. Schoffstall y J. Davin, "A Simple Network Management Protocol (SNMP)," RFC 1157, IETF, 1990.
[7] R. Coltun, D. Ferguson, J. Moy y A. Lindem, "OSPF for IPv6," RFC 5340, IETF, 2008.
[8] IEEE, "IEEE Standard for Local and Metropolitan Area Networks—Bridges and Bridged Networks," IEEE Std 802.1Q-2018, 2018.
[9] Cisco Systems, "Cisco Packet Tracer," Cisco Networking Academy, 2026. [Online]. Available: https://www.netacad.com/cisco-packet-tracer
