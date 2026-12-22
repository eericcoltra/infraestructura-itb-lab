# 03 · Identificación de WAN y LAN

[← Instalación de OPNsense](../02-opnsense/README.md) · [Índice](../README.md) · [Pruebas de conectividad del firewall →](../04-conectividad/README.md)

La WAN debía obtener una IPv4 del NAT de VirtualBox. La consola la mostraba sin dirección. Para saber si el problema estaba en la asignación de interfaces, comparamos las direcciones MAC de VirtualBox con las que veía OPNsense.

## 1. Identificar las dos tarjetas

Abrimos **8 → Shell** y revisamos la salida de `ifconfig`. La MAC de `em1` coincidía con el adaptador de la red interna. El enlace estaba activo, pero OPNsense esperaba recibir por ahí la configuración de la WAN.

<details>
<summary>Ver captura · Estado y MAC de em1 en la red interna</summary>

![Estado y MAC de em1 en la red interna](img/01-em1-red-interna.png)

</details>

Con `ifconfig em0` comprobamos que la interfaz con la IP de la LAN estaba conectada al NAT. Las dos funciones estaban invertidas.

<details>
<summary>Ver captura · Dirección IPv4 y MAC de em0</summary>

![Dirección IPv4 y MAC de em0](img/02-em0-nat.png)

</details>

| Adaptador | MAC | Interfaz | Función inicial | Función correcta |
|---|---|---|---|---|
| 1 · NAT | `08:00:27:09:50:dd` | em0 | LAN | WAN |
| 2 · ITB-SERVIDORES | `08:00:27:e1:c1:61` | em1 | WAN | LAN |

## 2. Corregir la asignación

Salimos de la shell con `exit` y elegimos **1 → Assign interfaces**. Respondimos `n` a LAGG y VLAN porque cada red ya tenía su propio adaptador virtual.

<details>
<summary>Ver captura · Interfaces disponibles y direcciones MAC</summary>

![Interfaces disponibles y direcciones MAC](img/03-adaptadores.png)

</details>

Introdujimos `em0` para WAN. El asistente pasó a solicitar la interfaz de la red interna.

<details>
<summary>Ver captura · Selección de WAN completada</summary>

![Selección de WAN completada](img/04-seleccion-wan.png)

</details>

Asignamos `em1` a LAN y dejamos vacía la interfaz opcional. Contrastamos el resumen con la tabla anterior antes de confirmar con `y`.

<details>
<summary>Ver captura · Resumen de interfaces antes de aplicar los cambios</summary>

![Resumen de interfaces antes de aplicar los cambios](img/05-seleccion-lan.png)

</details>

## 3. Verificar la concesión

La WAN recibió `10.0.2.15/24` por DHCP. La LAN conservó de momento `192.168.1.1/24`, ahora en la interfaz correcta. Mantener esa dirección durante la siguiente prueba permitió comprobar la salida exterior antes de modificar la red interna.

<details>
<summary>Ver captura · Primera concesión DHCP en la WAN corregida</summary>

![Primera concesión DHCP en la WAN corregida](img/06-concesion-wan.png)

</details>

---

[← Instalación de OPNsense](../02-opnsense/README.md) · [Índice](../README.md) · [Pruebas de conectividad del firewall →](../04-conectividad/README.md)
