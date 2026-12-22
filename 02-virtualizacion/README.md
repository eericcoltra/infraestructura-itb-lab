# 02 · Virtualización

[Portada](../README.md) · [03 · Redes](../03-redes/README.md) · [Diseño de red](../01-arquitectura/README.md)

## ITB-FW01 en VirtualBox

| Recurso | Configuración observada | Función |
|---|---|---|
| Sistema invitado | FreeBSD de 64 bits | Perfil de la VM para OPNsense |
| Disco virtual | `ITB-FW01.vdi` · 40 GiB · `ada0` | Destino de la instalación |
| Unidad óptica | ISO de OPNsense · `cd0` | Arranque del instalador |
| Red interna | `ITB-SERVIDORES` · cable conectado | Conexión con otras VM de la misma red interna |

## Antes de configurar las interfaces

El adaptador 1 usa NAT y corresponde a em0. El adaptador 2 usa ITB-SERVIDORES y corresponde a em1. [Ver comprobación por MAC](../04-firewall/opnsense/03-interfaces.md).

[Siguiente práctica · Arrancar desde la ISO](../04-firewall/opnsense/01-arranque.md)

## ITB-ADMIN01 · Estación de administración

La estación utiliza un único adaptador de red interna. Desde ella se comprobarán el acceso al panel HTTPS de OPNsense y la salida a Internet a través del firewall.

| Recurso | Configuración |
|---|---|
| CPU y memoria | 2 vCPU y 4 GiB de RAM |
| Arranque y vídeo | EFI, VMSVGA con 128 MB |
| Almacenamiento | VDI de 50 GiB en SATA, identificado como sda |
| Red | Intel PRO/1000 MT Desktop en ITB-SERVIDORES |
| Instalación | ISO offline de openSUSE Leap 16.1 x86_64 |
| Entorno | KDE Plasma, teclado español y zona Europe/Madrid |

### Dirección observada durante la instalación

Con la red en modo automático, el instalador mostró **10.10.10.194**. La dirección pertenece al [rango DHCP configurado en OPNsense](../04-firewall/opnsense/05-lan.md). Antes de aplicar la IP fija prevista (10.10.10.10), queda comprobar la concesión, la ruta predeterminada y los DNS desde el sistema instalado.

### Instalación en disco

El resumen confirmó el nombre ITB-ADMIN01, la cuenta local de administración y una estimación de 6,23 GiB para el software. El instalador completó la preparación del sistema e inició la instalación de paquetes. Quedan pendientes la finalización y el arranque desde el disco virtual.


| Fase | Capturas |
|---|---|
| VirtualBox | [Recursos y adaptador](img/25-admin01.png) · [Arranque EFI](img/26-arranque-admin01.png) |
| Instalador | [Producto](img/27-modo-leap.png) · [Modos disponibles](img/28-modos.png) |
| Configuración | [Software](img/30-software.png) · [Escritorios](img/31-escritorios.png) · [Opciones de autenticación](img/32-autenticacion.png) |
| Progreso | [Inicio de la instalación de paquetes](img/35-instalacion.png) |
