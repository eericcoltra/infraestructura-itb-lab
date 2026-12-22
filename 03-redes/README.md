# 03 · Redes

[← 02 · Virtualización](../02-virtualizacion/README.md) · [Portada](../README.md) · [04 · Firewall →](../04-firewall/README.md)

## Direccionamiento IPv4

ITB-ADMIN01 tiene un único adaptador conectado a **ITB-SERVIDORES**. Para salir a Internet, la estación debe pasar por ITB-FW01, cuya WAN utiliza el NAT de VirtualBox.

| Equipo o segmento | IPv4 | Asignación |
|---|---|---|
| ITB-SERVIDORES | 10.10.10.0/24 | Red interna de VirtualBox |
| ITB-FW01 · LAN (em1) | 10.10.10.1/24 | Estática, puerta de enlace de la LAN |
| Rango DHCP | 10.10.10.100–10.10.10.199 | 100 direcciones dinámicas |
| ITB-ADMIN01 | 10.10.10.194 | Automática durante la instalación |
| ITB-ADMIN01 | 10.10.10.10/24 | Fija prevista, fuera del rango DHCP |
| ITB-FW01 · WAN (em0) | 10.0.2.15/24 | DHCP de VirtualBox |

La [IPv4 del instalador](../02-virtualizacion/img/29-admin01.png) pertenece al [rango configurado](../04-firewall/opnsense/img/23-rango.png). Para confirmar el origen de la concesión queda contrastar la MAC del cliente con el registro DHCP de OPNsense.

## Validación de la red

Las [pruebas desde ITB-FW01](../04-firewall/opnsense/04-conectividad.md) registraron cuatro respuestas ICMP de 1.1.1.1 y dos registros A para example.org. El tráfico de la estación todavía está pendiente de validación.

### Pruebas pendientes tras el primer arranque de ITB-ADMIN01

Mantener la configuración automática hasta completar estas comprobaciones.

| Prueba | Método | Resultado esperado |
|---|---|---|
| DHCP | `nmcli device show` y registro de OPNsense | MAC e IPv4 coincidentes, prefijo /24 y DNS asignado |
| Ruta de salida | `ip route` | Ruta predeterminada vía 10.10.10.1 |
| Administración | Abrir https://10.10.10.1 y comparar la huella SHA-256 con la [consola](../04-firewall/opnsense/img/24-lan.png) | Panel accesible y huella coincidente |
| Salida IPv4 | `ping -c 4 1.1.1.1` | Cuatro respuestas |
| Resolución de nombres | `getent ahostsv4 example.org` | Al menos una dirección IPv4 |

## Ampliación prevista

La incorporación de MikroTik CHR, las rutas entre segmentos y las VLAN quedan para una fase posterior.
