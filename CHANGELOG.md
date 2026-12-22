# Historial del laboratorio

[Portada](README.md)

## LAN y estación de administración

- [ITB-FW01](04-firewall/opnsense/05-lan.md) cambió de 192.168.1.1/24 a 10.10.10.1/24 en em1. El rango DHCP abarca desde 10.10.10.100 hasta 10.10.10.199.
- [ITB-ADMIN01](02-virtualizacion/README.md) inició la instalación de openSUSE Leap 16.1 con KDE Plasma. El instalador mostró 10.10.10.194 en la red interna ITB-SERVIDORES.

## Puesta en servicio del firewall

- Se instaló OPNsense sobre ZFS en un disco virtual de 40 GiB.
- La [comparación de las direcciones MAC](04-firewall/opnsense/03-interfaces.md) permitió corregir la asignación de WAN y LAN. La WAN obtuvo 10.0.2.15/24 por DHCP.
- Las [pruebas desde el firewall](04-firewall/opnsense/04-conectividad.md) registraron cuatro respuestas ICMP de cuatro solicitudes y dos registros A para example.org.

## Diseño inicial

Se definieron la [topología de red](01-arquitectura/README.md), el segmento interno ITB-SERVIDORES y la salida por NAT de VirtualBox.
