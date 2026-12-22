# 09 · El DNS seguía devolviendo la IP anterior

[← 08 · Reserva DHCP](../08-reserva-dhcp/README.md) · [Índice](../README.md) · [Historial](../CHANGELOG.md)

## 1. Comparar la IP del equipo con la respuesta DNS

Tras renovar la concesión, openSUSE tenía `10.10.10.10/24`, pero `getent` seguía resolviendo `ITB-ADMIN01.itb.internal` como `10.10.10.194`. Al consultar directamente a OPNsense con `nslookup`, obtuvimos la misma IP antigua. El problema también se reproducía fuera del resolvedor local de openSUSE.

![Consultas iniciales desde openSUSE con la dirección anterior](capturas/antes.png)

En **Services → Dnsmasq DNS & DHCP → Leases** solo aparecía una concesión para la estación. Figuraba como `static` con la IP reservada, así que mantuvimos la reserva sin cambios.

![Concesión activa de ITB-ADMIN01 en 10.10.10.10](capturas/dhcp.png)

## 2. Aislar el servicio que devolvía la IP antigua

En **Services → Unbound DNS → Query Forwarding** comprobamos que Unbound reenviaba las consultas de `itb.internal` a Dnsmasq en `127.0.0.1:53053`. Desde la consola de ITB-FW01 consultamos el mismo registro A en ambos puertos.

![Regla de reenvío del dominio interno](capturas/reenvio.png)

Dnsmasq ya devolvía la dirección reservada con un TTL de 1 segundo.

```sh
drill -p 53053 @127.0.0.1 ITB-ADMIN01.itb.internal A
```

![Respuesta de Dnsmasq con 10.10.10.10](capturas/dnsmasq.png)

Unbound seguía devolviendo `10.10.10.194` con un TTL de 1861 segundos. La diferencia apuntaba a una respuesta almacenada en su caché.

```sh
drill -p 53 @127.0.0.1 ITB-ADMIN01.itb.internal A
```

![Respuesta antigua de Unbound en el puerto 53](capturas/unbound.png)

## 3. Limpiar la caché del nombre afectado

Para comprobar la hipótesis, eliminamos de la caché de Unbound las entradas de ese nombre y repetimos la consulta. El comando devolvió `ok` y Unbound pasó a responder con `10.10.10.10`.

```sh
unbound-control -c /var/unbound/unbound.conf flush ITB-ADMIN01.itb.internal
drill -p 53 @127.0.0.1 ITB-ADMIN01.itb.internal A
```

![Limpieza selectiva y nueva respuesta de Unbound](capturas/limpieza.png)

## 4. Validar desde openSUSE

Repetimos las dos pruebas iniciales. Tanto la consulta directa al DNS de la LAN como la resolución del sistema devolvieron **10.10.10.10**, la misma dirección que recibió la interfaz por DHCP.

```sh
nslookup ITB-ADMIN01.itb.internal 10.10.10.1
getent ahostsv4 ITB-ADMIN01.itb.internal
```

![nslookup y getent coinciden con la reserva DHCP](capturas/despues.png)

[10 · DNS inverso →](../10-dns-inverso/README.md)
