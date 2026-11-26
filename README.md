# Lab Proxmox

Laboratorio personal de infraestructura de red y servidores, montado con **Proxmox VE** dentro de
**VMware Workstation**. La idea es reproducir una red empresarial lo más fiel posible a la
realidad (firewall como gateway, redes segmentadas por VLAN, servidores y clientes) y documentar
cada paso, incluidos los errores y cómo los resolví.

> Es un entorno de aprendizaje, no de producción. No incluye contraseñas ni datos reales.

## Topología

```
Internet
   │
NAT de VMware (192.168.100.0/24)
   │
vmbr0 (WAN) ──── [ OPNsense ] ──── vmbr1 (LAN, VLAN aware)
                                      ├─ Gestión (sin VLAN)    10.10.99.0/24
                                      ├─ VLAN 10 Servidores    10.10.10.0/24   (planeado)
                                      ├─ VLAN 20 Clientes      10.10.20.0/24   (planeado)
                                      └─ VLAN 30 DMZ           10.10.30.0/24   (planeado)
```

Decisiones de diseño:
- **El host de Proxmox no es el router.** `vmbr1` es un switch virtual puro, sin IP ni NAT en el host.
  El enrutamiento, el NAT, el DHCP y las reglas viven en el firewall (OPNsense), como en una red real.
- **Gestión separada** de las redes de servidores y clientes.

## Entorno

| Componente | Detalle |
|---|---|
| Equipo host | PC con Ryzen 7 (serie 5000) y 16 GB de RAM |
| Virtualización base | VMware Workstation, red de la VM en NAT |
| Hipervisor del lab | Proxmox VE 9.2.2, anidado (4 vCPU, 8 GB de RAM, 250 GB de disco virtual) |
| Firewall / router | OPNsense 26.7 |

Al ser un entorno anidado y con 8 GB de RAM, algunas VMs se encienden por turnos. Esto también
queda documentado.

## Documentación

| # | Documento | Estado |
|---|---|---|
| 01 | [Preparación del host](docs/01-preparacion-host.md) | ✅ |
| 02 | [Instalación de Proxmox](docs/02-instalacion-proxmox.md) | ✅ |
| 03 | [Interfaz web y configuración inicial](docs/03-interfaz-web-y-config-inicial.md) | ✅ |
| 04 | [Red y bridges](docs/04-red-y-bridges.md) | ✅ |
| 05 | [Almacenamiento](docs/05-almacenamiento.md) | ✅ |
| 06 | [Firewall OPNsense](docs/06-firewall-opnsense.md) | ✅ |
| 07 | Kali Linux como estación de administración | 🔜 |
| 08 | VLANs y enrutamiento entre redes | 🔜 |
| 09 | Ubuntu Server | 🔜 |
| 10 | Plantillas y clones | 🔜 |
| 11 | Windows Server y Active Directory | 🔜 |
| 12 | Servidor web (Apache) | 🔜 |
| 13 | Monitoreo con Zabbix | 🔜 |

Cada documento incluye el objetivo, los pasos con capturas, la verificación y una sección de
**problemas que tuve**.

## Qué se practica en este lab
- Virtualización anidada con Proxmox VE sobre VMware
- Bridges de Linux con soporte de VLAN (VLAN aware)
- Gestión de almacenamiento con LVM: ampliación de disco, volúmenes y thin provisioning
- Firewall y gateway con OPNsense: interfaces WAN/LAN, DHCP y salida a internet
- Segmentación de red con VLANs y administración desde una estación dedicada
- Documentación técnica en Markdown y control de versiones con Git

## Estructura del repositorio

```
lab-proxmox/
├── README.md
├── docs/          documentación paso a paso, numerada por fase
└── Imagenes/      capturas usadas en los documentos
```

## Sobre mí

**Bryan Miguel Polanco Argueta**
Estudiante de Ingeniería en Sistemas, enfocado en redes e infraestructura. Con experiencia de pasantía en soporte IT y redes, me estoy preparando para el CCNA y armé este laboratorio para practicar y documentar lo que aprendo.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Bryan%20Polanco-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bryan-polanco-883b753b3)
[![Correo](https://img.shields.io/badge/Correo-Contactar-D14836?logo=gmail&logoColor=white)](mailto:bryanpolanco.eng@gmail.com)