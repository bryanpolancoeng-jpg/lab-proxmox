# 06 - Firewall OPNsense

## Objetivo
Instalar OPNsense como firewall y router del laboratorio y dejarlo con red desde la consola:
la WAN hacia internet (a través del NAT de VMware) y la LAN hacia la red interna `vmbr1`.
La configuración desde la interfaz web se hace en el siguiente documento.

## ¿Por qué OPNsense?
En una red real, el router de la red interna es un firewall dedicado y no el servidor donde
corren las VMs. Por eso `vmbr1` no tiene IP ni NAT en Proxmox: todo el tráfico de las VMs
pasa por OPNsense, que se encarga del enrutamiento, el DHCP y las reglas de acceso. Además,
OPNsense es gratuito, ligero y se administra por web.

```
Internet ── NAT de VMware ── vmbr0 (WAN) ── [OPNsense] ── vmbr1 (LAN) ── VMs del lab
```

## ISO y creación de la VM
Descargué la ISO desde opnsense.org (arquitectura amd64, imagen tipo dvd). Viene comprimida
en `.bz2`, así que la descomprimí en mi PC antes de subirla a Proxmox, en
**local > ISO Images**.

Creé la VM con estos valores:

| Recurso | Valor |
|---|---|
| ID / Nombre | 100 / OPNsense |
| CPU | 2 cores |
| RAM | 2 GiB |
| Disco | 16 GiB en `local-lvm` (el panel lo muestra como 17G) |
| net0 | VirtIO en `vmbr0` (será la WAN) |
| net1 | VirtIO en `vmbr1` (será la LAN) |

Desactivé la opción *Firewall* en las dos tarjetas, porque el firewall del lab es OPNsense
y no el de Proxmox.

![Hardware de la VM OPNsense](../Imagenes/opnsense-hardware.png)

## Instalación
Arranqué la VM desde la consola de Proxmox e inicié el instalador con el usuario `installer`.
Elegí el sistema de archivos UFS, que consume menos RAM que ZFS,
instalé en el disco de 16 GiB y definí la contraseña de root. Al terminar, quité la ISO del
CD/DVD de la VM para que no volviera a arrancar el instalador.

## Asignación de interfaces
OPNsense nombra las tarjetas a su manera: `net0` y `net1` en Proxmox son `vtnet0` y `vtnet1`
dentro de OPNsense (`vt` viene de VirtIO). Confirmé la correspondencia comparando las MAC de
la pestaña Hardware con las que muestra la consola.

Al terminar la instalación, OPNsense asignó la primera tarjeta como LAN, así que las
interfaces quedaron al revés: la LAN en `vtnet0` (`vmbr0`) y la WAN sin IP en `vtnet1`
(`vmbr1`).

![Interfaces asignadas al revés](../Imagenes/opnsense-interfaz-antes.png)

Lo corregí desde la consola con la opción **1 (Assign interfaces)**: WAN en `vtnet0` y LAN
en `vtnet1`, sin VLANs ni LAGGs.

![Interfaces corregidas](../Imagenes/opnsense-interfaz-despues.png)

## Configuración de la LAN
Con la opción **2 (Set interface IP address)** configuré la LAN:

| Parámetro | Valor |
|---|---|
| IP | `10.10.99.1/24` |
| Gateway upstream | Ninguno |
| Servidor DHCP | Activado, rango `10.10.99.100` a `10.10.99.200` |

No configuré gateway en la LAN porque OPNsense es el gateway de esa red. Su salida a
internet es la WAN, y un firewall debe tener una sola ruta por defecto.

Elegí `10.10.99.0/24` como red de gestión sin etiqueta VLAN, para poder entrar al panel
web desde un cliente (Kali) antes de crear las VLANs de servidores, clientes y DMZ.

## Verificación
La WAN tomó la IP `192.168.100.128/24` por DHCP del NAT de VMware, y la LAN quedó en
`10.10.99.1/24`.

![Menú de OPNsense con la WAN y la LAN](../Imagenes/opnsense-menu-final.png)

Probé la salida a internet con la opción **7 (Ping host)**. El ping a `8.8.8.8` prueba la
conectividad por IP:

![Ping a 8.8.8.8](../Imagenes/opnsense-ping-8888.png)

El ping a `google.com` prueba además la resolución de nombres (DNS):

![Ping a google.com](../Imagenes/opnsense-ping-google.png)

Por último, tomé un snapshot de la VM con el nombre `base-instalada`, como punto de retorno
antes de configurar el firewall desde la web.

## Resultado

| Interfaz | Tarjeta (Proxmox) | Interfaz (OPNsense) | Bridge | IP |
|---|---|---|---|---|
| WAN | net0 | `vtnet0` | `vmbr0` | `192.168.100.128/24` (DHCP) |
| LAN | net1 | `vtnet1` | `vmbr1` | `10.10.99.1/24` |

## Problemas que tuve
- **Interfaces asignadas al revés:** OPNsense tomó la primera tarjeta como LAN, pero mi
  `net0` en `vmbr0` debía ser la WAN. Lo resolví reasignando las interfaces desde la consola,
  después de confirmar la correspondencia con las MAC.
- **Nombres distintos para lo mismo:** al principio me confundió que Proxmox use `net0` y
  OPNsense `vtnet0`. Son la misma tarjeta con nombres de cada sistema.

## Siguiente paso
La LAN todavía no tiene clientes, así que el panel web aún no es accesible. En el siguiente
documento creo una VM de Kali Linux en `vmbr1` para entrar a `https://10.10.99.1` y terminar
la configuración.