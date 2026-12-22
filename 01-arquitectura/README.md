# 01 · Arquitectura prevista

[Portada](../README.md) · [03 · Redes](../03-redes/README.md) · [Virtualización](../02-virtualizacion/README.md)

## Diseño inicial de la red

```mermaid
flowchart LR
    A["ITB-ADMIN01 · openSUSE"] -->|"Red interna ITB-SERVIDORES"| B["ITB-FW01 · OPNsense"]
    B -->|"WAN · NAT de VirtualBox"| C["Internet"]
```

| Equipo | Interfaz | Dirección |
|---|---|---|
| ITB-ADMIN01 | Red interna ITB-SERVIDORES | 10.10.10.10/24 |
| ITB-FW01 | LAN · red interna ITB-SERVIDORES | 10.10.10.1/24 |
| ITB-FW01 | WAN · NAT de VirtualBox | Asignada por VirtualBox |

La puerta de enlace prevista para ITB-ADMIN01 es 10.10.10.1.
