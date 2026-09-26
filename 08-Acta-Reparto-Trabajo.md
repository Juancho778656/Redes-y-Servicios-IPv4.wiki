# 8. Acta de Reparto de Trabajo — Equipo 6

_(Corresponde al indicador de trabajo en equipo: contribuir al desarrollo de las actividades propias del rol asignado dentro del equipo.)_

**Integrantes:** Juan David Gualteros Plazas, Camal Rafael Redondo Nessi, Ethian Daniel White Ortiz
**Proyecto:** Laboratorio 2 — Redes SOHO y Servicios IPv4 (Equipo 6)

> Nota: esta es una propuesta de reparto basada en los dominios técnicos del laboratorio ya documentados. Ajusten los nombres/tareas donde no coincida con lo que realmente hizo cada uno antes de entregarla.

## 8.1 Rol: Juan David Gualteros Plazas — Enrutamiento, WAN y NAT

| Tarea | Detalle |
|---|---|
| Diseño de direccionamiento IPv4 (VLSM) | Cálculo de subredes por VLAN (35, 80, 40, 99) y enlaces punto a punto, corrección del bloque DMZ inválido (203.0.119.0/23 → 203.0.118.0/23) |
| Configuración de R_SOHO | Subinterfaces 802.1Q (router-on-a-stick), NAT/PAT overload, ACL 1, OSPF área 0 |
| Configuración de routers ISP (ISP_BOG, ISP_NET, ISP_TX) | Enlaces seriales punto a punto, clock rate en DCE, OSPF de tránsito entre los tres |
| Validación | `show ip ospf neighbor` (adyacencia FULL R_SOHO–ISP_BOG) |

## 8.2 Rol: Camal Rafael Redondo Nessi — Switching, VLANs y Cableado

| Tarea | Detalle |
|---|---|
| Configuración de switches de intranet | SW1/SW2/SW3_Intranet: VLANs 35/40/80/99, puertos de acceso con portfast, troncales, SW1 como raíz STP (prioridad 4096) |
| Cableado estructurado | Mapeo de patch panels (Interconexión 1/2/3, Panel A/B/C) para PC13–PC18 y equipos de gestión |
| Bridge de despliegue en vivo | Gestión del bridge HTTP MCP↔Packet Tracer, recuperación tras la caída de conexión |
| Validación | `show spanning-tree` (SW1 root en VLAN 35/40/80), sesión Telnet a la VLAN de gestión |

## 8.3 Rol: Ethian Daniel White Ortiz — Servidores, DMZ y Red Inalámbrica

| Tarea | Detalle |
|---|---|
| Configuración de R_Servers | IP pública directa (sin NAT), OSPF con interfaz LAN pasiva |
| SW_DMZ y DHCP_Server | Switch de servidores, pools DHCP por VLAN con exclusiones |
| Servicios de nombre y web | DNS_Server (registro A/CNAME de jdcred.net) y Web_Server (HTTP puerto 80) |
| Red inalámbrica (WLC1 + LAP1) | Direccionamiento de management del WLC, interfaces dinámicas por VLAN, SSIDs WPA2-PSK; diagnóstico y documentación de la limitación del simulador en la pestaña Radios |
| Validación | prueba de navegación a `http://jdcred.net`, intento de asociación de clientes inalámbricos |

## 8.4 Trabajo conjunto

- Redacción y estructuración de la documentación tipo wiki (topología, direccionamiento, VLANs, problemas por capas TCP/IP, resultados, referencias).
- Revisión cruzada de los `running-config` de los 9 equipos antes de darlos por definitivos.
- Discusión y resolución conjunta de los problemas de validación encontrados (ver sección 4).

## 8.5 Entregables por rol

| Entregable | Responsable principal |
|---|---|
| Tabla VLSM y direccionamiento (sección 2) | Juan David |
| Tabla de VLANs y puertos, STP (sección 3) | Camal |
| Argumentación de problemas capa Internet/Transporte (sección 4.2–4.3) | Juan David |
| Argumentación de problemas capa de Acceso a la Red (sección 4.1) | Camal |
| Argumentación de problemas capa de Aplicación — WLC/DNS (sección 4.4) | Ethian |
| Capturas de validación (STP, Telnet, DNS/Web, OSPF) | Los tres (sección 5) |
| Anexo de running-configs | Los tres (sección 7) |
