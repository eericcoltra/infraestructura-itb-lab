# 11 · Copia de la configuración de OPNsense

[← 10 · DNS inverso](../10-dns-inverso/README.md) · [Índice](../README.md) · [Historial](../CHANGELOG.md)

Tras comprobar la reserva DHCP y la resolución DNS en ambos sentidos, exportamos la configuración de ITB-FW01 para poder recuperar este estado antes de ampliar la red.

## 1. Preparar la exportación

Desde ITB-ADMIN01 abrimos **System → Configuration → Backups**. En **Download** dejamos fuera el histórico de estadísticas RRD y activamos el cifrado para proteger los datos de configuración del firewall.

![Opciones de exportación con cifrado y sin datos RRD](capturas/opciones.png)

## 2. Comprobar la descarga

Introdujimos la contraseña, la confirmamos y pulsamos **Download configuration**. Firefox indicó que había terminado de descargar el archivo de 61,7 KB.

![Firefox confirma la descarga de la configuración de ITB-FW01](capturas/descarga.png)

La descarga quedó confirmada. La prueba de restauración en un entorno aislado sigue pendiente. Tanto el archivo como su contraseña se mantienen fuera del repositorio.