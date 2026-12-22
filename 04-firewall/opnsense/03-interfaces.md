# 03 · Identificación de LAN y WAN

![Salida de ifconfig para em1](img/09-ifconfig.png)

La MAC de em1 coincide con el adaptador 2 de VirtualBox. OPNsense lo usa como WAN aunque está conectado a ITB-SERVIDORES. El enlace está activo, sin IPv4 visible.

| Adaptador | MAC en VirtualBox | Conexión | Función prevista |
|---|---|---|---|
| 1 | 08:00:27:09:50:dd | NAT | WAN |
| 2 | 08:00:27:e1:c1:61 | ITB-SERVIDORES | LAN |

![Salida de ifconfig em0](img/10-em0.png)

La MAC de em0 coincide con el adaptador NAT. La consola muestra LAN con 192.168.1.1/24 en em0. Las dos funciones están invertidas.

## Asignación manual

Tras salir de la consola de comandos y elegir **1 · Assign interfaces**, se respondió **n** a LAGG y VLAN.

![Selección de WAN y direcciones MAC](img/11-asignacion.png)

Se introdujo em0 para WAN. El asistente espera la interfaz LAN.

![Selección de LAN tras introducir em0 para WAN](img/12-lan.png)

Se eligió em1 para LAN y se dejó vacía la interfaz opcional. El resumen coincide con las MAC verificadas.

![WAN en em0 y LAN en em1 antes de confirmar](img/13-resumen.png)

## Resultado tras confirmar con y

![Consola con WAN por DHCP y LAN reasignada](img/14-dhcp.png)

WAN (em0) recibió 10.0.2.15/24 por DHCP. LAN (em1) conserva 192.168.1.1/24. Queda comprobar la salida a Internet y la resolución DNS antes de cambiar la LAN a 10.10.10.1/24.

[Volver al firewall](../README.md)
