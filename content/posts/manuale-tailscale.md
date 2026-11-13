---
title: Manuale tailScale
date: 2026-11-13T07:18:00.000+01:00
cover:
  hiddenInList: false
draft: false
categories:
  - manuali
tags:
  - tailscale
---
# Manuale Completo: Tailscale, Nginx Proxy Manager e DuckDNS su LXC (Proxmox)

Questa guida unifica tutte le procedure per configurare un container LXC Debian su Proxmox, integrarlo nella rete VPN **Tailscale** (come Subnet Router e con Funnel), installare **Docker e Nginx Proxy Manager (NPM)** per l'esposizione di servizi multipli su IP pubblico e gestire l'aggiornamento automatico dei domini tramite **DuckDNS**.

---

## Parte 1: Prerequisiti del Container LXC (Host Proxmox)

Per consentire a Tailscale di creare l'interfaccia di rete virtuale (`tun`) all'interno di un container LXC *unprivileged*, è necessario abilitare il device `/dev/net/tun` dall'host Proxmox. *(Nota: se intendi installare anche Docker, abilita l'opzione **Nesting** nelle opzioni del container su Proxmox).*

1. Accedi via SSH o shell al nodo **Proxmox Host**.
2. Apri il file di configurazione del container (sostituisci `<ID_LXC>` con l'ID numerico del tuo container):
   ```bash
   nano /etc/pve/lxc/<ID_LXC>.conf
   ```
3. Aggiungi queste due righe in fondo al file:
   ```text
   lxc.cgroup2.devices.allow: c 10:200 rwm
   lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
   ```
4. Salva ed esci (`Ctrl+O`, `Invio`, `Ctrl+X`), quindi riavvia il container:
   ```bash
   pct reboot <ID_LXC>
   ```
5. **Verifica:** Entra nel container (`pct enter <ID_LXC>`) e controlla l'esistenza del dispositivo con `ls -l /dev/net/tun` (deve restituire `crw-rw-rw-`).

---

## Parte 2: Installazione e Configurazione di Tailscale

### 1. Installazione del client
Accedi come `root` al terminale del container LXC Debian ed esegui:

```bash
apt update && apt install -y curl
curl -fsSL https://tailscale.com/install.sh | sh
systemctl enable --now tailscaled
```

### 2. Configurazione come Subnet Router (Accesso alla LAN)
Per permettere a questo container di fare da ponte verso i dispositivi della sua rete locale (es. `192.168.68.0/24` o `192.168.1.0/24`):

1. **Abilita l'IP Forwarding nel kernel:**
   ```bash
   echo 'net.ipv4.ip_forward = 1' | tee -a /etc/sysctl.d/99-tailscale.conf
   echo 'net.ipv6.conf.all.forwarding = 1' | tee -a /etc/sysctl.d/99-tailscale.conf
   sysctl -p /etc/sysctl.d/99-tailscale.conf
   ```
2. **Avvia Tailscale annunciando la subnet** (sostituisci `192.168.X.0/24` con la tua classe IP):
   ```bash
   tailscale up --advertise-routes=192.168.X.0/24
   ```
   *Apri il link di autenticazione mostrato a terminale nel browser e autorizza il nodo.*
3. **Approva la rotta nella console Web:**
   * Vai su [login.tailscale.com/admin/machines](https://login.tailscale.com/admin/machines).
   * Clicca sui tre puntini (`...`) accanto al nuovo nodo -> **Edit route settings**, spunta la subnet e salva.
   * Clicca su **Disable key expiry** per evitare la scadenza della chiave dopo 180 giorni.

### 3. Tailscale Funnel (Esposizione rapida su Internet)
Tailscale Funnel pubblica un singolo servizio interno su un dominio HTTPS pubblico (`https://<nome-nodo>.<tailnet>.ts.net`) senza aprire porte sul router.

* **Per servizi con certificato autofirmato (es. Proxmox):**
  ```bash
  tailscale funnel --bg --https=443 https+insecure://192.168.X.150:8006
  ```
* **Per servizi HTTP standard (es. Home Assistant):**
  ```bash
  tailscale funnel --bg --https=443 http://192.168.X.53:8123
  ```
  *(Nota: su Home Assistant è necessario aggiungere la subnet `100.64.0.0/10` nei `trusted_proxies` del file `configuration.yaml`).*

* **Per disattivare e ripulire il Funnel:**
  ```bash
  tailscale funnel --https=443 off
  tailscale serve reset
  ```

---

## Parte 3: Installazione Docker e Nginx Proxy Manager (NPM)

Quando si dispone di un IP pubblico e si desidera esporre più servizi contemporaneamente su sottodomini diversi (es. Proxmox, Home Assistant, ecc.), la soluzione ideale è installare **Nginx Proxy Manager** tramite Docker su un container Debian 13 dedicato.

### 1. Installazione di Docker Engine e Docker Compose
Accedi come `root` al container LXC Debian 13 ed esegui:

```bash
# Aggiorna il sistema e installa i prerequisiti
apt update && apt upgrade -y
apt install -y curl apt-transport-https ca-certificates gnupg lsb-release

# Aggiungi la chiave GPG ufficiale di Docker
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg

# Configura il repository stabile
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null

# Installa Docker e il plugin Compose
apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 2. Deploy di Nginx Proxy Manager
Crea la directory di lavoro e il file `docker-compose.yml`:

```bash
mkdir -p /opt/npm && cd /opt/npm

cat << 'EOF' > docker-compose.yml
version: '3'
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80'
      - '443:443'
      - '81:81'
    environment:
      DB_SQLITE_FILE: "/data/database.sqlite"
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
EOF

docker compose up -d
```

### 3. Configurazione Rete e Primo Accesso
1. **Port Forwarding sul Router:** Apri le porte **80 (HTTP)** e **443 (HTTPS)** sul router della sede e inoltrale verso l'IP locale del container NPM.
2. **Accesso Web:** Collegati a `http://<IP_CONTAINER_NPM>:81`.
   * **Email default:** `admin@example.com`
   * **Password default:** `changeme`

### 4. Configurazione Home Assistant dietro NPM
Per evitare errori `400 Bad Request` quando accedi a Home Assistant tramite NPM, aggiungi l'IP del container NPM (o l'intera subnet locale) nel file `configuration.yaml` di Home Assistant e riavvialo:

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 192.168.X.0/24  # Sostituisci con l'IP specifico di NPM o la subnet della sede
```

---

## Parte 4: Aggiornamento Automatico DDNS (DuckDNS)

Per mantenere aggiornato l'IP pubblico associato ai tuoi domini DuckDNS (anche in presenza di più token o sedi diverse), configura uno script bash eseguito periodicamente tramite `cron`.

### 1. Creazione dello script
```bash
mkdir -p ~/duckdns
nano ~/duckdns/duck.sh
```

Incolla il seguente contenuto (personalizzando i domini e i rispettivi token):

```bash
#!/bin/bash

# Aggiornamento primo gruppo di domini (Token 1)
echo url="https://www.duckdns.org/update?domains=tuodominio1,tuodominio2&token=INSERISCI_TOKEN_1&ip=" | curl -k -s -o ~/duckdns/duck1.log -K -

# Aggiornamento secondo gruppo di domini (Token 2 - opzionale)
echo url="https://www.duckdns.org/update?domains=tuodominio3,tuodominio4&token=INSERISCI_TOKEN_2&ip=" | curl -k -s -o ~/duckdns/duck2.log -K -
```

Salva ed esci (`Ctrl+O`, `Invio`, `Ctrl+X`).

### 2. Permessi, Test e Pianificazione (Cronjob)
1. Rendi eseguibile lo script e lancialo manualmente per testarlo:
   ```bash
   chmod +x ~/duckdns/duck.sh
   ~/duckdns/duck.sh
   ```
2. Verifica che i file di log contengano la risposta `OK`:
   ```bash
   cat ~/duckdns/duck1.log && echo ""
   cat ~/duckdns/duck2.log && echo ""
   ```
3. Pianifica l'esecuzione automatica ogni 5 minuti tramite `crontab -e`:
   ```bash
   */5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1
   ```
