# netboot.xyz — déploiement portable (réutilisation sur autre infra)

> 📖 English version: [README.md](README.md)

Dépôt du déploiement **netboot.xyz** autonome, réutilisable sur un homelab
disposant **déjà** d'un serveur DHCP PXE fonctionnel.

> Ce conteneur ne gère **pas** le DHCP : il expose uniquement TFTP (chain iPXE),
> l'UI web (3000) et le HTTP d'assets (8080). Le DHCP existant doit pointer
> dessus via les options 66/67.

---

## Architecture

```
DHCP existant (dnsmasq/Kea/ISC)
   ├─ option 66  tftp-server  → <IP_PXE>:69/udp   (conteneur netbootxyz)
   └─ option 67  bootfile     → netboot.xyz.kpxe        (BIOS)
                                netboot.xyz-snponly.efi  (UEFI)
                                        │
                                        ▼
                       ┌─────────────────────────────┐
                       │  conteneur netbootxyz        │
                       │  :3000 UI · :69/udp TFTP     │
                       │  :8080 HTTP assets           │
                       │  /config menues · /assets ISO│
                       └─────────────────────────────┘
```

| Port | Usage |
|------|-------|
| 3000/tcp | Interface web netboot.xyz |
| 69/udp   | TFTP — chain iPXE (bootfile servi) |
| 8080/tcp | HTTP — kernel/initrd/ISO (assets locaux) |

---

## 1. Prérequis

- Docker + docker compose (≥ `compose` v2)
- L'hôte porte l'IP PXE **statique** (pas d'exigence sur le client DHCP lui-même)
- **Clients : RAM ≥ 8 Go** — voir §6 (cause racine du fix)

---

## 2. Fichiers

```
.
├── docker-compose.yml
└── .env                  # remplir <IP_PXE> (NB_IP)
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
      # --- Proxy web mandataire (optionnel) : trafic SORTANT du conteneur ---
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

> L'ID des volumes correspond à l'infra d'origine. Sur la nouvelle infra, soit
> tu poses ce dossier sur **le même chemin** `/opt/netbootxyz/`, soit tu adaptes
> les deux lignes `volumes`.

---

## 3. Configurer le `.env`

Copier depuis `.env.example` puis renseigner :

```bash
# IP d'écoute PXE de CETTE infra (bind des ports)
NB_IP=192.168.1.10
```

> **`NB_IP`** : IP statique de la machine qui héberge le conteneur.
> Si Docker tourne sur **host networking** ou que tu acceptes d'exposer sur
> toutes les interfaces, mettre `NB_IP=0.0.0.0`. Sinon ficheriser l'IP locale.

---

## 3bis. Proxy web mandataire (optionnel)

Brancher un proxy sur netboot.xyz demande **2 réglages distincts**, car le
conteneur a 2 types de trafic sortant.

### a) Proxy du Docker daemon (pull de l'image `ghcr.io`)

Le `docker pull` usine le daemon, pas le conteneur. Sans proxy, l'image ne se
télécharge pas. Config Docker daemon (fichier systemd drop-in) :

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

> ⚠ Redémarre le daemon (tous les conteneurs tournants sont coupés). À faire
> avant le premier `docker compose up`, ou pendant une fenêtre sans trafic.

### b) Proxy du conteneur (menus iPXE, chaines, asset-mirror)

Protégé dans le `docker-compose.yml` via `HTTP_PROXY` / `HTTPS_PROXY` /
`NO_PROXY`, renseignés depuis le `.env` :

```
HTTP_PROXY=http://PROXY:PORT
HTTPS_PROXY=http://PROXY:PORT
NO_PROXY=127.0.0.1,localhost,192.168.1.0/24,<IP_PXE>
```

**Le piège `NO_PROXY`** : les clients PXE du LAN sont servis en **TFTP :69** et
**HTTP :8080** du conteneur directement — ce n'est pas un trafic web sortant.
Si tu poses le proxy SANS `NO_PROXY` incluant le LAN, les clients PXE
tenteront de joindre le conteneur via le proxy et **le boot cassera**. Le
`NO_PROXY` doit donc contenir `127.0.0.1,localhost,<réseau LAN>,<IP_PXE>`.

> Ce réglage vise la **sortie internet** du conteneur (menus, mirror). Le bloc
> custom Proxmox `:boot-pve` reste servi localement : rien à changer.

### c) Vérification

```bash
# trafic conteneur via proxy (menus externes)
docker exec netbootxyz curl -I -x "$HTTPS_PROXY" https://boot.netboot.xyz

# trafic LAN PXE PAS via proxy (exclu par NO_PROXY)
curl -I -x "$NO_PROXY"  http://<IP_PXE>:8080/proxmox/9.3-1/proxmox.iso
```

---

## 4. Démarrage

```bash
docker compose up -d
docker compose ps        # attente: container "healthy"
curl -I  http://<IP_PXE>:8080/   # vérif HTTP d'assets
curl -I  http://<IP_PXE>:3000/   # UI web
```

---

## 5. Pointage du DHCP PXE existant

Config sans modification du conteneur — uniquement côté **votre** serveur DHCP.

### dnsmasq (exemple d'origine)

```ini
# /etc/dnsmasq.conf — sur l'hôte DHCP
dhcp-boot=netboot.xyz.kpxe,192.168.1.10   # BIOS
# dhcp-boot=netboot.xyz-snponly.efi,192.168.1.10  # UEFI
```

### Kea DHCP (mode `dhcp4`)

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
> Le bootfile iPXE est servi par le TFTP du conteneur (69/udp).

---

## 6. ⚠ Contrainte de capacité des clients (cause racine du fix)

Le menu Proxmox fourni **pousse l'ISO en second initrd** via iPXE :

```
kernel <url>/vmlinuz ... ramdisk_size=16777216 rw quiet initrd=initrd.magic
initrd <url>/initrd
initrd <url>/proxmox.iso /proxmox.iso
```

iPXE concatène initrd + ISO (1,8 Go) **en un seul initramfs**, monté dans la
**rootfs tmpfs** dont la taille max = **50 % de la RAM**.

→ Avec 4 Go : tmpfs = 2 Go → l'ISO (1,8 Go) + initrd provoque :
   `Initramfs unpacking failed: write error`,
   `dd: error writing '/etc/hostid': No space left on device`,
   `mount "/mnt/pve-base.squashfs" failed`.

**Fix : RAM du client ≥ 8 Go** (tmpfs = 4 Go). C'est indépendant du docker-compose.

---

## 7. Assets Proxmox locaux (partie customisée)

Le bloc `:boot-pve` du menu pointe en dur vers le serveur d'assets local :

```
set kernel_url http://<IP_PXE>:8080/proxmox/9.3-1/
set proxmox_version 9.3-1
```

### 7.1 Récupération des fichiers (releases netboot.xyz officielles)

```bash
export DIR=/opt/netbootxyz/assets/proxmox/9.3-1
mkdir -p "$DIR" && cd "$DIR"
BASE=https://raw.githubusercontent.com/netbootxyz/asset-mirror/main/proxmox-ve/9.3-1
curl -L -o vmlinuz   "$BASE/vmlinuz"
curl -L -o initrd    "$BASE/initrd"
curl -L -o proxmox.iso "$BASE/proxmox.iso"
chmod 755 vmlinuz initrd && chmod 644 proxmox.iso
```

### 7.2 Vérification (digests de référence, release 9.3-1-4bbcc809)

```bash
sha256sum vmlinuz initrd proxmox.iso
# attendu :
# 34fc036b8ce066b857f89f67c2c51e1beb6b39e6e668b5a1c3b2fb39123ba6fc  initrd
# 9dc3d3cac056a14818ae8f55e33f1c28caeaef24e4e2823074398a6dfcf7e5c9  vmlinuz
# cc4fc97b9ac3a5712ad5b665195753571923a18e11f5c2ebb113fdc29a50bd36  proxmox.iso
```

### 7.3 Si tu utilises le flux officiel à la place (pas de local)

Supprimer l'override dans `proxmox.ipxe` (retirer le `:boot-pve` custom) :
le kernel_url redevient `${live_endpoint}/asset-mirror/releases/download/…`.
Tu n'héberges plus l'ISO, mais le boot dépend d'une disponibilité externe.

---

## 8. Rappel des digests : fichiers identiques à l'officiel

Les assets locaux sont **strictement identiques** à la release netboot.xyz
`9.3-1-4bbcc809` (vérifiés par sha256). Si un jour le boot régresse, vérifier
que les fichiers n'ont pas été écrasés par une re-synchronisation d'ISO brute
(`file` doit donner `Linux kernel x86 boot bzImage`, initramfs, et ISO iso9660).

---

## Notes de dépannage

- **Pas de boot, écran vide après TFTP** : vérifier docker `:69/udp` écoute
  (`docker ps` puis `ss -ulpn | grep :69`), et que le DHCP 66 pointe la bonne IP.
- **Menu affiché mais aucun asset demandé** : le boot est interactif — il faut
  choisir une entrée au menu (ou poser un autoboot). Au premier boot, iPXE ne
  contacte `:8080` qu'après la sélection.
- **Modifications menus** : netboot.xyz régénère `/config/menus/` depuis le
  dépôt à chaque start. L'override custom doit être re-déposé si un `docker
  compose up` reset les menus.
