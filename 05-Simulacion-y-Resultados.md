# 5. Simulación y Resultados

_(Corresponde a los indicadores: simular en el cableado estructurado de Packet Tracer la topología SOHO propuesta; evaluar los resultados de la experimentación con capturas del Simulador/Packet Filters de Packet Tracer.)_

## 5.1 Spanning Tree — SW1_Intranet como raíz

`show spanning-tree` ejecutado en SW1_Intranet confirma prioridad 4096 (+ sys-id-ext) y *"This bridge is the root"* en las VLANs 35, 40 y 80:

![STP root SW1_Intranet](images/stp-sw1-root.png)

## 5.2 OSPF — adyacencia FULL

`show ip ospf neighbor` en R_SOHO confirma adyacencia **FULL** con el vecino 2.2.2.2 (ISP_BOG) sobre Serial0/0/0:

![OSPF FULL R_SOHO-ISP_BOG](images/ospf-full-rsoho-ispbog.png)

## 5.3 Telnet — gestión remota

Sesión Telnet exitosa contra 172.22.9.2 (SW1_Intranet, VLAN 99 Native_Mgmt), mostrando el banner de acceso restringido y el login correcto:

![Telnet SW1_Intranet](images/telnet-sw1-intranet.png)

## 5.4 DNS + Web

Resolución de `jdcred.net` (barra de URL) y carga de la página del Web_Server (203.0.118.2, HTTP puerto 80) vía DNS_Server (203.0.118.3), listando a los 3 integrantes del equipo:

![Web y DNS jdcred.net](images/web-dns-jdcred-net.png)

> **Nota:** el título dentro de la página aún dice "Bienvenidos a jdcr.net" — es texto estático del HTML del Web_Server que quedó del dominio anterior y no se actualizó junto con el registro DNS; la resolución real (URL, DNS) sí corresponde a `jdcred.net`.

Evidencia histórica previa (cuando el equipo era de 2 integrantes y el dominio era `jdcr.net`):

![Web y DNS (evidencia histórica, jdcr.net)](images/web-dns-jdcr-net.png)

## 5.5 Conexión de clientes inalámbricos — no fue posible

Se intentó asociar los clientes inalámbricos (Smartphone0 → SSID Guest_E6/VLAN 35, Tablet PC0 → SSID Internal_E6/VLAN 80, Laptop0 → SSID TIStaff_E6/VLAN 40) al AP LAP1 gestionado por WLC1.

**Causa raíz identificada:** la pestaña **Radios** de la GUI del WLC-3504 (necesaria para habilitar globalmente 802.11b/g/n) no está disponible en el simulador de Packet Tracer ("This feature is not available in this simulation"), y no existe una vía alterna por CLI ni por el bridge MCP para configurarla (ver sección 4.4 — el bridge solo expone `configureIosDevice()` y `configurePcIp()`, ninguna función para WLC/AP). Sin el radio habilitado a nivel de controlador, el mapeo FlexConnect de VLAN por WLAN en LAP1 no tiene efecto práctico, independientemente de cómo se configuren las WLANs.

**Metodología de diagnóstico planteada:** para aislar si el problema era la asociación inalámbrica en sí o solo la obtención de IP por DHCP, se propuso hacer ping desde un cliente asociado hacia su gateway de VLAN antes de depender de DHCP — si el ping responde, el cliente sí está asociado y pasando tráfico real (el problema sería solo DHCP); si no responde ("Request timed out"), confirma que el problema es la asociación/radio. No se llegó a ejecutar esta prueba porque la causa raíz (radio deshabilitado a nivel de simulador, sin vía de configuración disponible) ya estaba confirmada de forma independiente por la restricción de la GUI.

**Conclusión:** no fue posible conectar los dispositivos inalámbricos en este entorno de simulación. Se documenta como una **limitación conocida de Packet Tracer** (no como un error de configuración del equipo) — la configuración de VLANs dinámicas, WLANs y direccionamiento del WLC (sección 5 del archivo `Direccionamiento_Servicios_WLC_Equipo6.txt`) se completó según lo especificado; el bloqueo ocurre exclusivamente en el paso de habilitación de radio, fuera del alcance de lo configurable en este simulador.

## 5.6 Pendiente

- Capturas de `Simulation Mode` / `Packet Filters` mostrando el recorrido paquete a paquete (ej. una petición DHCP completa DORA, o el trazado de un paquete NAT-eado) — pendiente de agregar.
