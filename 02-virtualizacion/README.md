# 02 · Virtualización

[Portada](../README.md) · [Diseño de red](../01-arquitectura/README.md)

## ITB-FW01 en VirtualBox

| Recurso | Configuración observada | Función |
|---|---|---|
| Sistema invitado | FreeBSD de 64 bits | Perfil de la VM para OPNsense |
| Disco virtual | `ITB-FW01.vdi` · 40 GiB · `ada0` | Destino de la instalación |
| Unidad óptica | ISO de OPNsense · `cd0` | Arranque del instalador |
| Red interna | `ITB-SERVIDORES` · cable conectado | Conexión con otras VM de la misma red interna |

## Antes de configurar las interfaces

La WAN prevista utiliza NAT de VirtualBox. Queda comprobar la correspondencia entre adaptadores de VirtualBox e interfaces de OPNsense. Para identificarlas, compara sus direcciones MAC antes de asignar LAN y WAN.

[Siguiente práctica · Arrancar desde la ISO](../04-firewall/opnsense/01-arranque.md)
