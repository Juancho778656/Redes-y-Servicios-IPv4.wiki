# 3. VLANs y Switching

## 3.1 VLANs definidas

| VLAN | Nombre | Uso |
|---|---|---|
| 35 | Guest | Clientes invitados (cableados e inalámbricos) |
| 40 | Servers_TI | Servidores locales, impresoras, personal TI |
| 80 | Internal | Usuarios internos |
| 99 | Native_Mgmt | Gestión de switches, WLC, AP (VLAN nativa de los troncales) |

## 3.2 Asignación de puertos por switch

**SW1_Intranet** (troncal a WLC1 Fa0/1, a R_SOHO Fa0/24, y a SW2/SW3 vía Gi0/1–Gi0/2; nativa 99, permitidas 35/40/80/99):

| Rango de puertos | VLAN |
|---|---|
| Fa0/2–8 | 35 (Guest) |
| Fa0/9–15 | 80 (Internal) |
| Fa0/16–19 | 40 (Servers_TI) |
| Fa0/20–23 | 99 (Mgmt) |
| Fa0/1, Fa0/24, Gi0/1, Gi0/2 | Troncal |

**SW2_Intranet** (troncal Gi0/1 hacia SW1):

| Puerto(s) | VLAN | Dispositivo |
|---|---|---|
| Fa0/1 | 99 | LAP1 (vía IC2 J5 ← IC1 J5) |
| Fa0/2 | 35 | PC1 |
| Fa0/3 | 80 | PC2 |
| Fa0/4 | 40 | Printer0 |
| Fa0/5–10 | 35 | — |
| Fa0/11–16 | 80 | — |
| Fa0/17–20 | 40 | PC13, PC14 (patcheados vía patch panel IC1→IC2) |
| Fa0/21 | 99 | PC5 — gestión (vía IC2 J6 ← IC1 J6 ← Panel B J6 ← toma 5) |
| Fa0/22–24 | 99 | — |

**SW3_Intranet** (troncal Gi0/1 hacia SW1):

| Puerto(s) | VLAN | Dispositivo |
|---|---|---|
| Fa0/1 | 40 | DHCP_Server |
| Fa0/2 | 35 | PC3 |
| Fa0/3 | 80 | PC4 |
| Fa0/4 | 40 | Printer1 |
| Fa0/5–10 | 35 | — |
| Fa0/11–16 | 80 | — |
| Fa0/17–20 | 40 | PC15, PC16, PC17, PC18 (patcheados vía patch panel IC1/IC2→IC3) |
| Fa0/21–24 | 99 | — |

Todos los puertos de acceso llevan `spanning-tree portfast`, verificado directamente en los `running-config` guardados de SW1/SW2/SW3_Intranet (ej. `interface FastEthernet0/17` → `switchport access vlan 40` + `spanning-tree portfast` en SW2_Intranet).

## 3.3 Spanning Tree

`SW1_Intranet` se configuró como puente raíz para las VLANs de usuario mediante `spanning-tree vlan 1,35,40,80,99 priority 4096`. Se verificó en vivo con `show spanning-tree` (ver captura, sección 5):

- VLAN 35: Root ID priority 4131 (4096 + sys-id-ext 35), *"This bridge is the root"*.
- VLAN 40: Root ID priority 4136 (4096 + sys-id-ext 40), *"This bridge is the root"*.
- VLAN 80: Root ID priority 4176 (4096 + sys-id-ext 80), *"This bridge is the root"*.

Todos los enlaces troncales (Fa0/1, Gi0/1, Gi0/2, Fa0/24) quedan en rol **Designado/Forwarding**, sin bloqueos, porque la topología de switches es en estrella (SW1 como hub hacia SW2 y SW3) y no forma un lazo físico — RSTP/PVST+ no tiene bucles que bloquear en este diseño, pero la prioridad se fija igualmente para garantizar determinismo si se agregara redundancia a futuro.
