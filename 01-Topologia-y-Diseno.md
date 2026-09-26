# 1. Topología y Comparación de Diseño

_(Corresponde al indicador: comparar diseños de conexión de LANs, servicios, protocolos y equipos de red aplicados a la topología SOHO propuesta.)_

## 1.1 Dispositivos

| Rol | Dispositivo(s) | Modelo |
|---|---|---|
| Router de borde SOHO | R_SOHO | Cisco 2811 |
| Routers ISP (simulación de Internet) | ISP_BOG, ISP_NET, ISP_TX | Cisco 2811 |
| Router de servidores | R_Servers | Cisco 2811 |
| Switches de intranet (acceso + distribución) | SW1_Intranet, SW2_Intranet, SW3_Intranet | Cisco 2960-24TT |
| Switch de DMZ / servidores | SW_DMZ | Cisco 2960-24TT |
| Controlador inalámbrico | WLC1 | WLC-3504 |
| Punto de acceso | LAP1 | Aironet 3702i |
| Servidores | Web_Server, DNS_Server, DHCP_Server | Server-PT |
| Clientes cableados | PC0–PC18 | PC-PT |
| Clientes inalámbricos | Smartphone0, Tablet PC0, Laptop0 | — |
| Impresoras | Printer0, Printer1 | Printer-PT |

## 1.2 Justificación de diseño

- **Jerarquía de 3 switches de intranet** (SW1 como núcleo/distribución hacia R_SOHO y troncal a WLC1; SW2 y SW3 como acceso) permite segmentar el tráfico de usuario por VLAN sin sobrecargar un único equipo, y facilita aislar fallas de cableado estructurado (patch panels) por rack.
- **VLANs por función, no por ubicación física**: Guest (35), Internal (80), Servers_TI (40) y Native_Mgmt (99) se repiten en los tres switches de acceso, permitiendo que cualquier toma de pared sirva cualquier perfil de usuario según el puerto configurado, en vez de fijar VLANs a un switch específico.
- **R_SOHO como frontera NAT/enrutamiento inter-VLAN** mediante subinterfaces 802.1Q (router-on-a-stick) evita necesitar un switch L3, alineado con el perfil "SOHO" de la topología (equipo económico, sin necesidad de switching de alto rendimiento inter-VLAN).
- **Simulación de Internet con 3 routers ISP** (BOG, NET, TX) en vez de una sola nube, para poder practicar OSPF de tránsito y enlaces seriales punto a punto con clock rate, más realista que un solo salto a Internet.
- **R_Servers con IP pública directa** (203.0.118.0/28) en vez de NAT, porque los servidores (Web, DNS) deben ser alcanzables desde "Internet" (ISP_TX) sin traducción, representando un segmento DMZ real.
- **WLC + AP centralizado (WLC1/LAP1)** en vez de APs autónomos, para practicar el modelo de gestión inalámbrica empresarial (CAPWAP) incluso en un entorno "SOHO", con VLANs dinámicas mapeadas a las mismas VLANs de intranet (35 Guest, 80 Internal, 40 TI).

## 1.3 Comparación frente a alternativas descartadas

| Alternativa considerada | Por qué se descartó |
|---|---|
| Switch L3 único para todo (sin R_SOHO) | No practica NAT/PAT ni subinterfaces, requisito explícito del laboratorio |
| Un solo router ISP en vez de 3 | No permite practicar múltiples adyacencias OSPF de tránsito ni distintos enlaces seriales |
| AP autónomo en vez de WLC+LAP | No practica el modelo de gestión centralizada inalámbrica (WLANs, mapeo de VLAN dinámica, FlexConnect) exigido por el enunciado |
| NAT también para R_Servers | Rompe el requisito de que los servidores sean accesibles con IP pública real desde el segmento de Internet simulado |
