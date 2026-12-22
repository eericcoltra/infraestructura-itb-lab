# 10 · Resolución DNS inversa de la LAN

[← 09 · Diagnóstico DNS](../09-diagnostico-dns/README.md) · [Índice](../README.md) · [Historial](../CHANGELOG.md)

## 1. Comprobar la consulta inversa

Desde openSUSE ya podíamos obtener la IP de `ITB-ADMIN01.itb.internal`. Al preguntar a OPNsense qué nombre correspondía a `10.10.10.10`, recibimos `NXDOMAIN`.

![La consulta directa devuelve la IP reservada y la inversa falla](capturas/antes.png)

## 2. Localizar el registro PTR

Desde la consola de ITB-FW01 consultamos el registro PTR directamente en Dnsmasq. El servicio ya conocía el nombre de la estación.

```sh
drill -p 53053 @127.0.0.1 10.10.10.10.in-addr.arpa PTR
```

![Dnsmasq devuelve ITB-ADMIN01.itb.internal](capturas/dnsmasq.png)

Repetimos la consulta en el puerto de Unbound. Obtuvimos el mismo error que desde openSUSE. La sección de autoridad hacía referencia a `10.in-addr.arpa`.

```sh
drill -p 53 @127.0.0.1 10.10.10.10.in-addr.arpa PTR
```

![Unbound responde NXDOMAIN en el puerto 53](capturas/unbound.png)

## 3. Reenviar la zona inversa a Dnsmasq

La regla de `itb.internal` solo cubría los nombres de ese dominio. Para la red `10.10.10.0/24`, las consultas inversas pertenecen a la zona `10.10.10.in-addr.arpa`. El cuarto octeto identifica al equipo dentro de esa zona.

En **Services → Unbound DNS → Query Forwarding** añadimos la zona inversa con destino `127.0.0.1` y puerto `53053`. Conservamos la regla anterior, guardamos con **Save** y aplicamos los cambios con **Apply**.

![Reglas de reenvío para el dominio y la zona inversa de la LAN](capturas/reenvio.png)

## 4. Verificar desde la estación

Repetimos la consulta inicial desde openSUSE contra el DNS de la LAN.

```sh
nslookup 10.10.10.10 10.10.10.1
```

La respuesta fue `ITB-ADMIN01.itb.internal`. La consulta inversa de la IP reservada devolvió el mismo nombre que habíamos usado en la consulta directa.

![Respuesta PTR correcta desde openSUSE](capturas/despues.png)

[11 · Copia de OPNsense →](../11-backup-opnsense/README.md)
