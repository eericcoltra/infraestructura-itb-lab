# ITB Infrastructure Lab

Laboratorio de ASIR en VirtualBox inspirado en la red de un centro educativo. El primer objetivo es administrar un firewall OPNsense desde una estación Linux y comprobar cómo llega el tráfico de la red interna a Internet.

**Último avance** · Descargamos una [copia de la configuración de OPNsense](11-backup-opnsense/README.md) con el cifrado activado tras verificar DHCP y DNS.

## Guía de montaje

| Capítulo | Objetivo | Estado |
|---|---|---|
| [01 · Diseño de la red](01-arquitectura/README.md) | Definir el recorrido del tráfico antes de crear las máquinas. | Diseño inicial |
| [02 · Instalación de OPNsense](02-opnsense/README.md) | Preparar ITB-FW01 y arrancar desde el disco virtual. | Completada |
| [03 · Identificación de WAN y LAN](03-redes/README.md) | Localizar la inversión de interfaces y corregirla por MAC. | Verificada |
| [04 · Pruebas de conectividad del firewall](04-conectividad/README.md) | Comprobar por separado la salida IPv4 y la resolución DNS. | Verificadas |
| [05 · Configuración de la LAN y DHCP](05-lan-dhcp/README.md) | Aplicar el plan de direccionamiento y preparar el acceso HTTPS. | Configuración aplicada |
| [06 · Estación de administración con openSUSE](06-opensuse/README.md) | Conectar ITB-ADMIN01 a la LAN e instalar Leap. | Conectividad y HTTPS verificados |
| [07 · Asistente de OPNsense](07-asistente-opnsense/README.md) | Revisar WAN, LAN y DNS desde la estación. | Asistente completado |
| [08 · Reserva DHCP](08-reserva-dhcp/README.md) | Mantener una IP estable para ITB-ADMIN01. | Verificada |
| [09 · Diagnóstico DNS](09-diagnostico-dns/README.md) | Localizar una respuesta antigua en la caché de Unbound. | Resuelta |
| [10 · DNS inverso](10-dns-inverso/README.md) | Reenviar la zona inversa de la LAN a Dnsmasq. | Verificado |
| [11 · Copia de OPNsense](11-backup-opnsense/README.md) | Conservar la configuración de ITB-FW01 antes de ampliar la red. | Descargada |

Cada capítulo sigue el orden de trabajo. Las capturas aparecen debajo del paso que documentan.

## Próximas fases

Tras validar la estación, el siguiente objetivo es estudiar el enrutamiento y la segmentación con MikroTik CHR y VLAN. El resto del proyecto contempla servicios de directorio y archivos, administración de clientes, monitorización y copias de seguridad.

[Empezar por el diseño de la red →](01-arquitectura/README.md) · [Historial](CHANGELOG.md) · [Plantilla de sesión](plantillas/sesion.md)
