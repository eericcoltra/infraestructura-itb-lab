# 05 · Configuración de la LAN y DHCP

[← Pruebas de conectividad del firewall](../04-conectividad/README.md) · [Índice](../README.md) · [Estación de administración con openSUSE →](../06-opensuse/README.md)

Con la salida de ITB-FW01 comprobada, cambiamos la LAN de fábrica por la subred definida en el diseño. El firewall necesitaba una dirección estable y los clientes debían poder conectarse sin configurar cada equipo a mano.

## 1. Seleccionar la interfaz interna

Salimos de la shell con `exit` y abrimos **2 → Set interface IP address**. Elegimos **1 → LAN (em1)** para conservar intacta la WAN que acabábamos de probar.

<details>
<summary>Ver captura · Identificación de la LAN en el menú de consola</summary>

![Identificación de la LAN en el menú de consola](img/01-seleccion-lan.png)

</details>

Respondimos `n` al uso de DHCP para la propia interfaz. Así pudimos fijar la IP que utilizarían los clientes como puerta de enlace.

<details>
<summary>Ver captura · Configuración manual de la IPv4 de em1</summary>

![Configuración manual de la IPv4 de em1](img/02-ipv4-manual.png)

</details>

## 2. Aplicar la subred

Introdujimos `10.10.10.1` y el prefijo `24`, equivalente a la máscara `255.255.255.0`. Dejamos vacía la puerta de enlace ascendente porque OPNsense está conectado directamente a esta LAN.

<details>
<summary>Ver captura · Dirección, prefijo y campo de puerta de enlace</summary>

![Dirección, prefijo y campo de puerta de enlace](img/03-prefijo.png)

</details>

Para esta fase trabajamos con IPv4. Descartamos el seguimiento de la WAN para IPv6, respondimos `n` a DHCPv6 y dejamos vacía la dirección IPv6 manual de la LAN.

<details>
<summary>Ver captura · Opciones de IPv6 tras configurar la subred</summary>

![Opciones de IPv6 tras configurar la subred](img/04-ipv6.png)

</details>

## 3. Activar el servidor DHCP

Aquí el asistente preguntó por el servicio que entrega direcciones a los clientes. Respondimos `y`. En el primer paso habíamos configurado cómo obtiene su propia dirección el firewall.

<details>
<summary>Ver captura · Activación del servicio DHCP para la LAN</summary>

![Activación del servicio DHCP para la LAN](img/05-servidor-dhcp.png)

</details>

Definimos el intervalo `10.10.10.100`–`10.10.10.199`. Son 100 direcciones. Tanto el firewall (.1) como la futura IP fija de administración (.10) quedan fuera del rango.

<details>
<summary>Ver captura · Límites del rango DHCP y opción de protocolo web</summary>

![Límites del rango DHCP y opción de protocolo web](img/06-rango-dhcp.png)

</details>

## 4. Comprobar el resultado en consola

Respondimos `n` al cambio de HTTPS a HTTP. Tras aplicar los cambios, la consola anunció el panel en https://10.10.10.1 y mostró una nueva huella SHA-256. La usaremos para contrastar el certificado desde el navegador.

<details>
<summary>Ver captura · LAN en 10.10.10.1/24 y WAN en 10.0.2.15/24</summary>

![LAN en 10.10.10.1/24 y WAN en 10.0.2.15/24](img/07-consola-https.png)

</details>

La WAN conservó su dirección. Para comprobar la asignación DHCP y el acceso al panel desde dentro de la red, preparamos la estación de administración.

---

[← Pruebas de conectividad del firewall](../04-conectividad/README.md) · [Índice](../README.md) · [Estación de administración con openSUSE →](../06-opensuse/README.md)
