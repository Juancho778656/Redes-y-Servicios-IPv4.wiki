# 4. Problemas de Configuración y Validación (por capas TCP/IP)

_(Corresponde al indicador: argumentar los problemas de configuración y validación presentados durante el desarrollo del laboratorio, distinguiéndolos por capas TCP/IP.)_

## 4.1 Capa de Acceso a la Red (física / enlace)

**Problema — corrección de subred DMZ inválida.** La guía original asignaba 203.0.119.0/23 a la LAN de servidores, pero .119 no es un límite válido de bloque /23 (los bloques /23 empiezan en direcciones pares de tercer octeto: .118, .120, ...). Se corrigió tomando el bloque /23 real que contiene ese espacio (203.0.118.0/23) y reservando el primer /28 (203.0.118.0/28) para la LAN de servidores. Este es un error de capa de acceso a la red en el sentido de que afecta directamente el direccionamiento físico de segmento (qué host cae en qué cable/segmento), aunque su causa es aritmética (VLSM) más que de cableado.

**Problema — cableado estructurado vía patch panels.** Las conexiones PC13–PC18 no van directo al switch, sino a través de patch panels (Interconexión 1, 2 y 3). Esto requiere verificar tanto el puerto lógico del switch (VLAN 40 asignada) como la continuidad física correcta panel→panel antes de dar por buena la conectividad — un error de mapeo de patch panel se manifiesta como "puerto correcto en config, pero sin link" y es indistinguible de una VLAN mal asignada si solo se mira la config. Se resolvió confirmando ambos extremos: la asignación lógica en el `running-config` de SW2/SW3 (`switchport access vlan 40` en Fa0/17–20) y la ruta física declarada en el diseño de interconexión.

## 4.2 Capa de Internet (IP)

**Problema — dependencia de bridge en vivo caído.** Durante la sesión de configuración remota (MCP ↔ Packet Tracer), el bridge HTTP que permite enviar comandos IOS en vivo se desconectó (`PT is NOT connected`) sin que el estado de "activo" del servidor lo reflejara inmediatamente — el servidor seguía escuchando en `127.0.0.1:54321`, pero Packet Tracer había dejado de sondear `/next`. Esto es un problema de capa de acceso/aplicación de gestión (el transporte HTTP seguía vivo; lo que faltaba era el polling del lado de PT), y se resolvió re-pegando el script de bootstrap en el Builder Code Editor para reanudar el polling cada 500 ms.

**Validación — direccionamiento y NAT.** Se confirmó que R_SOHO traduce correctamente el espacio privado 172.22.0.0/16 (ACL 1) hacia la interfaz pública Serial0/0/0 vía `ip nat inside source list 1 interface Serial0/0/0 overload`, y que R_Servers permanece sin NAT, exponiendo 203.0.118.0/28 directamente — verificado leyendo el `running-config` real de R_SOHO.

## 4.3 Capa de Transporte

**Validación — acceso remoto vty.** Se probó Telnet contra la VLAN de gestión (172.22.9.2, SW1_Intranet) confirmando que las líneas `vty 0 4` y `vty 5 15` aceptan `transport input telnet`, que el banner de acceso restringido se muestra antes de la autenticación, y que el login por password configurado (`service password-encryption`) funciona correctamente (ver captura, sección 5).

## 4.4 Capa de Aplicación

**Problema — limitación del simulador en la GUI del WLC.** La pestaña de configuración de Radios del AP (802.11b/g/n) dentro de la GUI web del WLC-3504 no está disponible en el simulador de Packet Tracer ("This feature is not available in this simulation"), una limitación conocida del producto y no un error de configuración del equipo. Se intentó una vía alterna por CLI/bridge MCP, pero se determinó que el bridge de este proyecto solo expone funciones para IOS (`configureIosDevice`) y hosts (`configurePcIp`) — no existe ninguna función para configurar el WLC ni para leer salidas de comandos `show`, por lo que la única vía viable es la configuración manual dentro de Packet Tracer (GUI del WLC o, si estuviera disponible, la GUI local del propio AP).

**Validación — resolución de nombres y HTTP.** Se confirmó, mediante navegador dentro de un cliente de la red, que `http://jdcr.net` resuelve correctamente contra DNS_Server (203.0.118.3) y sirve la página del Web_Server (203.0.118.2) en el puerto 80 (ver captura, sección 5).
