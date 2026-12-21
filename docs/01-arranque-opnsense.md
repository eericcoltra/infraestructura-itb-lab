# 01 · Primer arranque de ITB-FW01

**Estado** — Instalador abierto. ZFS aparece resaltado. La instalación continúa en [la segunda parte](02-instalacion-opnsense.md).

[Volver al diseño inicial](../README.md)

## Objetivo

Arrancar OPNsense 26.7 desde la ISO en VirtualBox y distinguir el medio de instalación del disco donde quedará el sistema.

## Red prevista en el README

| Equipo | Conexión | Dirección prevista |
|---|---|---|
| ITB-ADMIN01 (openSUSE) | ITB-SERVIDORES | 10.10.10.10/24 |
| ITB-FW01 (LAN) | ITB-SERVIDORES | 10.10.10.1/24 |
| ITB-FW01 (WAN) | NAT de VirtualBox | Automática |

Ambas interfaces internas pertenecen a 10.10.10.0/24. Para acceder a otras redes, ADMIN01 enviará el tráfico a su puerta de enlace 10.10.10.1. Falta comprobar la comunicación.

## Procedimiento

1. Arrancar ITB-FW01 desde la ISO. La consola detectó la unidad óptica como `cd0` y el disco virtual de 40 GiB como `ada0`.
2. En el importador, dejar el campo vacío y pulsar Intro para continuar sin restaurar una configuración previa.
3. Iniciar sesión como `installer` para abrir el asistente.
4. Revisar la distribución del teclado. La captura muestra US como opción predeterminada. Queda por confirmar la elección final. Conviene probar los símbolos antes de definir una contraseña.

![Selector de distribución del teclado](img/teclado.png)

5. Localizar **Install (ZFS)**. Se propone ZFS para practicar con instantáneas y detección de errores. Un único disco carece de redundancia ante su pérdida.

![Menú de OPNsense 26.7 con ZFS resaltado](img/zfs.png)

## Cómo comprobar el resultado

- [x] El asistente muestra OPNsense 26.7 y ofrece ZFS y UFS.
- [x] Verificar el disco de destino y su capacidad antes de aceptar el borrado.
- [ ] Completar la instalación, retirar la ISO y comprobar que el sistema arranca desde el disco.
- [ ] Confirmar la asignación de LAN y WAN y probar la conexión desde ADMIN01.


