# 02 · Organización del almacenamiento ZFS

Tras elegir **Install (ZFS)** aparece el menú de configuración. La VM dispone de un único disco virtual de 40 GiB.

![Selector de ZFS con stripe resaltado](img/03-stripe.png)

Elegimos **stripe** porque admite un solo disco. Con uno solo, ZFS guarda los datos en él sin redundancia. Un espejo necesitaría al menos dos discos. Las instantáneas del mismo disco se perderían junto con él.

## Selección del disco

![Único disco ada0 resaltado con la casilla vacía](img/04-disco.png)

El instalador ofrece únicamente `ada0 VBOX HARDDISK`. Coincide con el disco de 40 GiB identificado durante el arranque. ZFS usará este disco para crear el conjunto de almacenamiento (pool).

Pulsar Espacio para marcar el disco y después Intro en OK.

## Confirmación de borrado

![Aviso final para ada0 con NO seleccionado](img/05-confirmacion.png)

El aviso identifica únicamente `ada0`. Tras revisar el destino, se confirmó el borrado con YES. La instalación ha llegado al menú final. Queda verificar el arranque desde el disco sin la ISO.

## Configuración final

![Menú Final Configuration con Root Password seleccionado](img/06-configuracion-final.png)

El instalador ha llegado a Final Configuration. Para configurar la cuenta, elegir **Root Password**, introducir dos veces una contraseña única para la cuenta de administración y volver al menú. La contraseña se guarda fuera del repositorio.

## Instalación completada

![Installation Complete con opciones de reinicio y apagado](img/07-instalacion-completa.png)

El instalador confirma que terminó. Falta verificar el arranque autónomo.

1. Elegir **Halt now** y esperar a que VirtualBox indique que la VM está apagada.
2. En **Configuración → Almacenamiento**, seleccionar la ISO y expulsarla con el menú del CD. Mantener conectado ITB-FW01.vdi.
3. Comprobar que la unidad óptica indica **Vacío**, guardar e iniciar la VM.




## Primera sesión en la consola

![Menú de OPNsense 26.7 tras iniciar sesión](img/08-consola.png)

La sesión de root muestra LAN (em0) con 192.168.1.1/24 y WAN (em1) sin dirección visible. Antes de aplicar el diseño previsto, comparar las MAC de ambas interfaces con las de los adaptadores de VirtualBox. VirtualBox muestra la VM encendida, el VDI conectado y la unidad óptica vacía.

[Anterior · Arranque](01-arranque.md) · [Siguiente · Interfaces](03-interfaces.md)
