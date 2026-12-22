# Historial del laboratorio

[Volver al índice](README.md)

## Diseño e instalación

- [Diseño de la red](01-arquitectura/README.md). Se definieron el segmento ITB-SERVIDORES y la salida mediante NAT de VirtualBox.
- [Instalación de OPNsense](02-opnsense/README.md). ITB-FW01 arrancó desde un disco ZFS de 40 GiB.

## Puesta en servicio

- [Identificación de WAN y LAN](03-redes/README.md). La comparación de MAC permitió corregir la inversión de las interfaces. La WAN obtuvo 10.0.2.15/24.
- [Pruebas de conectividad del firewall](04-conectividad/README.md). Se recibieron cuatro respuestas ICMP y dos registros A para example.org.
- [Configuración de la LAN y DHCP](05-lan-dhcp/README.md). La LAN pasó de 192.168.1.1/24 a 10.10.10.1/24. Se configuraron 100 direcciones dinámicas.

## Primera estación

- [Estación de administración con openSUSE](06-opensuse/README.md). El instalador mostró 10.10.10.194 y confirmó que la instalación había finalizado. Tras reiniciar, se inició sesión en KDE Plasma y se verificó la ruta predeterminada vía 10.10.10.1.

## Administración web

- Desde ITB-ADMIN01 verificamos la huella del certificado y completamos el [asistente de OPNsense](07-asistente-opnsense/README.md).
- [Reserva DHCP](08-reserva-dhcp/README.md). Al reconectar enp0s3, ITB-ADMIN01 pasó de 10.10.10.194 a 10.10.10.10/24.
- [Diagnóstico DNS](09-diagnostico-dns/README.md). Limpiamos la entrada antigua de Unbound y verificamos la IP reservada desde openSUSE.
- [DNS inverso](10-dns-inverso/README.md). Configuramos el reenvío de la zona inversa en Unbound y verificamos el registro PTR de ITB-ADMIN01 desde openSUSE.
- [Copia de OPNsense](11-backup-opnsense/README.md). Exportamos la configuración de ITB-FW01 con cifrado y sin estadísticas RRD.
