# 05 · Direccionamiento IPv4 de la LAN

[Firewall](../README.md) · [Pruebas previas](04-conectividad.md)

## LAN-01 · Estado inicial

La consola de ITB-FW01 muestra LAN en em1 con 192.168.1.1/24 y WAN en em0 con 10.0.2.15/24 por DHCP. Se abrió la opción 2 del menú principal.

![Selección de interfaz en OPNsense](img/18-lan-01.png)

## Configuración aplicada

Se seleccionó 1 (LAN) y se respondió n a la asignación por DHCP.

![Selección de IPv4 estática en em1](img/19-lan-ipv4.png)

Se introdujeron 10.10.10.1 y el prefijo 24 para ITB-SERVIDORES.

![IPv4 y prefijo introducidos antes de seleccionar la puerta de enlace](img/20-lan-gateway.png)

La LAN está directamente conectada a em1. 10.10.10.1 será la puerta de enlace de los clientes. Se dejó vacía la puerta de enlace ascendente de la LAN.

## IPv6 en la LAN

![Selección de seguimiento de la WAN](img/21-ipv6-tracking.png)

Se respondió n a WAN tracking y DHCPv6 y se dejó vacía la dirección IPv6 manual de la LAN.

## DHCP-01 · Plan de asignación

![Solicitud de activación del servidor DHCP en la LAN](img/22-dhcp-lan.png)

Rango configurado en em1: 10.10.10.100–10.10.10.199 (100 direcciones). El firewall (10.10.10.1) y la dirección prevista para ITB-ADMIN01 (10.10.10.10) quedan fuera del rango. Para validar el servicio, comprobar desde un cliente DHCP de ITB-SERVIDORES la concesión, el prefijo, la puerta de enlace y los DNS recibidos.

![Rango DHCP introducido](img/23-rango.png)

## LAN-01 · Resultado verificado en consola

La LAN em1 muestra 10.10.10.1/24. La WAN em0 mantiene 10.0.2.15/24 por DHCP. El panel web arrancó en HTTPS y la huella SHA-256 cambió respecto a la sesión anterior.

![Direcciones y URL de administración tras aplicar los cambios](img/24-lan.png)

## Validación pendiente desde ITB-ADMIN01

1. Conectar el cliente a ITB-SERVIDORES con IPv4 automática y verificar la concesión DHCP antes de asignar la IP fija prevista.
2. Abrir https://10.10.10.1 desde el cliente y comparar la huella SHA-256 del certificado con la consola de ITB-FW01 antes de iniciar sesión.

### DHCP-01 · Comprobación parcial

El instalador de ITB-ADMIN01 muestra la dirección automática 10.10.10.194, dentro del rango previsto. Quedan por verificar el servidor que concedió la dirección, el prefijo, la puerta de enlace y los DNS.
