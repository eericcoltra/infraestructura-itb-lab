# 08 · Reserva DHCP para ITB-ADMIN01

[← 07 · Asistente de OPNsense](../07-asistente-opnsense/README.md) · [Índice](../README.md) · [Historial](../CHANGELOG.md)

Queríamos mantener una dirección estable para la estación de administración y seguir gestionando la configuración de red desde OPNsense.

## 1. Identificar la concesión

En **Services → Dnsmasq DNS & DHCP → Leases** localizamos ITB-ADMIN01 en la LAN. La dirección asignada era `10.10.10.194` y la MAC del adaptador virtual era `08:00:27:dc:3a:d3`.

![Concesión dinámica original](capturas/concesion.png)

## 2. Crear la reserva

Pulsamos **+** en la fila de la estación para conservar la MAC y el identificador de cliente. Sustituimos la IP anterior por `10.10.10.10`, fuera del rango dinámico, y completamos el dominio `itb.internal`.

![Datos de la reserva en Dnsmasq](capturas/formulario.png)

Tras guardar con **Save**, comprobamos en **Hosts** que la nueva dirección correspondía a la misma MAC y aplicamos los cambios con **Apply**.

![Reserva guardada para ITB-ADMIN01](capturas/reserva.png)

## 3. Verificar la asignación desde openSUSE

Reconectamos la interfaz para solicitar una concesión sin esperar a que caducara la anterior.

```bash
nmcli device disconnect enp0s3
nmcli device connect enp0s3
ip -4 a
```

La interfaz `enp0s3` recibió **10.10.10.10/24**. La marca `dynamic` es normal porque openSUSE sigue obteniendo la dirección por DHCP. La reserva se gestiona en OPNsense.

![Dirección reservada en la interfaz enp0s3](capturas/direccion.png)

[09 · Diagnóstico DNS →](../09-diagnostico-dns/README.md)
