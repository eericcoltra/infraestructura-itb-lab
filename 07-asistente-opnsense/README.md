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

## 6. Verificar la concesión DHCP de ITB-ADMIN01

Desde **Services → Dnsmasq DNS & DHCP → Leases** localizamos la entrada de ITB-ADMIN01 en la LAN. Comparamos la dirección IPv4 y la MAC con la [salida de ip a en openSUSE](../06-opensuse/README.md) para identificar el adaptador que recibió la concesión.

![Concesión dinámica de ITB-ADMIN01 en la LAN de OPNsense](img/06-concesion-dhcp.png)

Dnsmasq registró `10.10.10.194` para la MAC `08:00:27:dc:3a:d3`. Ambos valores coinciden con los de `enp0s3`. El tipo `dynamic` confirma que se trata de una concesión dinámica.

## 7. Comprobar el DNS y el dominio de búsqueda

En ITB-ADMIN01 ejecutamos `nmcli device show enp0s3` para comprobar los ajustes de red activos tras completar el asistente.

![NetworkManager muestra 10.10.10.1 como puerta de enlace y DNS, e internal como dominio de búsqueda](img/07-dns.png)

Los campos `IP4.GATEWAY` e `IP4.DNS[1]` apuntan a la LAN de OPNsense (`10.10.10.1`). El dominio de búsqueda de la estación sigue siendo `internal`, mientras que el dominio configurado en el firewall es `itb.internal`.

## 8. Revisar las opciones de la concesión DHCP

Ejecutamos `nmcli -f DHCP4 device show enp0s3` para identificar el servidor que entregó la concesión y el dominio recibido por la estación.

~~~text
dhcp_server_identifier = 10.10.10.1
domain_name = internal
domain_name_servers = 10.10.10.1
~~~

La concesión aún indicaba `internal`. Antes de modificar Dnsmasq, comprobamos si bastaba con reactivar la conexión de la estación.

## 9. Verificar el dominio tras la reconexión

Desde la consola local de ITB-ADMIN01 desconectamos y volvimos a activar la interfaz. Después consultamos únicamente el dominio de búsqueda activo.

~~~bash
nmcli device disconnect enp0s3
nmcli device connect enp0s3
nmcli -g IP4.DOMAIN device show enp0s3
~~~

![NetworkManager muestra itb.internal después de reactivar enp0s3](img/08-dominio.png)

El dominio de búsqueda pasó de `internal` a `itb.internal` sin modificar el servidor.

## 10. Resolver el nombre completo del firewall

Desde ITB-ADMIN01 ejecutamos `getent ahostsv4 ITB-FW01.itb.internal` para comprobar qué direcciones IPv4 asocia openSUSE al nombre completo del firewall.

![Direcciones LAN y WAN de ITB-FW01 en la salida de getent](img/09-fqdn.png)

Las dos direcciones coinciden con las [interfaces de OPNsense](../05-lan-dhcp/README.md). La LAN utiliza `10.10.10.1` y la WAN virtual utiliza `10.0.2.15`. Las tres filas de cada IP corresponden a distintos tipos de socket.

Para administrar el firewall desde la LAN seguimos usando `https://10.10.10.1`.

## 11. Resolver el nombre corto

Repetimos la consulta con `getent ahostsv4 ITB-FW01` para comprobar si la estación podía localizar el firewall sin escribir el dominio. La salida identificó `ITB-FW01.itb.internal` y devolvió las mismas direcciones que la consulta anterior, `10.10.10.1` y `10.0.2.15`. El nombre corto funciona desde ITB-ADMIN01.

[← 06 · Estación de administración](../06-opensuse/README.md) · [Índice](../README.md) · [Historial](../CHANGELOG.md) · [08 · Reserva DHCP →](../08-reserva-dhcp/README.md)
