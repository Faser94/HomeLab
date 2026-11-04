# 01b · Instalar Proxmox VE sobre Debian 13

> **Por qué este método:** el instalador oficial de Proxmox no arrancaba en el HP Pavilion (ver la tabla de problemas en [01-servidor-proxmox-portatil.md](01-servidor-proxmox-portatil.md#9-problemas-encontrados-y-soluciones)). Instalar Debian y añadir Proxmox encima es un [método oficial](https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie) y el resultado es el mismo: **Proxmox VE es Debian con paquetes extra**, así que no hay que borrar Debian después.
>
> Al acabar, se continúa con la sección **5. Post-instalación** de la guía principal.

---

## 1. USB de Debian

1. Descarga **`debian-13.x.x-amd64-netinst.iso`** de <https://www.debian.org/download> (~800 MB).
2. Grábala con **Rufus**. Cuando pregunte, elige **modo ISO** (no DD): el pendrive queda como uno de Windows, que es el formato que sí arranca en este portátil.
   - Alternativa: copiarla al pendrive de Ventoy y arrancarla en *normal mode*.
3. En la BIOS deja **Legacy Support desactivado** (instalación en UEFI) y arranca con **F9**.

## 2. Instalación de Debian

Elige **Install** (o *Graphical install*) y responde:

| Pantalla | Qué poner |
|---|---|
| Idioma / país / teclado | Español / España / Español |
| Red | Interfaz **de cable** (`enp…`/`eno…`). Si hace DHCP automático, no pasa nada: la IP fija se pone después |
| Hostname | `pve` |
| Dominio | `home.arpa` |
| Contraseña de root | Una robusta (será la de Proxmox) |
| Usuario normal | Tu usuario (p. ej. `martin`) |
| Particionado | **Guiado - utilizar todo el disco** → elige el **SSD de ~119 GB** (¡no el HDD!) → *Todos los ficheros en una partición* |
| Réplica de red | España → deb.debian.org |
| Selección de programas | **Desmarca** "Entorno de escritorio" y "GNOME". Marca solo **SSH server** y **utilidades estándar del sistema** |
| GRUB | Instalar en el disco principal (el SSD) |

Así se veían los discos en el particionado: `sda` = SSD Samsung 128 GB (destino), `sdb` = HDD WD 1 TB (con el antiguo Linux Mint, no tocar), `sdd` = el pendrive con Ventoy.

![Particionado de discos en el instalador de Debian](img/01b-particionado-discos.jpg)

Reinicia, retira el USB e inicia sesión como `root`.

## 3. IP fija y hostname

![Interfaces de red: eno1 (cable) UP y wlo1 (Wi-Fi) DOWN](img/01b-interfaces-red.jpg)

Mira el nombre de la interfaz de cable:
```bash
ip -br link
```

Edita `/etc/network/interfaces` (cambia `enp2s0` por el nombre real):
```
auto lo
iface lo inet loopback

auto enp2s0
iface enp2s0 inet static
    address 192.168.1.10/24
    gateway 192.168.1.1
```

DNS en `/etc/resolv.conf`:
```
nameserver 192.168.1.1
```

`/etc/hosts` debe resolver el hostname a la **IP real** (borra o cambia la línea `127.0.1.1`):
```
127.0.0.1       localhost
192.168.1.10    pve.home.arpa pve
```

Aplica y comprueba:
```bash
systemctl restart networking
hostname --ip-address   # debe devolver 192.168.1.10
ping -c 3 deb.debian.org
```

> **Problema real:** tras poner la IP fija, el `ping` a `deb.debian.org` daba *Fallo temporal en la resolución del nombre*. La IP funcionaba (`ping 1.1.1.1` respondía), pero el DNS lo daba antes el DHCP. Solución: `echo "nameserver 192.168.1.1" > /etc/resolv.conf`.
>
> ![IP fija correcta pero sin DNS](img/01b-ip-fija-sin-dns.jpg)

A partir de aquí ya puedes seguir **por SSH desde el portátil nuevo** (`ssh root@192.168.1.10`, si tienes `PermitRootLogin` activo; si no, entra con tu usuario y haz `su -`). Así puedes copiar y pegar los comandos.

## 4. Añadir el repositorio de Proxmox

```bash
apt install -y wget
wget https://enterprise.proxmox.com/debian/proxmox-archive-keyring-trixie.gpg \
  -O /usr/share/keyrings/proxmox-archive-keyring.gpg
sha256sum /usr/share/keyrings/proxmox-archive-keyring.gpg
```
Compara el hash con el que aparece en la [wiki oficial](https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie).

```bash
cat > /etc/apt/sources.list.d/pve-install-repo.sources << 'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF

apt update && apt full-upgrade -y
```

## 5. Kernel de Proxmox y paquetes

```bash
apt install -y proxmox-default-kernel
reboot
```

![Instalación del kernel de Proxmox 7.0.14-26-pve](img/01b-kernel-proxmox.jpg)

Tras reiniciar:
```bash
apt install -y proxmox-ve postfix open-iscsi chrony
```
- Postfix pregunta la configuración: elige **Local only** (o *No configuration*) y deja el nombre por defecto.

Quita el kernel de Debian y os-prober (ya no hacen falta):
```bash
apt remove -y linux-image-amd64 'linux-image-6.12*'
update-grub
apt remove -y os-prober
reboot
```

## 6. Bridge de red para las VMs (`vmbr0`)

El instalador oficial lo crea solo; aquí hay que hacerlo a mano. Entra en `https://192.168.1.10:8006` (usuario `root`, realm *Linux PAM*):

1. Nodo `pve` → **System → Network**.
2. Edita la interfaz de cable y **borra su IP y gateway** (déjala vacía).
3. **Create → Linux Bridge**: nombre `vmbr0`, IPv4/CIDR `192.168.1.10/24`, gateway `192.168.1.1`, *Bridge ports* = la interfaz de cable (`enp2s0`).
4. **Apply Configuration**.

Si pierdes la conexión, revisa `/etc/network/interfaces` desde el teclado del portátil; debe quedar así:
```
auto lo
iface lo inet loopback

iface enp2s0 inet manual

auto vmbr0
iface vmbr0 inet static
    address 192.168.1.10/24
    gateway 192.168.1.1
    bridge-ports enp2s0
    bridge-stp off
    bridge-fd 0
```

## 7. Almacenamiento

Con el particionado de Debian "todo en una partición", el almacenamiento `local` (en `/var/lib/vz`) sirve para ISOs, plantillas **y discos de VMs** (en formato qcow2, que también admite snapshots). Actívalo:

Datacenter → **Storage** → `local` → Edit → *Content*: marca también **Disk image** y **Container**.

El HDD se añade igual que en la sección 5.3 de la guía principal.

---

✅ **Listo:** continúa con la sección **5. Post-instalación** de [01-servidor-proxmox-portatil.md](01-servidor-proxmox-portatil.md). Los repositorios ya están en No-Subscription, así que el paso 5.1 se reduce a deshabilitar el repo `enterprise` si aparece.
