# netboot.xyz — portable deployment (reuse on another infra)

> 📖 Version française : [README.fr.md](README.fr.md)

This repository holds a **portable netboot.xyz** deployment, ready to reuse on
any homelab that **already** runs a working PXE DHCP server.

> This container does **not** manage DHCP: it only exposes TFTP (iPXE chain),
> a web UI (3000) and asset HTTP (8080). Your existing DHCP server must point
> to it via options 66/67.

---

## Architecture

```
Existing DHCP (dnsmasq/Kea/ISC)
   ├─ option 66  tftp-server  → <IP_PXE>:69/udp   (netbootxyz container)
   └─ option 67  bootfile     → netboot.xyz.kpxe        (BIOS)
                                netboot.xyz-snponly.efi  (UEFI)
                                        │
                                        ▼
                       ┌─────────────────────────────┐
                       │  netbootxyz container        │
                       │  :3000 UI · :69/udp TFTP     │
                       │  :8080 HTTP assets           │
                       │  /config menus · /assets ISO │
                       └─────────────────────────────┘
```

| Port | Purpose |
|------|---------|
| 3000/tcp | netboot.xyz web interface |
| 69/udp   | TFTP — iPXE chain (serves the bootfile) |
| 8080/tcp | HTTP — kernel/initrd/ISO (local assets) |

---

## 1. Prerequisites

- Docker + docker compose (≥ `compose` v2)
- The host holds a **static** PXE IP (no requirement on the DHCP client itself)
- **Clients: RAM ≥ 8 GB** — see §6 (root cause of the fix)

---

## 2. Files

```
.
├── docker-compose.yml
└── .env                  # fill in <IP_PXE> (NB_IP)
```

### docker-compose.yml

```yaml
services:
  netbootxyz:
    image: ghcr.io/netbootxyz/netbootxyz:latest
    container_name: netbootxyz
    restart: unless-stopped
    environment:
      - PUID=1000
      - PGID=1000
      - MENU_VERSION=3.0.3
      - NGINX_PORT=80
      - WEB_APP_PORT=3000
      # --- Optional web proxy: container OUTBOUND traffic ---
      - HTTP_PROXY=${HTTP_PROXY:-}
      - HTTPS_PROXY=${HTTPS_PROXY:-}
      - NO_PROXY=${NO_PROXY:-}
    ports:
      - "${NB_IP}:3000:3000"
      - "${NB_IP}:69:69/udp"
      - "${NB_IP}:8080:80"
    volumes:
      - /opt/netbootxyz/config:/config
      - /opt/netbootxyz/assets:/assets
```

> The volume IDs match the original infra. On the new infra, either place this
> folder on the **same path** `/opt/netbootxyz/`, or adjust the two `volumes`
> lines.

---

## 2bis. Data layout — what `/config` and `/assets` are for

netboot.xyz keeps **everything configurable on disk via the two host mounts**,
not inside the image. This is what makes the deployment portable. On the host:

```
/opt/netbootxyz/
├── assets/                  # mounted as /assets  → served over HTTP :8080
│   └── proxmox/9.3-1/       # your LOCAL Proxmox files (see §2ter)
│       ├── vmlinuz
│       ├── initrd
│       └── proxmox.iso
└── config/                  # mounted as /config  → nginx + iPXE menus
    ├── menus/               # iPXE chain scripts (local/, remote/, secureboot-*)
    ├── nginx/               # nginx runtime config
    └── log/                 # logs (nginx …)
```

**Rules to remember:**

- `/assets` is served via the nginx `root /assets;` block on port 80 (host
  **8080**). The public URL is the **path relative to `/assets`**, without a
  `/assets` prefix. So a file at `assets/proxmox/9.3-1/proxmox.iso` is fetched
  at <code>http://&lt;IP_PXE&gt;:8080/**proxmox/9.3-1/proxmox.iso**</code>
  (verify: nginx `root /assets` → `/proxmox/…` maps to host `assets/proxmox/…`).
- `/config/menus/*.ipxe` are the **iPXE scripts** that define the menu entries
  and the kernel/initrd/ISO commands. They are regenerated from the netboot.xyz
  repo on **every container start**, so **any custom edit is overwritten** —
  keep your overrides in a separate file (`/config/menus/local/`) or re-apply
  them after a `docker compose up`.
- The `nginx` block already serves `/assets` on port 80 (host 8080); no config
  change needed to host local files — only place them in the right folder.

> ⚠ Large files (e.g. Proxmox ISO ≈ 1.8 GB) go in **`/assets`**, never in the
> image. `/config` is small (menus, nginx). If the host disk is tight, `assets`
> is the mount to carry to a bigger volume.

---

## 2ter. Add a LOCAL Proxmox VE 9.3 entry to the menu

"Serving locally" means the boot files are fetched over HTTPS… sorry, over
**HTTP :8080** from your own LXC instead of the netboot.xyz asset-mirror on
GitHub. Three pieces are needed — all outside the container image.

### 1) Drop the three files in `/assets`

```bash
DIR=/opt/netbootxyz/assets/proxmox/9.3-1
mkdir -p "$DIR"
BASE=https://raw.githubusercontent.com/netbootxyz/asset-mirror/main/proxmox-ve/9.3-1
curl -L -o "$DIR/vmlinuz"      "$BASE/vmlinuz"
curl -L -o "$DIR/initrd"       "$BASE/initrd"
curl -L -o "$DIR/proxmox.iso"  "$BASE/proxmox.iso"
chmod 755 "$DIR/vmlinuz" "$DIR/initrd" && chmod 644 "$DIR/proxmox.iso"
# expected digests (release 9.3-1-4bbcc809) : see §7.2
```

Then they are reachable at
<code>http://&lt;IP_PXE&gt;:8080/**proxmox/9.3-1/…**</code> (path relative to the
`/assets` nginx root — **no** `/assets` prefix in the URL).

### 2) Add a menu entry that chains to the Proxmox script

Edit `/opt/netbootxyz/config/menus/menu.ipxe` (or your `local/` override),
adding an `item` line and a matching label:

```ipxe
item ${space} uge-proxmox ${space} UGE - Proxmox VE 9.3-1 (local)

:uge-proxmox
set menu proxmox
chain proxmox.ipxe || goto error
```

### 3) Point the Proxmox script to your local kernel_url

Edit `/opt/netbootxyz/config/menus/proxmox.ipxe` — the stock menu selects
versions that download from the remote asset-mirror. Override the boot block
so it targets your `/assets` URL:

```ipxe
::boot-pve
set kernel_url http://<IP_PXE>:8080/proxmox/9.3-1/
set proxmox_version 9.3-1
goto boot-proxmox

::boot-proxmox
kernel ${kernel_url}vmlinuz ${vga_params} ramdisk_size=16777216 rw quiet ${params} initrd=initrd.magic ${cmdline}
initrd ${kernel_url}initrd
initrd ${kernel_url}proxmox.iso /proxmox.iso
```

> Both edits live under `/config` → they persist across container restarts,
> **but** menu scripts are regenerated on each start. Prefer placing your
> modified `menu.ipxe` / `proxmox.ipxe` in `/opt/netbootxyz/config/menus/local/`
> and chain to them from a stable entry, or re-apply after `docker compose up`.

### Memory sizing — client RAM ≥ 8 GB

The Proxmox kernel pushes the ISO as a **second initrd** (1.8 GB); iPXE
concatenates initrd + ISO into a single initramfs mounted in a tmpfs capped at
**50% of RAM**. With 4 GB you get *"Initramfs unpacking failed: write error"* /
*"No space left on device"*. This is **independent of the compose file** — see
§6 for the full root-cause.

---

## 3. Configure the `.env`

Copy from `.env.example` and fill in:

```bash
# PXE bind IP of THIS infra (port binding)
NB_IP=192.168.1.10
```

> **`NB_IP`** : static IP of the machine hosting the container.
> With **host networking** or if exposing on all interfaces is fine, set
> `NB_IP=0.0.0.0`. Otherwise pin the local IP.

---

## 3bis. Web proxy (optional)

Wiring a proxy into netboot.xyz requires **2 separate settings**, because the
container has 2 kinds of outbound traffic.

### a) Docker daemon proxy (pull of the `ghcr.io` image)

`docker pull` is performed by the daemon, not the container. Without a proxy
the image never downloads. Docker daemon config (systemd drop-in) :

```ini
# /etc/systemd/system/docker.service.d/http-proxy.conf
[Service]
Environment="HTTP_PROXY=http://PROXY:PORT"
Environment="HTTPS_PROXY=http://PROXY:PORT"
Environment="NO_PROXY=127.0.0.1,localhost"
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

> ⚠ Restarts the daemon (all running containers are stopped). Do this before
> the first `docker compose up`, or during a low-traffic window.

### b) Container proxy (iPXE menus, chains, asset-mirror)

Exposed in `docker-compose.yml` via `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY`,
sourced from the `.env` :

```
HTTP_PROXY=http://PROXY:PORT
HTTPS_PROXY=http://PROXY:PORT
NO_PROXY=127.0.0.1,localhost,192.168.1.0/24,<IP_PXE>
```

**The `NO_PROXY` trap** : LAN PXE clients are served **TFTP :69** and
**HTTP :8080** from the container directly — this is not web egress. If you set
the proxy WITHOUT a `NO_PROXY` that includes the LAN, PXE clients will try to
reach the container through the proxy and **the boot will break**. So
`NO_PROXY` must contain `127.0.0.1,localhost,<LAN network>,<IP_PXE>`.

> This setting targets the container's **internet egress** (menus, mirror).
> The custom Proxmox `:boot-pve` block stays served locally: nothing to change.

### c) Verification

```bash
# container traffic via proxy (external menus)
docker exec netbootxyz curl -I -x "$HTTPS_PROXY" https://boot.netboot.xyz

# LAN PXE traffic NOT via proxy (excluded by NO_PROXY)
curl -I -x "$NO_PROXY"  http://<IP_PXE>:8080/proxmox/9.3-1/proxmox.iso
```

---

## 4. Startup

```bash
docker compose up -d
docker compose ps        # wait for container to be "healthy"
curl -I  http://<IP_PXE>:8080/   # asset HTTP check
curl -I  http://<IP_PXE>:3000/   # web UI
```

---

## 5. Point your existing PXE DHCP at it

No container modification needed — only on **your** DHCP server side.

### dnsmasq (original example)

```ini
# /etc/dnsmasq.conf — on the DHCP host
dhcp-boot=netboot.xyz.kpxe,192.168.1.10   # BIOS
# dhcp-boot=netboot.xyz-snponly.efi,192.168.1.10  # UEFI
```

### Kea DHCP (`dhcp4` mode)

```json
{
  "subnet4": [{
    "subnet": "192.168.1.0/24",
    "option-data": [
      { "name": "tftp-server-name", "data": "192.168.1.10" },
      { "name": "boot-file-name",   "data": "netboot.xyz.kpxe" }
    ]
  }]
}
```

### ISC dhcpd

```
option tftp-server-name "192.168.1.10";
filename "netboot.xyz.kpxe";
```

> BIOS → `netboot.xyz.kpxe` ; UEFI → `netboot.xyz-snponly.efi`.
> The iPXE bootfile is served by the container TFTP (69/udp).

---

## 6. ⚠ Client memory constraint (root cause of the fix)

The bundled Proxmox menu **pushes the ISO as a second initrd** via iPXE :

```
kernel <url>/vmlinuz ... ramdisk_size=16777216 rw quiet initrd=initrd.magic
initrd <url>/initrd
initrd <url>/proxmox.iso /proxmox.iso
```

iPXE concatenates initrd + ISO (1.8 GB) **into a single initramfs**, mounted
into the **rootfs tmpfs** whose max size = **50% of RAM**.

→ With 4 GB: tmpfs = 2 GB → the ISO (1.8 GB) + initrd triggers :
   `Initramfs unpacking failed: write error`,
   `dd: error writing '/etc/hostid': No space left on device`,
   `mount "/mnt/pve-base.squashfs" failed`.

**Fix: client RAM ≥ 8 GB** (tmpfs = 4 GB). Independent of the docker-compose.

---

## 7. Local Proxmox assets (custom bit)

The `:boot-pve` menu block points hardcoded to the local asset server:

```
set kernel_url http://<IP_PXE>:8080/proxmox/9.3-1/
set proxmox_version 9.3-1
```

### 7.1 Fetching the files (official netboot.xyz releases)

```bash
export DIR=/opt/netbootxyz/assets/proxmox/9.3-1
mkdir -p "$DIR" && cd "$DIR"
BASE=https://raw.githubusercontent.com/netbootxyz/asset-mirror/main/proxmox-ve/9.3-1
curl -L -o vmlinuz   "$BASE/vmlinuz"
curl -L -o initrd    "$BASE/initrd"
curl -L -o proxmox.iso "$BASE/proxmox.iso"
chmod 755 vmlinuz initrd && chmod 644 proxmox.iso
```

### 7.2 Verification (reference digests, release 9.3-1-4bbcc809)

```bash
sha256sum vmlinuz initrd proxmox.iso
# expected :
# 34fc036b8ce066b857f89f67c2c51e1beb6b39e6e668b5a1c3b2fb39123ba6fc  initrd
# 9dc3d3cac056a14818ae8f55e33f1c28caeaef24e4e2823074398a6dfcf7e5c9  vmlinuz
# cc4fc97b9ac3a5712ad5b665195753571923a18e11f5c2ebb113fdc29a50bd36  proxmox.iso
```

### 7.3 If you use the official feed instead (no local assets)

Remove the override in `proxmox.ipxe` (drop the custom `:boot-pve` block):
the kernel_url goes back to `${live_endpoint}/asset-mirror/releases/download/…`.
You no longer host the ISO, but the boot then depends on external availability.

---

## 8. Digest reminder: files identical to official

The local assets are **strictly identical** to the netboot.xyz release
`9.3-1-4bbcc809` (verified by sha256). If the boot ever regresses, check the
files were not overwritten by a raw ISO re-sync (`file` should report
`Linux kernel x86 boot bzImage`, initramfs, and ISO iso9660).

---

## Troubleshooting notes

- **No boot, blank screen after TFTP** : check docker `:69/udp` is listening
  (`docker ps` then `ss -ulpn | grep :69`), and that DHCP 66 points to the
  right IP.
- **Menu shown but no asset requested** : the boot is interactive — you must
  pick an entry in the menu (or set an autoboot). On first boot iPXE contacts
  `:8080` only after the selection.
- **Menu edits** : netboot.xyz regenerates `/config/menus/` from the repo on
  every start. Your custom override must be re-applied if a `docker compose
  up` resets the menus.
