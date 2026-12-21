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

El aviso identifica únicamente `ada0`. Tras revisar el destino, se confirmó el borrado con YES. La instalación está en curso. Queda verificar el arranque desde el disco sin la ISO.

[Anterior · Arranque](01-arranque.md) · [Índice del firewall](../README.md)
