# 03 · Desplegar la web del proyecto ABP (Python + BD en Docker)

> **Objetivo:** alojar en el HomeLab la web del proyecto ABP (otra asignatura), que hoy solo funciona en `localhost`, para que el grupo y el profesorado puedan usarla, y de paso estrenar el **host Docker** de la [Fase 2](00-hoja-de-ruta.md#fase-2--contenedores-y-primeros-servicios-23-semanas).
>
> **Estado:** 📝 hoja de ruta **provisional** (2026-12-02). Está escrita sin haber visto todavía el código: todo lo marcado con ❓ se confirma cuando lo tenga y este doc se actualiza.

---

## 1. Lo que sé y lo que estoy suponiendo

| Dato | Lo que sé | Supuesto mientras tanto | ❓ A confirmar |
|---|---|---|---|
| Lenguaje | Python | Django, Flask o FastAPI | Framework y versión de Python |
| Servidor de la app | Funciona en `localhost` | Arranca con el servidor de desarrollo (`runserver`, `flask run`, `uvicorn --reload`) | ¿Hay `gunicorn`/`uvicorn` de producción? |
| Base de datos | Tiene BD | PostgreSQL o MySQL/MariaDB en su propio contenedor | Motor, versión, si hay migraciones (Alembic, `manage.py migrate`) y datos iniciales |
| Docker | Ya está dockerizada | Hay `Dockerfile` + `docker-compose.yml` con 2 servicios (`web` y `db`) | Nombres de servicios, puertos publicados, imágenes |
| Configuración | — | Variables en un `.env` (contraseña de la BD, `SECRET_KEY`, `DEBUG`) | Lista de variables y cuáles son secretas |
| Datos | — | La BD guarda los datos en un volumen | ¿Volumen con nombre o carpeta montada? ¿Hay ficheros subidos por usuarios (`media/`)? |
| Usuarios | Grupo de ABP + profesorado | Pocos usuarios, sin carga | ¿Tiene que ser pública o basta con el grupo? ¿Hasta cuándo? |
| Código | Otro repo | Repo en GitHub del grupo | ¿Público o privado? ¿Quién puede hacer cambios? |

> **Lo que necesito para cerrar los ❓:** el `docker-compose.yml`, el `Dockerfile`, un `.env` de ejemplo **sin valores reales** y saber si la web debe verse desde Internet o solo por el grupo.

---

## 2. Dónde correr Docker: LXC o VM

| Opción | A favor | En contra | Veredicto |
|---|---|---|---|
| **VM dedicada `docker`** | Aislamiento total (kernel propio), Docker funciona sin trucos, snapshots qcow2 antes de cada cambio, es la opción que recomienda Proxmox y la que ya preveía la hoja de ruta | Gasta más RAM (~300–400 MB solo el sistema) | ✅ **Recomendada** |
| LXC con `nesting=1` (+ `keyctl=1`) | Muy ligero, arranca en segundos | Proxmox no lo recomienda para Docker; problemas con overlayfs/AppArmor tras actualizaciones; el CT 100 ya demostró que en almacenamiento tipo directorio **no hay snapshots** | Alternativa si la RAM aprieta |
| Docker en el propio host `pve` | Cero overhead | Mezcla el hipervisor con servicios y puede romper la red de Proxmox | ❌ Descartado |

**Por qué VM:** la web es "de otros" (código del grupo que no controlo del todo), así que cuanto más aislada del hipervisor, mejor. Además, en esa misma VM irán luego el reverse proxy y los servicios de la Fase 2, así que se amortiza.

### Presupuesto de RAM (8 GB)

| Máquina | RAM |
|---|---|
| Proxmox (host) | ~1,5 GB |
| VM 101 `clase` | 3 GB (se puede apagar cuando no se use) |
| **VM 102 `docker`** | **3 GB** (web + BD + proxy caben en ~1 GB; el resto es margen) |
| Libre | ~0,5 GB |

Va justo: si hace falta, bajar `clase` a 2 GB o activar *ballooning*. Es otro argumento para ampliar a 16 GB.

---

## 3. Fases del despliegue

```mermaid
flowchart LR
    A["A · VM docker"] --> B["B · compose en LAN"] --> C["C · datos y backups"] --> D["D · acceso<br/>LAN / Tailscale / Cloudflare"] --> E["E · HTTPS y dominio"] --> F["F · seguridad"] --> G["G · portfolio"]
```

### Fase A · Preparar la VM `docker`

| Parámetro | Valor |
|---|---|
| ID / nombre | 102 / `docker` |
| SO | Debian 13 **sin escritorio** (solo SSH server + utilidades estándar) |
| CPU / RAM | 2 cores / 3 GB |
| Disco | 32 GB en `local` (SSD, qcow2) |
| Red | `vmbr0`, **IP fija 192.168.1.30** |
| Opciones | *Start at boot*, QEMU Guest Agent activado |

1. Crear la VM desde la ISO de Debian netinst (igual que la VM `clase`, pero sin Xfce).
2. IP fija `192.168.1.30/24`, gateway y DNS `192.168.1.1`.
3. Usuario normal con `sudo`, SSH solo con clave (copiar la misma ed25519 del portátil Windows).
4. Instalar Docker Engine + plugin Compose desde el [repositorio oficial](https://docs.docker.com/engine/install/debian/) (no el paquete `docker.io` de Debian, que va por detrás) y añadir el usuario al grupo `docker`.
5. `sudo apt install qemu-guest-agent unattended-upgrades`.
6. Snapshot **`limpia`** antes de desplegar nada.

**Comprobación:** `docker run --rm hello-world` y `docker compose version`.

### Fase B · Desplegar con Docker Compose (solo LAN)

1. Clonar el repo del ABP en `/opt/abp` (si es privado, con una *deploy key* de solo lectura, no con mi cuenta).
2. Crear el `.env` a partir del ejemplo, con contraseñas nuevas (no las de desarrollo).
3. Revisar el compose antes de arrancar (❓ según lo que traiga):
   - La app tiene que escuchar en `0.0.0.0`, no en `127.0.0.1`, o no se verá fuera del contenedor.
   - Modo producción: `DEBUG=False`, servidor `gunicorn`/`uvicorn` en vez del de desarrollo, `ALLOWED_HOSTS`/CORS con la IP o dominio real.
   - **La BD no publica puertos** (`ports:` fuera del servicio `db`): la web llega a ella por la red interna de Compose.
   - `restart: unless-stopped` en todos los servicios y, si se puede, un `healthcheck` en `db` con `depends_on: condition: service_healthy`.
   - Los cambios para el servidor van en un **`compose.override.yml`** propio, para no tocar el compose del grupo.
4. `docker compose up -d --build`, aplicar migraciones y comprobar con `docker compose ps` y `docker compose logs -f web`.
5. Abrir `http://192.168.1.30:<puerto>` desde el portátil Windows.

**Comprobación:** reiniciar la VM y ver que todo vuelve solo.

**Actualizar la web** cuando el grupo suba cambios:
```bash
cd /opt/abp && git pull && docker compose up -d --build
```
(Más adelante, con la Fase 5, esto lo puede hacer un pipeline de CI/CD.)

### Fase C · Persistencia y backups de la base de datos

- Confirmar que los datos de la BD y los ficheros subidos (❓ `media/`) viven en **volúmenes**, no dentro del contenedor: `docker compose down && docker compose up -d` no debe perder nada.
- **Volcado diario** de la BD con un `cron`/timer de systemd, guardado en el HDD:
  - PostgreSQL: `docker compose exec -T db pg_dump -U <usuario> <bd> | gzip > abp-$(date +%F).sql.gz`
  - MySQL/MariaDB: `docker compose exec -T db mysqldump -u <usuario> -p<pass> <bd> | gzip > ...`
  - Rotación: conservar 7 diarios + 4 semanales.
- **Backup de la VM entera** con vzdump al storage `hdd` (programado en *Datacenter → Backup*), semanal.
- **Prueba de restauración** (lo importante): borrar la BD de prueba, restaurar el último volcado y comprobar que la web enseña los datos. Cronometrarlo y apuntarlo aquí.
- Recordatorio: SSD y HDD están en el mismo portátil, así que esto no es 3-2-1 todavía; la copia fuera de casa llega en la Fase 3.

### Fase D · Acceso: quién entra y por dónde

| Opción | Quién la usa | Qué hace falta | Abre puertos | Cuándo |
|---|---|---|---|---|
| **LAN** `http://192.168.1.30:<puerto>` | Yo en casa | Nada | No | Desde la Fase B |
| **Tailscale** | El grupo de ABP desde sus casas | Tailscale en la VM `docker` (o en `pve` como *subnet router*) e invitar a cada compañero a la tailnet o **compartir solo esta máquina** (*Share node*) | No | Cuando haya que trabajar con el grupo |
| **Cloudflare Tunnel** | Cualquiera con el enlace (profesorado, demo, portfolio) | Contenedor `cloudflared` en el mismo compose y un dominio gestionado en Cloudflare (o un *quick tunnel* `trycloudflare.com` temporal, sin dominio, para una demo puntual) | No (conexión saliente) | Para la entrega/presentación |

**Recomendación:** empezar por **Tailscale para el grupo** (privado, sin dominio y encaja con la Fase 1 de VPN que ya estaba planificada). Pasar a **Cloudflare Tunnel** solo cuando la web tenga que verse sin instalar nada, y si es solo para el profesorado, ponerle delante **Cloudflare Access** (código por email a una lista de correos permitidos) para que no quede abierta a todo Internet.

Ninguna de las tres opciones necesita abrir puertos en el router, y **así debe seguir**.

### Fase E · HTTPS y dominio

- **Cloudflare Tunnel:** el HTTPS lo pone Cloudflare automáticamente en `https://abp.midominio.xx`. Necesita un dominio (~10 €/año, el mismo que la Fase 2 usará para el resto de servicios).
- **Tailscale:** `tailscale serve` da HTTPS con certificado válido en `https://docker.<tailnet>.ts.net` sin dominio propio.
- **LAN:** un reverse proxy (**Caddy** o Nginx Proxy Manager) en la VM `docker` con certificado de Let's Encrypt por reto DNS, para tener `https://abp.home.arpa`/`abp.midominio.xx` también en casa. Ese proxy es el mismo que usarán los servicios de la Fase 2.
- Con HTTPS delante, revisar en la app: cookies `Secure`, `CSRF_TRUSTED_ORIGINS` (Django) o equivalente, y cabeceras `X-Forwarded-Proto`.

### Fase F · Seguridad antes de abrirla fuera de casa

Checklist **obligatoria** antes de la Fase D con Cloudflare (lo público):

- [ ] `DEBUG` desactivado y sin páginas de error con trazas.
- [ ] `SECRET_KEY` y contraseñas de BD nuevas, solo en `.env`, que **no** se sube a ningún repo.
- [ ] La BD sin puertos publicados; solo el proxy/túnel llega a la web.
- [ ] Contenedor de la app sin `root` (`USER` en el Dockerfile) si es posible.
- [ ] Usuarios de prueba y admin con contraseñas fuertes; panel de admin no expuesto o detrás de Cloudflare Access.
- [ ] `unattended-upgrades` en la VM y `docker compose pull` periódico de las imágenes base.
- [ ] Firewall de la VM (Proxmox firewall o `ufw`): solo SSH desde la LAN y el puerto de la web.
- [ ] La VM `docker` no tiene acceso a la interfaz de Proxmox ni claves de otras máquinas.
- [ ] Datos reales de personas: si la web los guarda, que sean de prueba (es un proyecto de clase).
- [ ] Plan de apagado: fecha en la que se retira el acceso público cuando acabe la asignatura.

### Fase G · Documentarlo para el portfolio

- Este doc pasa de "provisional" a guía real: pasos reales, capturas en `docs/img/03-*.png` y la tabla de problemas.
- Carpeta **`docker/abp/`** en este repo con el `compose.override.yml` del servidor y un `.env.example` **sin secretos**. El código de la web se queda en el repo del grupo (enlazado, no copiado).
- Actualizar el diagrama del README con la VM 102 y el camino del tráfico (usuario → Cloudflare/Tailscale → VM `docker` → web → BD).
- Añadir la VM a la tabla de servicios del README.
- Un párrafo de **qué he aprendido** y una línea de CV, por ejemplo: *"Desplegué la web de un proyecto de grupo (Python + PostgreSQL en Docker Compose) en mi HomeLab Proxmox, con acceso por Tailscale y Cloudflare Tunnel sin abrir puertos, HTTPS y backups diarios de la BD con restauración probada."*

---

## 4. Checklist

- [ ] Recibir el código y cerrar los ❓ de la sección 1
- [ ] Fase A · VM 102 `docker` con Docker + snapshot `limpia`
- [ ] Fase B · Web funcionando en la LAN y sobreviviendo a un reinicio
- [ ] Fase C · Volcados diarios + vzdump + restauración probada
- [ ] Fase D · Acceso del grupo por Tailscale
- [ ] Fase D · (si hace falta) Acceso público por Cloudflare Tunnel + Access
- [ ] Fase E · HTTPS en todos los accesos
- [ ] Fase F · Checklist de seguridad completa
- [ ] Fase G · Doc, capturas, diagrama y README actualizados

## 5. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| *(se irá rellenando durante el despliegue)* | | |
