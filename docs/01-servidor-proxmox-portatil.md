# 01 · Portátil como servidor de virtualización (Proxmox VE)

> **Objetivo:** convertir un portátil viejo (1 TB) en el host de virtualización y "cerebro" del HomeLab, con VMs y contenedores gestionados desde el navegador.
>
> **Estado:** ✅ completado (2026-11-04) · **Fecha de inicio:** 2026-10-30

---

## 1. Por qué Proxmox VE

| Opción | A favor | En contra | Veredicto |
|---|---|---|---|
| **Proxmox VE** | Gratis y open source, VMs (KVM) + contenedores (LXC), interfaz web, snapshots, backups, muy usado en HomeLabs y en empresas pequeñas | Pensado para servidores: en portátil hay que ajustar tapa, batería y red | ✅ **Elegido** |
| Ubuntu/Debian + KVM/libvirt | Máxima flexibilidad, aprendes la capa baja | Sin interfaz web completa, más trabajo manual | Buena alternativa didáctica |
| XCP-ng | Hipervisor tipo 1 sólido | Comunidad menor en HomeLab, gestión más pesada (Xen Orchestra) | Descartado |
| VMware ESXi | Estándar en empresas | Versión gratuita muy limitada y drivers exigentes en portátiles | Descartado |

Proxmox es un **hipervisor tipo 1** basado en Debian: se instala sobre el disco entero y sustituye al sistema operativo actual.

---

## 2. Comprobaciones previas (hardware)

Ficha del servidor (sirve también para el portfolio):

| Componente | Valor | Valoración |
|---|---|---|
| Modelo | HP Pavilion (2 ranuras SO-DIMM, 1 libre) | Ampliable a 16 GB con un módulo de 8 GB |
| CPU | Intel Core i5-8300H · 4 núcleos / 8 hilos · 2,3–4,0 GHz | ✅ Soporta VT-x y VT-d. De sobra para un HomeLab |
| RAM | 8 GB DDR4 | ⚠️ **El cuello de botella.** Justo para Proxmox + 1 VM + varios contenedores |
| Disco 1 | SSD 119 GB | ✅ Para Proxmox y los discos de las VMs/contenedores |
| Disco 2 | HDD 932 GB | ✅ Para backups, ISOs, plantillas y datos (lento para sistemas) |
| GPU | Intel UHD 630 + NVIDIA GTX 1050 4 GB | La Intel puede servir más adelante para transcodificar vídeo (Quick Sync). La NVIDIA no se usará |
| Red cableada | Sí, puerto Ethernet | ✅ |
| Batería | Funciona, poca autonomía | ⚠️ Solo cubre microcortes, no es un SAI |

### Cómo sacar los datos rápido
Desde un Linux live (o el que tengas instalado):

```bash
lscpu | grep -E "Model name|^CPU\(s\)|Virtualization"
free -h
lsblk -d -o NAME,SIZE,ROTA,MODEL   # ROTA=0 → SSD, ROTA=1 → HDD
ip link                             # busca una interfaz tipo enp*/eth*
```

Desde Windows: Administrador de tareas → Rendimiento (CPU muestra "Virtualización: Habilitado/Deshabilitado").

### 2.1 Plan según este hardware

**Ampliar la RAM a 16 GB es la mejora con más impacto.** La mayoría de portátiles con i5-8300H + GTX 1050 tienen 2 ranuras SO-DIMM DDR4 y admiten hasta 32 GB. Comprueba cuántas ranuras libres hay (con [CPU-Z](https://www.cpuid.com/softwares/cpu-z.html) → pestaña SPD, o buscando el modelo) y compra un módulo **DDR4 SO-DIMM 2666 MHz** del mismo tamaño que el que tienes. Se puede empezar ya con 8 GB y ampliar después sin reinstalar nada.

**Reparto de discos:**

| Disco | Uso en Proxmox | Por qué |
|---|---|---|
| SSD 119 GB | Sistema Proxmox + almacenamiento `local-lvm` para los discos de VMs y contenedores | Los sistemas operativos necesitan velocidad |
| HDD 932 GB | Almacenamiento `hdd`: backups, ISOs, plantillas, datos grandes | Mucho espacio, pero lento |

**Presupuesto de RAM con 8 GB:**

| Qué | RAM | Notas |
|---|---|---|
| Proxmox (host) | ~1,5 GB | |
| VM `clase` | 3 GB | Escritorio ligero (XFCE). Úsala sobre todo por SSH |
| Contenedores LXC de servicios | ~2–3 GB entre todos | Los LXC gastan muchísimo menos que una VM |
| Margen | ~1 GB | |

Regla para esta fase: **servicios en contenedores LXC, VMs solo cuando haga falta** (la de clase y pruebas puntuales). Con 16 GB ya se puede tener la VM de clase con escritorio completo y alguna VM extra para experimentar.

**GPU NVIDIA:** en portátiles (Optimus) pasar la GTX 1050 a una VM es muy complicado y no compensa. Se queda sin uso; en la BIOS, si hay opción, déjala en modo híbrido.

---

## 3. Preparación

1. **Copia de seguridad.** La instalación borra el disco entero.
2. **BIOS/UEFI:**
   - Activar **Intel VT-x / AMD-V (SVM)** y, si existe, **VT-d / IOMMU**.
   - Si existe, activar **encender al conectar corriente** ("Power on AC") para que arranque solo tras un corte.
   - Si existe, **limitar la carga de la batería** (60–80 %) para no degradarla al estar siempre enchufada.
   - Secure Boot puede quedarse activado (Proxmox lo soporta); si da problemas, desactívalo.
3. **USB de instalación:** descarga la ISO de la última versión en <https://www.proxmox.com/en/downloads> y grábala con **balenaEtcher**, **Rufus (modo DD)** o `dd`:
   ```bash
   sudo dd if=proxmox-ve_*.iso of=/dev/sdX bs=4M status=progress conv=fsync
   ```
4. **Planifica la red** (anótalo antes de instalar):

   | Dato | Ejemplo | Mi valor |
   |---|---|---|
   | Red de casa | 192.168.1.0/24 | 192.168.1.0/24 |
   | Router / gateway | 192.168.1.1 | 192.168.1.1 |
   | IP fija del servidor | 192.168.1.10 (fuera del rango DHCP) | 192.168.1.10 |
   | DNS | 192.168.1.1 o 1.1.1.1 | 192.168.1.1 |
   | Hostname (FQDN) | `pve.home.arpa` | `pve.home.arpa` |

   Consejo: en el router, reduce el rango DHCP (p. ej. .100–.200) o crea una **reserva DHCP** para la MAC del portátil, así la IP fija no choca con otros dispositivos.

---

## 4. Instalación paso a paso

1. Conecta el portátil **por cable Ethernet** al router y al cargador.
2. Arranca desde el USB (tecla F12/F10/Esc según marca) → **Install Proxmox VE (Graphical)**.
3. Acepta la licencia y elige como disco de destino **el SSD de 119 GB** (fíjate en el tamaño, ¡no el HDD!).
   - **Sistema de ficheros:** **ext4 (LVM-thin)**. ZFS consume bastante RAM (y aquí sobra poca) y no aporta redundancia con un único disco.
   - Si la pantalla se queda en negro al arrancar el instalador (pasa con algunas NVIDIA), usa la opción **Terminal UI** del menú o añade `nomodeset` a la línea de arranque (tecla `e`).
4. País, zona horaria (Europe/Madrid) y distribución de teclado (es).
5. Contraseña de `root` robusta y un email (para alertas).
6. Red: elige la interfaz **cableada**, pon el FQDN, la IP fija en formato CIDR (`192.168.1.10/24`), gateway y DNS.
7. Instala, retira el USB y reinicia.
8. Desde otro ordenador abre `https://192.168.1.10:8006` (acepta el aviso del certificado) e inicia sesión con `root`, realm **Linux PAM**.

📸 *Para el portfolio: captura del instalador y del primer dashboard.*

---

## 5. Post-instalación

### 5.1 Repositorios y actualizaciones
Sin suscripción, el repositorio "enterprise" da error al actualizar. En la web:
**Datacenter → nodo → Updates → Repositories**
- Deshabilita los repos `enterprise` (pve y ceph).
- **Add → No-Subscription**.

(Instalando sobre Debian, el paquete `proxmox-ve` añade `pve-enterprise.sources`: hay que deshabilitarlo igual.)

![Repositorios APT con el aviso del repo enterprise](img/01-repositorios-apt.jpg)

Después, por la shell del nodo:
```bash
apt update && apt full-upgrade -y
reboot
```

### 5.2 Ajustes de portátil

**Que no se suspenda al cerrar la tapa** — edita `/etc/systemd/logind.conf`:
```ini
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```
```bash
systemctl restart systemd-logind
```

**Apagar la pantalla tras 1 minuto** (ahorra energía y la retroiluminación) — en `/etc/default/grub` añade `consoleblank=60` a `GRUB_CMDLINE_LINUX_DEFAULT`:
```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet consoleblank=60"
```
```bash
update-grub && reboot
```
(Si el sistema arranca con systemd-boot en vez de GRUB, el parámetro va en `/etc/kernel/cmdline` y se aplica con `proxmox-boot-tool refresh`.)

**Consumo y temperatura:**
```bash
apt install -y powertop lm-sensors
powertop --auto-tune     # ahorro de energía (probar que la red no se corta)
sensors                  # temperaturas
```
Coloca el portátil con buena ventilación (no sobre tela) y, mejor, con la tapa abierta o elevado.

**Batería como mini‑SAI:** el portátil aguanta cortes cortos solo. Más adelante se puede usar `upower`/un script para apagar ordenadamente cuando la batería baje de un umbral.

**Wi‑Fi:** Proxmox no admite bien usar el Wi‑Fi como bridge para las VMs. Usa siempre Ethernet (o un adaptador USB‑Ethernet con chip Realtek/ASIX).

### 5.3 Añadir el HDD como almacenamiento
⚠️ Esto **borra el HDD**: copia antes lo que quieras conservar.

1. Nodo → **Disks** → selecciona el HDD de 932 GB → **Wipe Disk**.
2. Nodo → Disks → **Directory** → Create: disco = el HDD, sistema de ficheros `ext4`, nombre `hdd`.
3. Datacenter → **Storage** → `hdd` → Edit → en *Content* marca: *ISO image, Container template, VZDump backup file, Disk image*.

Resultado: las ISOs y los backups van al HDD y el SSD queda libre para los sistemas.

### 5.4 Seguridad básica
- No abras el puerto **8006** ni el **22** a Internet. Para acceso remoto, más adelante: **Tailscale/WireGuard**.
- Crea un usuario propio con permisos de administrador y activa **2FA (TOTP)**: Datacenter → Permissions.
- SSH con clave pública:
  ```bash
  # desde tu PC
  ssh-copy-id root@192.168.1.10
  ```
  y luego `PasswordAuthentication no` en `/etc/ssh/sshd_config`.
- Activa el firewall de Proxmox con cuidado (primero permite 8006 y 22 desde tu red local, si no te quedas fuera).

---

## 6. Primera prueba: un contenedor y una VM

**Estado inicial del Datacenter** (nodo `pve`, almacenamientos `local` en SSD y `hdd` en HDD, sin VMs ni contenedores):

![Datacenter de Proxmox recién instalado](img/01-proxmox-datacenter-inicial.png)

1. **Plantilla LXC:** nodo → `local` → CT Templates → Templates → `debian-13-standard`.
2. **Create CT:** 1 vCPU, 512 MB RAM, 8 GB disco, red `vmbr0` con DHCP. Arranca y haz `ping 1.1.1.1`.
3. **ISO para VM:** `local` → ISO Images → Download from URL (p. ej. Ubuntu Server LTS).
4. **Create VM:** 2 vCPU, 2–4 GB RAM, 32 GB disco (VirtIO SCSI), red VirtIO en `vmbr0`.
5. Haz un **snapshot**, rompe algo a propósito y restáuralo. Es la mejor demostración de para qué sirve un hipervisor.
   - ⚠️ En almacenamiento tipo *directorio* (`local` instalando sobre Debian) **los contenedores LXC no admiten snapshots**. Para el CT se hace **Backup (a `hdd`) → romper (`rm /usr/bin/ping`) → Restore**. Las VMs en qcow2 sí admiten snapshots.
   - ✅ Hecho (2026-11-04): backup de CT 100 a `hdd` (168 MB, `tar.zst`), borrado de `ping`, restore y `ping` funcionando de nuevo.

     ![Backup del contenedor en el HDD](img/01-lxc-backup.png)

     ![Restauración del contenedor](img/01-lxc-restore.png)

📸 *Para el portfolio: captura del árbol con la primera VM y el primer CT.*

---

## 7. VM Linux para clase (usada desde el portátil Windows)

El portátil nuevo se queda "limpio" con Windows y el Linux de clase vive como VM en el servidor. Windows ya trae todo lo necesario para conectarse (SSH y Escritorio remoto), así que no hace falta instalar nada en él.

**Crear la VM:**
1. Descarga la ISO de **Xubuntu LTS** o **Debian con XFCE** (ligeras; Ubuntu con GNOME va justo con 8 GB en el host).
2. Create VM → nombre `clase` · 2–4 vCPU · **3 GB RAM** (4–6 GB si amplías a 16) · **40 GB** disco VirtIO SCSI en `local-lvm` (SSD) · red VirtIO en `vmbr0` · en *System* marca **QEMU Agent**.
   - Los ficheros grandes de clase (datasets, vídeos…) mejor en un segundo disco de la VM creado en `hdd`.
3. Instala el sistema y después:
   ```bash
   sudo apt install -y qemu-guest-agent openssh-server xrdp
   sudo systemctl enable --now qemu-guest-agent ssh xrdp
   ```
4. Dale una IP fija (o reserva DHCP), p. ej. `192.168.1.20`.

**Cómo quedó en la práctica (2026-11-04):** VM 101 `clase`, Debian 13 + Xfce + servidor SSH (misma ISO netinst, subida a `hdd`), 2 cores `host`, 3 GB RAM, disco 40 GB en `local` (SSD). La red la gestiona **NetworkManager**, así que la IP fija se puso con:
```bash
nmcli con mod "Wired connection 1" ipv4.method manual ipv4.addresses 192.168.1.20/24 ipv4.gateway 192.168.1.1 ipv4.dns 192.168.1.1
nmcli con up "Wired connection 1"   # corta el SSH: reconectar a la .20
```
Notas: si se deja vacía la contraseña de root en el instalador, el usuario recibe `sudo` (usar `sudo -i`). Para el Escritorio remoto hay que **cerrar la sesión gráfica** en la consola de Proxmox (o `sudo systemctl restart lightdm`), si no sale en negro.

**Cómo usarla desde Windows:**

| Para qué | Cómo |
|---|---|
| Terminal, compilar, prácticas | `ssh usuario@192.168.1.20` desde Windows Terminal |
| Programar con editor | VS Code + extensión **Remote - SSH** (opcional) |
| Escritorio gráfico completo | **Conexión a Escritorio remoto** (`mstsc`) → `192.168.1.20` |
| Emergencias | Consola de Proxmox en el navegador (`:8006` → VM → Console) |

![Creando el snapshot `limpia` de la VM de clase](img/01-vm-snapshot-crear.png)

**Buenas prácticas:**
- **Snapshot antes de cada práctica** o instalación rara; si algo se rompe, vuelves atrás en segundos.
- Incluye la VM en los backups programados (Datacenter → Backup).
- Fuera de casa, el acceso se resolverá con Tailscale/WireGuard (fase posterior), nunca abriendo puertos.

---

## 8. Checklist

- [x] Specs anotadas en la tabla de la sección 2
- [ ] (Opcional) RAM ampliada a 16 GB
- [x] HDD añadido como almacenamiento `hdd` (ext4, ~900 GB)
- [x] Virtualización activada en BIOS
- [x] Plan de red definido (IP fija, gateway, DNS)
- [x] Proxmox instalado y accesible en `:8006` (vía Debian 13, 2026-11-04)
- [x] Repos No-Subscription y sistema actualizado
- [x] Tapa, pantalla y energía configuradas (powertop como servicio; 35–37 °C en reposo)
- [x] Cambiar la contraseña provisional de root (y de martin)
- [x] SSH solo por clave (sin contraseña) + 2FA TOTP en la web (Aegis + recovery keys)
- [x] Primer LXC funcionando + prueba de backup/restore
- [x] Primera VM funcionando (`clase`) + snapshot `limpia`
- [x] VM `clase` (192.168.1.20) accesible por SSH y Escritorio remoto desde Windows
- [ ] Capturas guardadas en `docs/img/`

## 9. Problemas encontrados y soluciones

> Rellenar sobre la marcha. Para quien lea el portfolio, esta sección suele ser la más valiosa: demuestra cómo resuelves problemas.

Log del instalador de Debian (Ctrl+Alt+F4) donde se ve el pendrive desconectándose (`USB disconnect`, `error -71/-110`) y los componentes corruptos (`bad sha256sum`):

![Log del instalador con errores del pendrive](img/01-log-usb-defectuoso.jpg)

| Problema | Causa | Solución |
|---|---|---|
| El USB grabado con Rufus (modo DD) y con balenaEtcher no aparece en F9; con "Boot from EFI File" no hace nada; en Legacy: *Reboot and Select proper boot device* | El firmware del HP Pavilion no arranca la ISO híbrida de Proxmox grabada "en bruto" (el mismo pendrive sí arrancaba un instalador de Windows). Descartados: Secure Boot, ISO corrupta (SHA256 correcto) y USB Boot desactivado | Con **Ventoy** (modo GRUB2) sí aparece el menú de Proxmox, pero se queda en el siguiente error |
| Con Ventoy: `error: invalid magic number` / `you need to load the kernel first` (Graphical y Terminal UI) | GRUB no consigue cargar el kernel del instalador en este firmware. No se arregla con modo normal de Ventoy ni cambiando UEFI/Legacy | Instalar **Debian 13** y Proxmox encima → [01b-proxmox-sobre-debian.md](01b-proxmox-sobre-debian.md) |
| Instalando Debian: *Se produjo un error al leer datos* | El log (Ctrl+Alt+F4) muestra que el pendrive genérico "General UDisk" (ID `048d:1234`) **se desconecta y reconecta solo** (`device descriptor read/64, error -71/-110`) y los componentes leídos llegan corruptos (`bad sha256sum`). **Era la causa de todos los fallos anteriores** | Cambiar de puerto USB mejoró la lectura (el instalador de Debian avanzó), pero el de Proxmox siguió fallando: probablemente fallan **pendrive y puerto**. Solución: instalar vía Debian netinst (lee poco del USB) y comprar un pendrive de marca. Lección: leer el log del instalador antes de cambiar de método |
| Debian con IP fija: *Fallo temporal en la resolución del nombre* | El DNS lo asignaba el DHCP; al pasar a IP estática no quedó ninguno | `nameserver 192.168.1.1` en `/etc/resolv.conf` |
| Al editar `eno1` en la web se pierde la conexión | Se quitó la IP de `eno1` antes de que existiera `vmbr0` | Desde la consola local, escribir `/etc/network/interfaces` con `vmbr0` y `ifreload -a` |
| Escritorio remoto: *no se puede conectar al equipo remoto* | `xrdp` no estaba instalado (nada escuchando en el puerto 3389) | `apt install xrdp && systemctl enable --now xrdp`; comprobar con `ss -tlnp \| grep 3389` |
| VM: no recordaba la contraseña de root | Contraseña de root vacía en el instalador → el usuario tiene sudo | `sudo -i` (plan B: `init=/bin/bash` desde GRUB y `passwd`) |
