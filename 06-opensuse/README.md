# 06 · Estación de administración con openSUSE

[← Configuración de la LAN y DHCP](../05-lan-dhcp/README.md) · [Índice](../README.md) · [Historial](../CHANGELOG.md)

Necesitábamos un equipo dentro de ITB-SERVIDORES para administrar OPNsense desde el navegador y comprobar la red desde el punto de vista de un cliente. Elegimos openSUSE Leap 16.1 con escritorio gráfico y la ISO offline para instalar el sistema sin depender de la salida a Internet que aún teníamos que verificar.

## 1. Crear ITB-ADMIN01

En VirtualBox configuramos la estación con un único adaptador conectado al mismo segmento que la LAN del firewall. Mantuvimos ITB-FW01 encendido para que pudiera atender las solicitudes DHCP.

| Recurso | Configuración |
|---|---|
| Procesador y memoria | 2 vCPU y 4 GiB |
| Arranque y vídeo | EFI, VMSVGA con 128 MB |
| Disco | VDI de 50 GiB en SATA |
| Red | Intel PRO/1000 MT Desktop en ITB-SERVIDORES |

<details>
<summary>Ver captura · Recursos, ISO y adaptador de la estación</summary>

![Recursos, ISO y adaptador de la estación](img/01-recursos.png)

</details>

## 2. Arrancar desde la ISO

Seleccionamos **Install Leap 16.1 (x86_64)** para iniciar el instalador.

<details>
<summary>Ver captura · Opción de instalación en el menú EFI</summary>

![Opción de instalación en el menú EFI](img/02-arranque.png)

</details>

En el asistente elegimos Leap 16.1 para acceder a las modalidades de instalación.

<details>
<summary>Ver captura · Selección del producto</summary>

![Selección del producto](img/03-producto.png)

</details>

Cambiamos el idioma y el teclado a español. El asistente ofrecía los modos Estándar e Inmutable. Para practicar la gestión directa de paquetes habíamos previsto el modo Estándar.

<details>
<summary>Ver captura · Modalidades y distribución del teclado</summary>

![Modalidades y distribución del teclado](img/04-modos.png)

</details>

## 3. Revisar la red antes de instalar

El primer resumen mostró **10.10.10.194** en modo automático. La IP pertenece al rango de la LAN. Dejamos la conexión en automático para poder comprobar la concesión después del arranque. La dirección fija prevista, `10.10.10.10`, sigue pendiente.

<details>
<summary>Ver captura · Primera IPv4 observada y disco sda de 50 GiB</summary>


</details>

## 4. Preparar el escritorio

El perfil inicial ocupaba 2,14 GiB y no incluía escritorio. Abrimos **Software → Seleccione un escritorio** para poder trabajar con el navegador y la terminal en la misma sesión.

<details>
<summary>Ver captura · Selección inicial de software sin escritorio</summary>

![Selección inicial de software sin escritorio](img/06-software.png)

</details>

Elegimos **KDE Applications and Plasma Desktop**. El resumen final confirmó la selección y elevó la estimación de espacio a 6,23 GiB.

<details>
<summary>Ver captura · Opciones de escritorio disponibles</summary>

![Opciones de escritorio disponibles](img/07-escritorios.png)

</details>

## 5. Configurar la administración local

En **Autenticación** activamos la creación de un usuario administrador. Esta cuenta permite iniciar sesión y ejecutar tareas administrativas con `sudo`. La captura recoge el estado previo a introducir las credenciales.

<details>
<summary>Ver captura · Opciones de autenticación antes de crear la cuenta</summary>

![Opciones de autenticación antes de crear la cuenta](img/08-autenticacion.png)

</details>

## 6. Revisar el destino e iniciar la instalación

Comprobamos el nombre **ITB-ADMIN01**, la zona **Europe/Madrid**, KDE Plasma y la cuenta local. Verificamos que el destino era `sda` de 50 GiB, el disco virtual creado en el primer paso.

<details>
<summary>Ver captura · Resumen definitivo antes de instalar</summary>


</details>

Pulsamos **Instalar ahora**. El asistente completó la preparación del sistema e inició la instalación de paquetes. Este es el último estado registrado.

<details>
<summary>Ver captura · Inicio de la instalación de paquetes</summary>

![Inicio de la instalación de paquetes](img/10-instalacion.png)

</details>

## Pendiente tras la instalación

Primero comprobaremos el arranque desde el VDI sin la ISO. Después, con la estación todavía en modo automático, haremos las pruebas en este orden.

| Prueba | Método | Resultado esperado |
|---|---|---|
| Concesión DHCP | Comparar `nmcli device show` con el registro de OPNsense | MAC e IPv4 coincidentes, prefijo /24 y DNS asignado |
| Ruta de salida | `ip route` | Ruta predeterminada vía 10.10.10.1 |
| Administración | Abrir https://10.10.10.1 y contrastar la huella con la consola de ITB-FW01 | Certificado coincidente y panel accesible |
| Salida IPv4 | `ping -c 4 1.1.1.1` | Cuatro respuestas |
| Resolución | `getent ahostsv4 example.org` | Al menos una dirección IPv4 |

---

[← Configuración de la LAN y DHCP](../05-lan-dhcp/README.md) · [Índice](../README.md) · [Historial](../CHANGELOG.md)
