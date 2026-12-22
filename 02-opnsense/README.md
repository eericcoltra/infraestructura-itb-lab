# 02 · Instalación de OPNsense

[← Diseño de la red](../01-arquitectura/README.md) · [Índice](../README.md) · [Identificación de WAN y LAN →](../03-redes/README.md)

El primer objetivo era que ITB-FW01 arrancase por sí solo. Para distinguir el instalador del sistema instalado, comprobamos qué dispositivo correspondía a la ISO y cuál al disco donde se guardarían los cambios.

## 1. Preparar la máquina virtual

Creamos ITB-FW01 con el perfil FreeBSD de 64 bits, un disco de 40 GiB y dos adaptadores. Conectamos el primero a NAT y el segundo a la red interna ITB-SERVIDORES. Montamos la ISO de OPNsense 26.7.

Durante el arranque identificamos `cd0` como unidad óptica y `ada0` como disco virtual. Dejamos vacío el importador para iniciar una instalación limpia y entramos como `installer`.

## 2. Revisar el teclado y elegir el sistema de archivos

Revisamos la distribución antes de introducir credenciales porque la posición de los símbolos cambia entre teclados. El asistente mostraba US por defecto.

<details>
<summary>Ver captura · Distribución inicial del teclado</summary>

![Distribución inicial del teclado](img/01-teclado.png)

</details>

Elegimos **Install (ZFS)** para poder trabajar con instantáneas y comprobación de integridad. El siguiente paso fue definir cómo utilizar el almacenamiento disponible.

<details>
<summary>Ver captura · Selección de ZFS en el instalador</summary>

![Selección de ZFS en el instalador](img/02-zfs.png)

</details>

## 3. Preparar el disco

Elegimos **stripe** porque solo disponíamos de un disco. Con esta configuración, si se pierde el VDI se pierden también las instantáneas que contiene.

<details>
<summary>Ver captura · Organización del almacenamiento con un único disco</summary>

![Organización del almacenamiento con un único disco](img/03-tipo-de-pool.png)

</details>

Marcamos `ada0 VBOX HARDDISK` con Espacio y aceptamos con Intro. La captura muestra el selector antes de marcarlo.

<details>
<summary>Ver captura · Identificación del disco de destino</summary>

![Identificación del disco de destino](img/04-disco.png)

</details>

Revisamos que el aviso de borrado mencionase únicamente `ada0`. Tras comprobarlo, confirmamos con **YES**.

<details>
<summary>Ver captura · Aviso de borrado antes de confirmar</summary>

![Aviso de borrado antes de confirmar](img/05-aviso-de-borrado.png)

</details>

## 4. Terminar la instalación y retirar la ISO

En **Final Configuration** revisamos la opción **Root Password** para administrar el sistema instalado. Las credenciales quedan fuera de la documentación.

<details>
<summary>Ver captura · Menú de configuración final</summary>

![Menú de configuración final](img/06-cuenta-root.png)

</details>

Cuando apareció **Installation Complete**, apagamos la máquina, retiramos la ISO desde **Configuración → Almacenamiento** y mantuvimos conectado el VDI. Así, al volver a encenderla, el arranque dependía del disco instalado.

<details>
<summary>Ver captura · Fin de la instalación y opciones de apagado</summary>

![Fin de la instalación y opciones de apagado](img/07-fin-instalacion.png)

</details>

## 5. Comprobar el primer arranque

La consola de OPNsense apareció con la unidad óptica vacía. La LAN tenía `192.168.1.1/24` en `em0`, mientras que la WAN figuraba en `em1` sin IPv4. Antes de cambiar las direcciones necesitábamos identificar a qué red estaba conectada cada interfaz.

<details>
<summary>Ver captura · Primer arranque desde disco con la WAN sin IPv4</summary>

![Primer arranque desde disco con la WAN sin IPv4](img/08-primer-arranque.png)

</details>

---

[← Diseño de la red](../01-arquitectura/README.md) · [Índice](../README.md) · [Identificación de WAN y LAN →](../03-redes/README.md)
