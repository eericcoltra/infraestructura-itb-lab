# ITB Infrastructure Lab

**ASIR · Redes y administración de sistemas**<br>
Laboratorio personal en VirtualBox para construir una red educativa con equipos virtuales, gestionar sus servicios y comprobar qué tráfico puede cruzar el firewall.

[Arquitectura](01-arquitectura/README.md) · [Máquinas virtuales](02-virtualizacion/README.md) · [Firewall](04-firewall/README.md) · [Historial](CHANGELOG.md)

> **En curso · ITB-FW01**<br>
> Se ha iniciado la [instalación de OPNsense 26.7 con ZFS](04-firewall/opnsense/02-instalacion.md). El siguiente paso es comprobar que arranca desde el disco virtual sin la ISO.

## Topología inicial prevista

```mermaid
flowchart LR
    A["ITB-ADMIN01<br/>openSUSE · 10.10.10.10"] -->|"ITB-SERVIDORES"| B["ITB-FW01<br/>OPNsense · 10.10.10.1"]
    B -->|"WAN"| C["NAT de VirtualBox"] --> D["Internet"]
    style B fill:#963e1f,color:#fff,stroke:#e89160
```

La primera prueba de red consistirá en comprobar que el equipo de administración alcanza la interfaz LAN del firewall. La salida a Internet se verificará por separado.

## Recorrido del laboratorio

| Área | Trabajo documentado | Estado |
|---|---|---|
| [01 · Arquitectura](01-arquitectura/README.md) | Topología, direccionamiento y puerta de enlace | Diseño inicial |
| [02 · Virtualización](02-virtualizacion/README.md) | Disco, ISO y adaptadores de ITB-FW01 | En curso |
| 03 · Redes | MikroTik CHR, rutas y VLAN | Previsto |
| [04 · Firewall](04-firewall/README.md) | [Arranque](04-firewall/opnsense/01-arranque.md) e [instalación](04-firewall/opnsense/02-instalacion.md) | En curso |
| 05 · Servidores | LDAP, Kerberos, DNS, Samba y PXE | Previsto |
| 06 · Clientes | openSUSE, perfiles y almacenamiento DADES | Previsto |
| 07 · Administración | Veyon y SSH | Previsto |
| 08 · Seguridad | Permisos y configuración segura | Previsto |
| 09 · Monitorización | Zabbix y Wazuh | Previsto |
| 10 · Copias de seguridad | Copias y pruebas de restauración | Previsto |

## Cómo documentar una práctica

Usa la [plantilla de sesión](plantillas/sesion.md) para registrar el objetivo, los cambios y la prueba realizada. Guarda las capturas revisadas junto a la guía de cada servicio. Utiliza datos ficticios y excluye credenciales y claves privadas.
