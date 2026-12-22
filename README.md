# ITB Infrastructure Lab

**ASIR · Redes y administración de sistemas**<br>
Laboratorio personal en VirtualBox para construir una red educativa con equipos virtuales, gestionar sus servicios y comprobar qué tráfico puede cruzar el firewall.

[Arquitectura](01-arquitectura/README.md) · [Máquinas virtuales](02-virtualizacion/README.md) · [Redes](03-redes/README.md) · [Firewall](04-firewall/README.md) · [Historial](CHANGELOG.md)

> **ITB-FW01 · OPNsense 26.7 instalado**<br>
> Tras [corregir la asignación de las interfaces](04-firewall/opnsense/03-interfaces.md), la WAN recibió una IPv4 por DHCP. [Pruebas de IPv4 y DNS superadas desde el firewall](04-firewall/opnsense/04-conectividad.md).

| Interfaz | Red de VirtualBox | Última IPv4 observada | Objetivo |
|---|---|---|---|
| WAN · em0 | NAT | 10.0.2.15/24 | Mantener DHCP |
| LAN · em1 | ITB-SERVIDORES | 10.10.10.1/24 | [Validar DHCP y HTTPS desde la LAN](04-firewall/opnsense/05-lan.md) |

## Topología del laboratorio

```mermaid
flowchart LR
    A["ITB-ADMIN01<br/>openSUSE · IPv4 automática"] -->|"ITB-SERVIDORES"| B["ITB-FW01<br/>OPNsense · 10.10.10.1"]
    B -->|"WAN"| C["NAT de VirtualBox"] --> D["Internet"]
    style B fill:#963e1f,color:#fff,stroke:#e89160
```

**ITB-ADMIN01 · Instalación en curso.** El [instalador de openSUSE Leap 16.1](02-virtualizacion/README.md) muestra 10.10.10.194 por configuración automática. La IP fija prevista es 10.10.10.10. Tras el primer arranque se comprobarán la concesión DHCP, el acceso a OPNsense por HTTPS y la salida a Internet desde la estación.

## Recorrido del laboratorio

| Área | Trabajo documentado | Estado |
|---|---|---|
| [01 · Arquitectura](01-arquitectura/README.md) | Topología, direccionamiento y puerta de enlace | Diseño inicial |
| [02 · Virtualización](02-virtualizacion/README.md) | Configuración de ITB-FW01 e instalación de ITB-ADMIN01 | En curso |
| [03 · Redes](03-redes/README.md) | Direccionamiento IPv4, DHCP y pruebas desde la estación | En curso |
| [04 · Firewall](04-firewall/README.md) | Interfaces, conectividad y [DHCP en la LAN](04-firewall/opnsense/05-lan.md) | En curso |
| 05 · Servidores | LDAP, Kerberos, DNS, Samba y PXE | Previsto |
| 06 · Clientes | openSUSE, perfiles y almacenamiento DADES | Previsto |
| 07 · Administración | Veyon y SSH | Previsto |
| 08 · Seguridad | Permisos y configuración segura | Previsto |
| 09 · Monitorización | Zabbix y Wazuh | Previsto |
| 10 · Copias de seguridad | Copias y pruebas de restauración | Previsto |

## Cómo documentar una práctica

Usa la [plantilla de sesión](plantillas/sesion.md) para registrar el objetivo, los cambios y la prueba realizada. Guarda las capturas revisadas junto a la guía de cada servicio. Utiliza datos ficticios y excluye credenciales y claves privadas.
