# infraestructura-itb-lab
Laboratorio personal de ASIR en VirtualBox para aprender redes, administración de sistemas y seguridad.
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

La puerta de enlace de ITB-ADMIN01 es 10.10.10.1.
