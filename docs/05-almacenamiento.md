# 05 - Almacenamiento en Proxmox

## Objetivo
Mostrar cómo amplié el almacenamiento de la VM de Proxmox, cómo quedó organizado
el almacenamiento del nodo y cómo preparé las ISO de instalación para mis VMs.

## Ajustes en el almacenamiento de Proxmox

Si bien mencioné antes que en total tenía 250 GB, en realidad la VM de Proxmox se creó
con 150 GB. Luego de crearla, decidí que no sería suficiente para mis VMs, así que la
amplié a 250 GB desde VMware.

### El problema

Ampliar el disco en VMware solo agranda el disco virtual: Proxmox sigue usando la partición
y el volumen LVM del tamaño anterior. Hay que ejecutar unos comandos para que el nodo
aproveche el espacio nuevo y para repartirlo según lo que necesite. Antes de hacerlo, saqué
un snapshot de la VM en VMware y revisé el estado actual con `lsblk`, `pvs`, `vgs` y `lvs`:

![Estado del almacenamiento antes de la ampliación](../Imagenes/almacenamiento-antes.png)

El disco `nvme0n1` ya mostraba 250 GB, pero la partición `nvme0n1p3` (donde vive LVM)
seguía en 149 GB y `local-lvm` en unos 76 GB.

| Volumen | Tamaño antes | Para qué sirve |
|---|---|---|
| `pve-root` | 47.4 GB | Sistema y almacenamiento `local` (ISO) |
| `pve-swap` | 7.5 GB | Memoria de intercambio |
| `pve-data` | 76.1 GB | `local-lvm` (discos de las VMs) |

### La solución

Ejecuté estos comandos en la Shell del nodo:

```
apt install -y cloud-guest-utils
growpart /dev/nvme0n1 3
pvresize /dev/nvme0n1p3
lvextend -l +100%FREE pve/data
```

| Comando | Qué hace |
|---|---|
| `apt install -y cloud-guest-utils` | Instala `growpart`, la herramienta para agrandar particiones |
| `growpart /dev/nvme0n1 3` | Agranda la partición 3 hasta ocupar el espacio nuevo del disco |
| `pvresize /dev/nvme0n1p3` | Le avisa a LVM que su volumen físico creció |
| `lvextend -l +100%FREE pve/data` | Da todo el espacio libre a `local-lvm` |

![Comandos de ampliación ejecutados](../Imagenes/almacenamiento-comandos.png)

No amplié `pve-root` porque los 47 GB de `local` alcanzan para las ISO que voy a usar,
así que todo el espacio nuevo fue a `local-lvm`.

### Resultado

`local-lvm` pasó de 76 GiB a 192 GiB, y `vgs` muestra 0 de espacio libre sin asignar.

![Estado del almacenamiento después de la ampliación](../Imagenes/almacenamiento-despues.png)

![local-lvm en el panel web de Proxmox](../Imagenes/almacenamiento-panel-web.png)

> Nota: los comandos de Linux muestran el tamaño en GiB (base 1024) y el panel web
> de Proxmox en GB (base 1000), por eso `local-lvm` aparece como 192 GiB en la consola
> y como 206 GB en el panel. Es la misma capacidad.

## Cómo está organizado el almacenamiento

| Almacenamiento | Tamaño | Qué guarda |
|---|---|---|
| `local` | ~47 GB | ISO, plantillas de contenedores y respaldos |
| `local-lvm` | ~192 GB | Discos de las VMs (thin provisioning: un disco solo ocupa lo que la VM escribe, es decir, no asigna todo el almacenamiento de golpe) |

## ISO de instalación

Subí las ISO desde **Nodo > local > ISO Images** (opción *Upload* o *Download from URL*).

| ISO      | Para qué         |        Tamaño     |
|----------|------------------|-------------------|
| OPNsense | Firewall del lab | 1.96 GiB (2.1 GB) |
|Kali Linux|Monitoreo y tests | 4.70 GiB (5.04 GB)|
|Ubuntu server|Servicios web  | 2.30 GiB (2.47 GB)|
|Windows server 2022|AD, DNS, DHCP | 4.71 GiB (5.06 GB)|

![ISO disponibles en local](../Imagenes/almacenamiento-iso.png)

## Problemas que tuve
- El disco no se llamaba `sda` sino `nvme0n1`, así que adapté los comandos. En `growpart`
  el número de partición va separado por un espacio (`nvme0n1 3`), y en `pvresize` va pegado
  con una `p` (`nvme0n1p3`).