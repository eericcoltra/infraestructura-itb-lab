# 01 · Diseño de la red

[Índice](../README.md) · [Instalación de OPNsense →](../02-opnsense/README.md)

El laboratorio reproduce una situación cotidiana del aula. Un equipo necesita acceder a servicios de su propia red y salir a Internet. Para poder estudiar ambos recorridos por separado, situamos un firewall entre la estación y la salida de VirtualBox.

## 1. Separar las dos redes

En VirtualBox reservamos el nombre **ITB-SERVIDORES** para la red interna. Las máquinas conectadas a ese segmento pueden comunicarse entre sí. Para la salida exterior elegimos el modo NAT de VirtualBox en un segundo adaptador del firewall.

~~~mermaid
flowchart LR
  A["ITB-ADMIN01"] -->|ITB-SERVIDORES| B["ITB-FW01"]
  B -->|WAN| C["NAT de VirtualBox"]
  C --> D["Internet"]
~~~

## 2. Asignar una función a cada máquina

| Máquina | Conexiones previstas | Función |
|---|---|---|
| ITB-FW01 · OPNsense | Adaptador 1 en NAT y adaptador 2 en red interna | Enrutar el tráfico y servir DHCP en la LAN |
| ITB-ADMIN01 · openSUSE | Un adaptador en la red interna | Administrar el firewall y probar la red desde un cliente |

Con un solo adaptador en la estación evitamos que una conexión NAT adicional le permita salir directamente a Internet. Así podremos comprobar si el tráfico pasa por OPNsense.

## 3. Reservar las direcciones

Elegimos `10.10.10.0/24` para la LAN. El firewall tendrá una dirección estable para que los clientes sepan dónde enviar el tráfico destinado a otras redes.

| Uso previsto | IPv4 | Motivo |
|---|---|---|
| Puerta de enlace | 10.10.10.1 | Dirección fija del firewall y del panel de administración |
| Estación de administración | 10.10.10.10 | Dirección fija prevista fuera del rango dinámico |
| Clientes DHCP | 10.10.10.100–10.10.10.199 | 100 direcciones para asignación automática |

**Orden de montaje.** Primero instalamos el firewall y comprobamos su propia salida. Después configuramos la LAN. Dejamos la estación en modo automático durante la instalación para observar qué dirección recibía antes de aplicar la IP fija.

---

[Índice](../README.md) · [Instalación de OPNsense →](../02-opnsense/README.md)
