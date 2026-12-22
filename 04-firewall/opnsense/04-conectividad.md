# 04 · Validación de conectividad IPv4 y DNS

[Firewall](../README.md) · [Asignación de interfaces](03-interfaces.md)

## Objetivo y alcance

Comprobar la salida IPv4 y la resolución DNS desde ITB-FW01 antes de modificar el direccionamiento LAN. El tráfico generado en el firewall no permite validar el reenvío desde los clientes.

## Estado de partida

VirtualBox indica que ITB-FW01 está en ejecución y ambos cables virtuales están conectados. La [última captura de consola](img/14-dhcp.png) aporta las direcciones de referencia. La concesión DHCP puede cambiar tras un reinicio.

| Función | Interfaz | Conexión | Última IPv4 observada |
|---|---|---|---|
| WAN | em0 | NAT | 10.0.2.15/24 por DHCP |
| LAN | em1 | ITB-SERVIDORES | 192.168.1.1/24 |

## Procedimiento de validación

Abrir **8 · Shell** en la consola de OPNsense. Ejecutar cada prueba por separado y conservar la salida completa. Volver al menú con `exit`.

| ID | Comando | Criterio de aceptación | Estado |
|---|---|---|---|
| IP-01 | `ping -c4 1.1.1.1` | Respuesta a cada solicitud ICMP | Superada (4/4) |
| DNS-01 | `drill example.org` | Código NOERROR y registro A en ANSWER SECTION | Superada |
| DNS-02 | Repetir dos veces la consulta DNS-01 | Comparar TTL y latencia | Compatible con caché |

## IP-01 · Resultado

ITB-FW01 recibió cuatro respuestas de 1.1.1.1 (secuencias 0 a 3), con TTL 57 y un 0 % de pérdida en la muestra. Se enviaron cuatro solicitudes en lugar de las tres previstas.

| RTT mínimo | RTT medio | RTT máximo | Desviación estándar |
|---|---|---|---|
| 3,095 ms | 3,288 ms | 3,419 ms | 0,127 ms |

![IP-01 · Respuestas ICMP desde 1.1.1.1](img/15-ip-01.png)

La prueba acredita conectividad IPv4 con ese destino desde el firewall.

## DNS-01 · Resultado

La consulta `drill example.org` al servidor local `127.0.0.1` devolvió `NOERROR` en 676 ms. Se recibieron dos registros A con TTL de 300 segundos, `104.20.26.136` y `172.66.157.237`. Las direcciones pueden variar en futuras consultas.

![DNS-01 · Respuesta del servidor local](img/16-dns-01.png)

El resultado valida la resolución desde ITB-FW01. Queda comprobarla desde un cliente de la LAN.

## DNS-02 · Comportamiento de la caché

Se repitió `drill example.org` sin cambiar el servidor local (127.0.0.1). Las tres respuestas contienen los mismos dos registros A.

| Consulta | Hora de la VM | TTL restante | Tiempo informado |
|---|---|---|---|
| Referencia DNS-01 | 10:41:19 | 300 s | 676 ms |
| Primera repetición | 10:43:49 | 151 s | 0 ms |
| Segunda repetición | 10:44:06 | 134 s | 0 ms |

El TTL disminuyó 17 segundos en un intervalo de 17 segundos. Junto con los tiempos registrados, el resultado es compatible con la reutilización de una respuesta en caché. La medición en milisegundos no permite determinar la duración exacta de las repeticiones.

![DNS-02 · TTL y tiempo de las dos consultas](img/17-dns-02.png)

## Interpretación de resultados

- **IP-01**. Registrar paquetes enviados y recibidos, porcentaje de pérdida y latencia media. Si hay pérdida parcial, repetir la prueba con una muestra mayor. Si no hay respuestas, comprobar la IPv4 de em0 y la ruta por defecto con `netstat -rn -f inet`. El filtrado de ICMP también puede impedir una respuesta.
- **DNS-01**. Registrar el servidor consultado, el código de respuesta y la dirección devuelta. Una respuesta en caché puede ser válida aunque el enlace exterior haya dejado de funcionar.

## Siguiente fase

Tras revisar los resultados, configurar la LAN en 10.10.10.1/24 y validar el acceso desde ITB-ADMIN01 en una prueba independiente.
