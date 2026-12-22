# 06 · Estación de administración con openSUSE

[← Configuración de la LAN y DHCP](../05-lan-dhcp/README.md) · [Índice](../README.md) · [07 · Asistente de OPNsense →](../07-asistente-opnsense/README.md)

Necesitábamos un equipo dentro de ITB-SERVIDORES para administrar OPNsense desde el navegador y comprobar la red desde el punto de vista de un cliente. Elegimos openSUSE Leap 16.1 con escritorio gráfico y la ISO offline para instalar el sistema sin depender de la salida a Internet que aún teníamos que verificar.

## 1. Crear ITB-ADMIN01

En VirtualBox configuramos la estación con un único adaptador conectado al mismo segmento que la LAN del firewall. Mantuvimos ITB-FW01 encendido para que pudiera atender las solicitudes DHCP.

| Recurso | Configuración |
|---|---|
| Procesador y memoria | 2 vCPU y 4 GiB |
| Arranque y vídeo | EFI, VMSVGA con 128 MB |
| Disco | VDI de 50 GiB en SATA |
| Red | Intel PRO/1000 MT Desktop en ITB-SERVIDORES |

![Recursos, ISO y adaptador de la estación](img/01-recursos.png)

*Recursos, ISO y adaptador de la estación*

## 2. Arrancar desde la ISO

Seleccionamos **Install Leap 16.1 (x86_64)** para iniciar el instalador.

![Opción de instalación en el menú EFI](img/02-arranque.png)

*Opción de instalación en el menú EFI*

En el asistente elegimos Leap 16.1 para acceder a las modalidades de instalación.

![Selección del producto](img/03-producto.png)

*Selección del producto*

Cambiamos el idioma y el teclado a español. El asistente ofrecía los modos Estándar e Inmutable. Para practicar la gestión directa de paquetes habíamos previsto el modo Estándar.

![Modalidades y distribución del teclado](img/04-modos.png)

*Modalidades y distribución del teclado*

## 3. Revisar la red antes de instalar

El primer resumen mostró **10.10.10.194** en modo automático. La IP pertenece al rango de la LAN. Dejamos la conexión en automático para poder comprobar la concesión después del arranque. La dirección fija prevista, `10.10.10.10`, sigue pendiente.

## 4. Preparar el escritorio

El perfil inicial ocupaba 2,14 GiB y no incluía escritorio. Abrimos **Software → Seleccione un escritorio** para poder trabajar con el navegador y la terminal en la misma sesión.

![Selección inicial de software sin escritorio](img/06-software.png)

*Selección inicial de software sin escritorio*

Elegimos **KDE Applications and Plasma Desktop**. El resumen final confirmó la selección y elevó la estimación de espacio a 6,23 GiB.

![Opciones de escritorio disponibles](img/07-escritorios.png)

*Opciones de escritorio disponibles*

## 5. Configurar la administración local

En **Autenticación** activamos la creación de un usuario administrador. Esta cuenta permite iniciar sesión y ejecutar tareas administrativas con `sudo`. La captura recoge el estado previo a introducir las credenciales.

![Opciones de autenticación antes de crear la cuenta](img/08-autenticacion.png)

*Opciones de autenticación antes de crear la cuenta*

## 6. Revisar el destino e iniciar la instalación

Comprobamos el nombre **ITB-ADMIN01**, la zona **Europe/Madrid**, KDE Plasma y la cuenta local. Verificamos que el destino era `sda` de 50 GiB, el disco virtual creado en el primer paso.

Pulsamos **Instalar ahora**. El asistente completó la preparación del sistema y confirmó que la instalación había finalizado. Tras reiniciar, se inició sesión en KDE Plasma y se verificó la ruta predeterminada vía 10.10.10.1.

![Inicio de la instalación de paquetes](img/10-instalacion.png)

*Inicio de la instalación de paquetes*

## 7. Confirmar el fin de la instalación

El asistente de Leap 16.1 mostró **Instalación completada** y ofreció reiniciar ITB-ADMIN01.

![Instalación completada en ITB-ADMIN01](img/11-instalacion-completada.png)

*Fin de la instalación de openSUSE Leap 16.1.*

## 8. Iniciar sesión en KDE Plasma

Tras el reinicio, accedimos con la cuenta local de administración. KDE Plasma cargó el escritorio y abrió la bienvenida de openSUSE. Esto confirma que la sesión gráfica funciona. La dirección que vimos en el instalador podría haber cambiado, así que la primera comprobación será consultar la configuración de red del sistema instalado.

![Escritorio de ITB-ADMIN01 con la bienvenida de openSUSE](img/12-escritorio.png)

*Primera sesión gráfica en ITB-ADMIN01.*

## 9. Verificar la dirección y la ruta de salida

Primero ejecutamos `ip a` para comprobar si la estación conservaba la dirección observada durante la instalación. La interfaz `enp0s3` estaba activa y mostraba `10.10.10.194/24` con la marca `dynamic`.

Después ejecutamos `ip route` para identificar la puerta de enlace. La red `10.10.10.0/24` aparece directamente conectada a `enp0s3`. Para los demás destinos, la ruta predeterminada recibida por DHCP apunta a `10.10.10.1`, la [interfaz LAN de OPNsense](../05-lan-dhcp/README.md).

![Dirección de enp0s3 y ruta predeterminada en ITB-ADMIN01](img/13-ipv4-rutas.png)

*La línea default via 10.10.10.1 identifica la puerta de enlace.*

## 10. Comprobar la comunicación con OPNsense

Ejecutamos `ping -c4 10.10.10.1` desde ITB-ADMIN01 para comprobar si la interfaz LAN del firewall respondía antes de probar la salida a Internet.

![Cuatro respuestas de la puerta de enlace](img/14-ping-lan.png)

*Recibimos las cuatro respuestas, con un 0 % de pérdida y un tiempo medio de ida y vuelta de 0,261 ms.*

El destino está en la misma subred que la estación. Para comprobar el reenvío de tráfico a través del firewall, la siguiente prueba utilizará una dirección externa.

## 11. Verificar la salida IPv4 desde la estación

Ejecutamos `ping -c4 1.1.1.1` desde ITB-ADMIN01. Al elegir una IP externa comprobamos la salida por la ruta predeterminada sin depender de la resolución de nombres.

~~~text
PING 1.1.1.1 (1.1.1.1) 56(84) bytes of data.
64 bytes from 1.1.1.1: icmp_seq=1 ttl=56 time=3.22 ms
64 bytes from 1.1.1.1: icmp_seq=2 ttl=56 time=3.72 ms
64 bytes from 1.1.1.1: icmp_seq=3 ttl=56 time=4.07 ms
64 bytes from 1.1.1.1: icmp_seq=4 ttl=56 time=3.82 ms

--- 1.1.1.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 3.219/3.709/4.073/0.310 ms
~~~

La estación recibió las cuatro respuestas, con un tiempo medio de ida y vuelta de 3,709 ms. La [prueba inicial](../04-conectividad/README.md) se ejecutó en el propio firewall. Esta segunda medición confirma que un cliente de la LAN también alcanza el destino externo.

## 12. Comprobar la resolución de nombres

Después de alcanzar una IP externa, ejecutamos `getent ahostsv4 example.org` para comprobar si openSUSE podía obtener direcciones IPv4 a partir de un nombre.

~~~text
104.20.26.136   STREAM example.org
104.20.26.136   DGRAM
104.20.26.136   RAW
172.66.157.237  STREAM
172.66.157.237  DGRAM
172.66.157.237  RAW
~~~

Las seis líneas corresponden a **dos direcciones IPv4**. Cada una aparece para tres tipos de socket. Ambas coinciden con los [registros A obtenidos desde OPNsense](../04-conectividad/README.md). La consulta confirma que la estación resuelve el nombre, aunque la salida de `getent` no identifica el servidor DNS utilizado.

## 13. Verificar el certificado del panel de OPNsense

Antes de introducir credenciales, comprobamos que el certificado presentado a ITB-ADMIN01 correspondía al de ITB-FW01.

1. Abrimos `https://10.10.10.1` en Firefox. Apareció el formulario de acceso y el navegador indicó que había una excepción de seguridad.
2. En **Más información del sitio → Seguridad** comprobamos que la conexión usaba TLS 1.3 y que el certificado era autofirmado.
3. En **Ver certificado → Huellas digitales** comparamos los 32 bytes de la huella SHA-256 con los que mostraba la [consola del firewall tras configurar la LAN](../05-lan-dhcp/README.md).

**Resultado.** Las huellas coincidieron por completo. Confirmamos el acceso al formulario HTTPS y la identidad del certificado en esta sesión. El siguiente paso fue iniciar sesión y revisar los ajustes del firewall.

## Pruebas pendientes

| Prueba | Método | Resultado esperado |
|---|---|---|
| Concesión DHCP | Comparar `nmcli device show` con el registro de OPNsense | MAC e IPv4 coincidentes, prefijo /24 y DNS asignado |

---

[← Configuración de la LAN y DHCP](../05-lan-dhcp/README.md) · [Índice](../README.md) · [07 · Asistente de OPNsense →](../07-asistente-opnsense/README.md)
