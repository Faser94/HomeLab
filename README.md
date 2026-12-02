# 🏠 HomeLab

Laboratorio personal para experimentar con virtualización, redes, servicios autoalojados y automatización, montado sobre un portátil reutilizado. Todo está documentado paso a paso, **incluidos los errores y cómo los resolví**.

![Proxmox](https://img.shields.io/badge/Proxmox_VE-9-E57000?logo=proxmox&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![KVM](https://img.shields.io/badge/KVM%20%2B%20LXC-virtualización-4B8BBE)
![Estado](https://img.shields.io/badge/fase%200-completada-2ea44f)

## Hardware

| Equipo | Rol | Specs |
|---|---|---|
| HP Pavilion (portátil) | Hipervisor Proxmox VE, "cerebro" del lab | i5-8300H (4C/8T) · 8 GB DDR4 · SSD 128 GB + HDD 1 TB · Ethernet |

## Arquitectura

```mermaid
flowchart TB
    internet((Internet)) --- router["Router doméstico<br/>192.168.1.1"]
    router --- win["Portátil Windows<br/>(cliente: navegador, SSH, RDP)"]
    router -- "cable · eno1" --- pve

    subgraph pve["pve · Proxmox VE 9 sobre Debian 13 · 192.168.1.10"]
        direction TB
        vmbr0{{"bridge vmbr0"}}
        vm101["VM 101 · clase<br/>Debian 13 + Xfce<br/>192.168.1.20"]
        ct100["CT 100 · prueba<br/>LXC Debian 13"]
        vmbr0 --- vm101
        vmbr0 --- ct100
        ssd[("SSD 128 GB · local<br/>sistema + discos de VMs/CT")]
        hdd[("HDD 1 TB · hdd<br/>ISOs, plantillas, backups")]
    end

    win -. "https :8006 · SSH (clave) · RDP" .-> pve
```

## Servicios

| Servicio | Tipo | Para qué | Estado |
|---|---|---|---|
| Proxmox VE 9 (kernel 7.0) | Host · 192.168.1.10 | Virtualización (KVM + LXC), instalado sobre Debian 13 | ✅ Funcionando |
| `clase` (VM 101) | VM · 192.168.1.20 | Debian 13 + Xfce para la carrera, usado por SSH y Escritorio remoto desde Windows | ✅ Funcionando |
| `prueba` (CT 100) | LXC · DHCP | Contenedor de pruebas (backup/restore) | 🧪 Pruebas |

## Documentación

0. [Hoja de ruta por fases](docs/00-hoja-de-ruta.md)
1. [Portátil como servidor de virtualización (Proxmox VE)](docs/01-servidor-proxmox-portatil.md)
   - [Alternativa usada: Proxmox sobre Debian 13](docs/01b-proxmox-sobre-debian.md)
3. [Desplegar la web del proyecto ABP en Docker](docs/03-web-abp-docker.md) *(planificación provisional)*

## Qué he aprendido

**Fase 0 · Servidor Proxmox**
- **Diagnosticar antes de cambiar de método.** El instalador fallaba de cuatro formas distintas; la causa real (un pendrive y un puerto USB defectuosos) apareció al leer el log del instalador (`Ctrl+Alt+F4`): `USB disconnect`, `error -71` y `bad sha256sum`.
- **Hay más de un camino para el mismo resultado:** Proxmox VE es Debian con paquetes extra, así que instalar Debian netinst y añadir Proxmox encima resolvió el problema del USB.
- **Redes en Linux:** IP fija con `ifupdown` en el host y con NetworkManager (`nmcli`) en la VM; DNS (`/etc/resolv.conf`); bridges (`vmbr0`) para conectar VMs a la LAN, y cómo recuperar la red desde la consola local cuando se pierde.
- **Snapshots vs backups:** las VMs en qcow2 admiten snapshots; los LXC en almacenamiento tipo directorio no, así que se protegen con backup + restore (probado).
- **Seguridad básica:** SSH solo con clave ed25519 (sin contraseñas, sin login de root por contraseña), 2FA TOTP en la web de Proxmox y ningún puerto expuesto a Internet.
- **Exprimir hardware modesto:** reparto SSD/HDD, presupuesto de RAM con 8 GB, portátil 24/7 con la tapa cerrada, pantalla apagada, `powertop` y GPU dedicada en reposo (35–37 °C).

## Próximos pasos

- **Fase 1:** acceso remoto seguro con Tailscale o WireGuard, DNS local y bloqueo de publicidad (AdGuard Home / Pi-hole), nombres `*.home.arpa`.
- **Web del proyecto ABP:** alojar la web de clase (Python + BD en Docker Compose) en una VM Docker, con acceso por Tailscale y Cloudflare Tunnel: ver el [plan](docs/03-web-abp-docker.md).
- Reverse proxy con HTTPS, monitorización, backups 3-2-1 e infraestructura como código: ver la [hoja de ruta](docs/00-hoja-de-ruta.md).
