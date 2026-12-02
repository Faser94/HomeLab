# 00 · Hoja de ruta del HomeLab

> **Objetivo:** tener un mapa de qué se puede aprender con un HomeLab, en qué orden atacarlo y cómo convertir cada paso en material de portfolio.
>
> **Punto de partida:** un portátil viejo (1 TB) con Proxmox VE ([doc 01](01-servidor-proxmox-portatil.md)). Todo lo demás corre encima como VMs o contenedores LXC.

---

## 1. Qué áreas puedo tocar

| Área | Qué aprendes | Herramientas típicas | Relación con el mundo laboral |
|---|---|---|---|
| **Virtualización** | Hipervisores, VMs vs contenedores, snapshots, plantillas, recursos | Proxmox VE, KVM, LXC | Sysadmin, cloud (EC2/VMs son lo mismo "en alquiler") |
| **Redes** | IPs y subredes, DHCP, DNS, VLANs, firewall, NAT, VPN | Router/OPNsense, Pi-hole/AdGuard, WireGuard, Tailscale | Base de todo; muy valorado en entrevistas de sistemas y ciberseguridad |
| **Linux y administración** | Usuarios, permisos, systemd, SSH, logs, paquetes, discos | Debian/Ubuntu Server | Imprescindible en cualquier rol de infraestructura o backend |
| **Contenedores** | Imágenes, volúmenes, redes de Docker, Compose | Docker, Docker Compose, Portainer | DevOps y desarrollo moderno |
| **Self-hosting** | Montar servicios útiles que sustituyen a los de la nube | Nextcloud, Jellyfin, Vaultwarden, Immich, Gitea, Home Assistant | Demuestra que puedes poner algo en marcha y mantenerlo |
| **Reverse proxy y HTTPS** | Dominios, certificados, TLS, publicar servicios con nombre | Nginx Proxy Manager, Traefik, Caddy, Let's Encrypt | Web, DevOps |
| **Monitorización y logs** | Métricas, alertas, dashboards, centralizar logs | Uptime Kuma, Prometheus + Grafana, Loki, Netdata | SRE / observabilidad |
| **Backups y recuperación** | Regla 3-2-1, restauraciones probadas, snapshots vs backups | Proxmox Backup Server, vzdump, restic, Borg | Lo que separa un lab "de juguete" de uno serio |
| **Seguridad** | Superficie de ataque, hardening, 2FA, segmentación, IDS | Fail2ban, CrowdSec, Wazuh, Authentik/Authelia, VLANs | Ciberseguridad (Blue Team) |
| **Ciberseguridad ofensiva** | Laboratorio aislado para practicar pentesting | Kali, Metasploitable, DVWA, red aislada en Proxmox | Red Team, CTFs |
| **Automatización e IaC** | Reproducir el lab entero con código | Ansible, Terraform/OpenTofu, cloud-init, Packer | DevOps / Platform engineering; **lo que más luce en un CV** |
| **CI/CD y GitOps** | Desplegar cambios desde Git automáticamente | Gitea + Actions/Woodpecker, GitHub Actions, Renovate | DevOps |
| **Kubernetes** | Orquestación de contenedores a pequeña escala | k3s, Talos, Helm, Argo CD | Muy demandado, pero mejor cuando ya dominas lo anterior |
| **Bases de datos** | Instalar, respaldar y monitorizar BBDD reales | PostgreSQL, MariaDB, Redis | Backend, DBA |

No hace falta tocarlas todas. Lo importante es que cada una que toques quede **funcionando, documentada y con lo aprendido por escrito**.

---

## 2. Hoja de ruta por fases

Cada fase tiene un entregable claro. Cuando se cierra, se escribe su `docs/NN-*.md` y se actualiza el README.

### Fase 0 · Cimientos *(✅ completada 2026-11-04)*
- Proxmox instalado, IP fija, actualizado, seguridad básica → [doc 01](01-servidor-proxmox-portatil.md).
- Repo Git del lab creado (ver sección 3).
- **Entregable:** primer LXC y primera VM funcionando + captura del dashboard.

### Fase 1 · Red y acceso (1–2 semanas)
- **DNS local + bloqueo de anuncios** con AdGuard Home o Pi-hole en un LXC. Configurar el router (o los equipos) para usarlo.
- **Nombres locales**: `pve.home.arpa`, `dns.home.arpa`… en vez de IPs.
- **Acceso remoto seguro** con Tailscale (fácil) o WireGuard (más didáctico). Nunca abrir puertos de administración a Internet.
- **Entregable:** diagrama de red v1 (draw.io/Excalidraw) + doc 02.
- *Por qué primero:* todo lo que viene después depende de que la red y el DNS estén claros.

### Fase 2 · Contenedores y primeros servicios (2–3 semanas)
- Una VM Debian/Ubuntu dedicada a **Docker + Docker Compose**.
- **Reverse proxy** (Nginx Proxy Manager para empezar, o Caddy/Traefik) con HTTPS. Con un dominio barato (~10 €/año) y el reto DNS de Let's Encrypt se consiguen certificados válidos sin exponer nada.
- 2–3 servicios útiles de verdad, por ejemplo: **Vaultwarden** (contraseñas), **Uptime Kuma** (estado de servicios), **Homepage/Homarr** (portal del lab), y uno "de ocio" (Jellyfin, Immich…).
- Todos los `docker-compose.yml` versionados en el repo (sin secretos, usando `.env` ignorado por Git).
- **Entregable:** servicios accesibles por `https://servicio.tudominio` dentro de casa/VPN + doc 03.
- **Primer servicio real:** la web del proyecto ABP (Python + BD ya dockerizada) estrenará la VM Docker → [doc 03](03-web-abp-docker.md) *(hoja de ruta provisional)*.

### Fase 3 · Backups y monitorización (1–2 semanas)
- **Backups programados** de VMs/LXC (vzdump o Proxmox Backup Server) a un disco externo, y una copia fuera de casa (nube barata o otro equipo): regla **3-2-1**.
- **Prueba de restauración** documentada: borrar un servicio y recuperarlo, cronometrado.
- **Monitorización:** Uptime Kuma para disponibilidad y alertas (Telegram/email); después Prometheus + Grafana (node_exporter, métricas de Proxmox) si quieres ir más lejos.
- **Entregable:** dashboard de Grafana + informe de "simulacro de desastre" + doc 04.

### Fase 4 · Seguridad (2–3 semanas)
- Hardening de SSH y de las VMs, actualizaciones automáticas (`unattended-upgrades`), Fail2ban o CrowdSec.
- **SSO** con Authentik o Authelia delante de los servicios (un solo login con 2FA).
- **Segmentación** con bridges/VLANs en Proxmox: red de servicios, red de gestión, red aislada de laboratorio.
- Opcional: **lab de pentesting aislado** (Kali + máquinas vulnerables) en una red sin salida a tu LAN, o un SIEM ligero con Wazuh.
- **Entregable:** diagrama de red v2 con segmentos + doc 05.

### Fase 5 · Automatización e IaC (continuo)
- **Ansible** para configurar las máquinas (usuarios, paquetes, Docker, hardening) en vez de hacerlo a mano.
- **Terraform/OpenTofu** con el provider de Proxmox para crear VMs/LXC desde código; plantillas con cloud-init.
- **CI/CD:** Gitea (o GitHub) + Actions que validen y desplieguen los cambios; Renovate para mantener imágenes actualizadas.
- **Entregable:** poder destruir y recrear un servicio con un solo comando. Es el mejor "demo" que se puede enseñar.

### Fase 6 · Nivel avanzado (cuando apetezca)
- Clúster **k3s** en 2–3 VMs, despliegues con Helm y GitOps con Argo CD/Flux.
- Desplegar **tus propios proyectos de la carrera** en el lab (una API, una web) con CI/CD: une el HomeLab con tu perfil de desarrollo.
- Más hardware (mini PC de segunda mano, Raspberry Pi) para practicar clúster de Proxmox o alta disponibilidad.

> **Ritmo realista:** compaginado con la carrera, las fases 0–3 dan para un cuatrimestre. Mejor pocas cosas bien documentadas que muchas a medias.

### Limitaciones del portátil a tener en cuenta
- **RAM** es el recurso que se acaba antes: prioriza **LXC** frente a VMs y agrupa contenedores Docker en una sola VM.
- Un solo disco = sin redundancia: por eso la Fase 3 (backups fuera del portátil) no es opcional.
- Consumo bajo (ventaja): puede estar encendido 24/7 sin disparar la factura.

---

## 3. Cómo documentarlo para el portfolio

### 3.1 Repositorio en GitHub
Esta misma carpeta `homelab/` está pensada para ser un repo público:

```
homelab/
├── README.md              ← portada: hardware, diagrama, servicios, enlaces
├── docs/
│   ├── 00-hoja-de-ruta.md
│   ├── 01-servidor-proxmox-portatil.md
│   ├── 02-red-dns-vpn.md   …
│   └── img/                ← capturas y diagramas
├── docker/                 ← un docker-compose.yml por servicio
├── ansible/                ← (fase 5)
└── terraform/              ← (fase 5)
```

- **Nunca subas secretos**: IPs públicas, contraseñas, tokens, `.env`. Usa `.gitignore` y ficheros `*.example`.
- Commits pequeños y con mensajes claros: el historial también cuenta la historia.

### 3.2 Qué incluir en cada doc
1. **Objetivo** y por qué esa herramienta (tabla de alternativas, como en el doc 01).
2. **Pasos** reproducibles con comandos.
3. **Problemas y soluciones**: la sección que más valoran quienes contratan.
4. **Qué he aprendido** en 3–5 frases.
5. **Capturas** y, si aplica, un diagrama.

### 3.3 Otros formatos que lucen
- **Diagrama de arquitectura** actualizado en el README (draw.io, Excalidraw o Mermaid dentro del propio Markdown).
- **Blog técnico**: un post por fase en tu web personal, dev.to, Hashnode o Medium. Se puede reutilizar el contenido de `docs/`.
- **Web del portfolio**: una tarjeta "HomeLab" con el diagrama, la lista de tecnologías y enlace al repo. Si la web está alojada en el propio lab (vía Cloudflare Tunnel, sin abrir puertos), es un detalle que llama la atención.
- **LinkedIn**: un post corto al cerrar cada fase con una captura.
- **CV**: una línea en proyectos, por ejemplo: *"HomeLab sobre Proxmox VE: 10+ servicios en Docker/LXC tras reverse proxy con TLS, VPN WireGuard, backups 3-2-1 probados, monitorización con Prometheus/Grafana y aprovisionamiento con Ansible y Terraform."*
- **Certificaciones** que encajan con lo aprendido (opcional): CompTIA Linux+/Network+, LFCS, CCNA, Terraform Associate, CKA.

---

## 4. Checklist general

- [ ] Fase 0 · Proxmox listo + repo creado
- [ ] Fase 1 · DNS local + VPN + diagrama v1
- [ ] Fase 2 · Docker + reverse proxy HTTPS + 3 servicios
- [ ] Fase 3 · Backups 3-2-1 + restauración probada + monitorización
- [ ] Fase 4 · Hardening + SSO + segmentación
- [ ] Fase 5 · Ansible + Terraform + CI/CD
- [ ] Fase 6 · k3s / proyectos propios desplegados
