# 07 · Configuración inicial de OPNsense desde la LAN

[← 06 · Estación de administración](../06-opensuse/README.md) · [Índice](../README.md)

Tras contrastar el certificado, iniciamos sesión desde ITB-ADMIN01 en `https://10.10.10.1`. El asistente permitió identificar el firewall dentro del laboratorio y revisar la configuración de red que ya funcionaba desde la consola.

## 1. Identificar el firewall

En **General Information** introdujimos `ITB-FW01` como nombre y `itb.internal` como dominio. Seleccionamos **Europe/Madrid** para poder comparar los registros con la hora de la estación. Mantuvimos la interfaz en inglés.

Dejamos vacía la lista de servidores DNS manuales, con **Override DNS** y **Enable Resolver** activados. Las dos opciones de DNSSEC quedaron desmarcadas.

![Nombre del firewall, dominio, zona horaria y configuración de Unbound](img/01-general.png)

## 2. Revisar la WAN

Mantuvimos DHCP porque el adaptador NAT de VirtualBox ya había recibido `10.0.2.15/24`. Dejamos vacíos los campos de MAC alternativa, MTU, MSS y nombre DHCP.

La WAN del laboratorio utiliza direccionamiento privado. Desmarcamos **Block RFC1918 Private Networks** para esa interfaz y mantuvimos **Block bogon networks**.

![WAN por DHCP con bloqueo de redes bogon activo](img/02-wan.png)

## 3. Conservar la LAN

En **Network [LAN]** mantuvimos `10.10.10.1/24` y **Configure DHCP server**. Así conservamos la dirección que utiliza ITB-ADMIN01 como puerta de enlace. El asistente no mostraba el intervalo de concesiones en esta pantalla.

![LAN 10.10.10.1/24 con servidor DHCP habilitado](img/03-lan.png)

## 4. Elegir el tipo de despliegue

En **Deployment type** activamos el registro automático DHCP/DNS para asociar nombres de clientes con sus concesiones. Dejamos desactivadas las optimizaciones para Multiwan e IPsec porque usamos una sola WAN y todavía no hay túneles IPsec.

![Registro automático DHCP/DNS sin optimizaciones Multiwan ni IPsec](img/04-despliegue.png)

## 5. Comprobar el resultado

Tras el paso de contraseña de administración, el panel mostró **Finished initial configuration!** y el nombre `ITB-FW01.itb.internal`.

![Confirmación de OPNsense al finalizar el asistente](img/05-final.png)

Queda contrastar la concesión de ITB-ADMIN01 con el registro del firewall y comprobar si el nombre del cliente se resuelve desde la LAN.

[← 06 · Estación de administración](../06-opensuse/README.md) · [Índice](../README.md) · [Historial](../CHANGELOG.md)
