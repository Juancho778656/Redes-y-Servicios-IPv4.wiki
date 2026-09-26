# Laboratorio 2 — Redes SOHO y Servicios IPv4

**Curso:** Redes y Comunicación de Datos 2026-2
**Equipo:** 6 (X = 6)
**Integrantes:** Juan David Gualteros Plazas, Camal Rafael Redondo Nessi, Ethian Daniel White Ortiz

## Índice

1. [Topología y Comparación de Diseño](01-Topologia-y-Diseno.md)
2. [Direccionamiento IPv4](02-Direccionamiento-IPv4.md)
3. [VLANs y Switching](03-VLANs-y-Switching.md)
4. [Problemas de Configuración y Validación (por capas TCP/IP)](04-Problemas-y-Validacion-TCPIP.md)
5. [Simulación y Resultados](05-Simulacion-y-Resultados.md)
6. [Referencias (IEEE)](06-Referencias-IEEE.md)
7. [Anexo — Running Configs Completos](07-Anexo-Running-Configs.md)
8. [Acta de Reparto de Trabajo](08-Acta-Reparto-Trabajo.md)

## Resumen del escenario

Red SOHO con salida a Internet vía dos proveedores simulados (ISP_BOG, ISP_NET, ISP_TX), tres switches de intranet (SW1/SW2/SW3_Intranet) con 4 VLANs (Guest 35, Internal 80, Servers_TI 40, Native_Mgmt 99), un router de borde (R_SOHO) con NAT/PAT y subinterfaces 802.1Q, un segmento de servidores con IP pública (R_Servers, Web_Server, DNS_Server), y una WLAN gestionada por un WLC-3504 (WLC1) con AP LAP1.

Dominio de servicios: **`jdcred.net`** (iniciales de los 3 integrantes; Web_Server 203.0.118.2, DNS_Server 203.0.118.3).
