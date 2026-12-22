# 04 · Pruebas de conectividad del firewall

[← Identificación de WAN y LAN](../03-redes/README.md) · [Índice](../README.md) · [Configuración de la LAN y DHCP →](../05-lan-dhcp/README.md)

Una concesión DHCP confirma que la WAN recibió una dirección. Para comprobar hasta dónde llegaba el tráfico abrimos **8 → Shell** en ITB-FW01. Primero usamos una IP y después un nombre de dominio. Así, si fallaba la segunda prueba, ya tendríamos una referencia independiente de DNS.

## 1. Comprobar la salida IPv4

Ejecutamos `ping -c4 1.1.1.1`. Recibimos las cuatro respuestas, con un 0 % de pérdida en la muestra.

| RTT mínimo | Media | Máximo | Desviación estándar |
|---|---|---|---|
| 3,095 ms | 3,288 ms | 3,419 ms | 0,127 ms |

<details>
<summary>Ver captura · Cuatro respuestas ICMP desde 1.1.1.1</summary>

![Cuatro respuestas ICMP desde 1.1.1.1](img/01-ping-ipv4.png)

</details>

## 2. Consultar el resolvedor local

Ejecutamos `drill example.org`. El servidor local `127.0.0.1` respondió con `NOERROR` y dos registros A, `104.20.26.136` y `172.66.157.237`. La primera consulta tardó 676 ms.

<details>
<summary>Ver captura · Respuesta DNS inicial y servidor consultado</summary>

![Respuesta DNS inicial y servidor consultado](img/02-consulta-dns.png)

</details>

## 3. Comparar las consultas repetidas

Repetimos el mismo comando dos veces para comprobar si se reutilizaba la respuesta. El TTL indica cuánto tiempo de validez le queda a cada registro.

| Hora de la VM | TTL restante | Tiempo informado |
|---|---|---|
| 10:41:19 | 300 s | 676 ms |
| 10:43:49 | 151 s | 0 ms |
| 10:44:06 | 134 s | 0 ms |

<details>
<summary>Ver captura · TTL y latencia de las dos repeticiones</summary>

![TTL y latencia de las dos repeticiones](img/03-cache-dns.png)

</details>

Entre las dos últimas consultas pasaron 17 segundos y el TTL disminuyó otros 17. El resultado es compatible con una respuesta en caché. Los 0 ms reflejan la precisión de la medición.

**Alcance.** Confirmamos conectividad y resolución desde el propio firewall. Para comprobar el reenvío de tráfico hacía falta preparar la LAN y conectar una segunda máquina.

---

[← Identificación de WAN y LAN](../03-redes/README.md) · [Índice](../README.md) · [Configuración de la LAN y DHCP →](../05-lan-dhcp/README.md)
