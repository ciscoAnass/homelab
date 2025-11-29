# Homelab Docker Stack (Debian 13 + Cloudflare Tunnel)

This repository documents and reproduces a personal homelab running on an old laptop
acting as a headless Debian 13 server. The goal is to expose self‑hosted services
via **Cloudflare Tunnel** instead of opening ports on the router.

> ⚠️ **Security note**
>
> - All passwords and sensitive values in this repo are **placeholders** – replace them
>   with strong, unique secrets before using in production.
> - All hostnames use `example.com` as a **placeholder domain**. Replace it with your
>   own domain (but never commit your real secrets to a public repo).

---

## 1. Hardware & Base System

**Hardware**

- CPU: Intel i7‑1255U
- RAM: 24 GB DDR4
- Disk: 512 GB NVMe
- GPU: Integrated (iGPU)

**Operating system**

- Debian 13 (headless, no GUI)
- Access via SSH from a main workstation.

---

## 2. System Setup (Packages Installed)

The server was prepared with the following packages.

### 2.1 Base utilities

```bash
sudo apt update
sudo apt install -y \
  sudo prometheus whois net-tools curl zip gdebi tree cockpit git \
  build-essential pkg-config ssh
```

### 2.2 Docker & Docker Compose (Debian)

```bash
sudo apt install -y docker.io docker-compose
sudo systemctl enable --now docker
```

### 2.3 Tor

```bash
sudo apt install -y tor
```

### 2.4 Python

```bash
sudo apt install -y python3 python3-venv python3-pip
```

### 2.5 Go

```bash
sudo apt install -y golang-go golang-src
```

### 2.6 Node.js (NodeSource 22.x)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl ca-certificates gnupg

curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

node -v
npm -v
```

### 2.7 Ruby

```bash
sudo apt update
sudo apt install -y ruby-full build-essential

ruby -v
gem -v
```

### 2.8 Cloudflare Tunnel (`cloudflared`)

```bash
wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared-linux-amd64.deb

cloudflared -v
cloudflared tunnel login
```

---

## 3. Repository Structure

```text
homelab-docker-cloudflared/
├── README.md
├── cloudflared/
│   └── config.yml           # Cloudflare Tunnel config (example)
└── docker/
    ├── code-server/
    │   └── docker-compose.yml
    ├── filebrowser/
    │   └── docker-compose.yml
    ├── grafana/
    │   └── docker-compose.yml
    ├── n8n/
    │   └── docker-compose.yml
    ├── nextcloud/
    │   └── docker-compose.yml
    ├── nginx/
    │   └── docker-compose.yml
    └── portainer/
        └── docker-compose.yml
```

Each subdirectory under `docker/` contains a single `docker-compose.yml`
for that service. You can bring up each service independently with:

```bash
cd docker/<service-name>
docker compose up -d
```

---

## 4. Docker Services

### 4.1 code-server

VS Code in the browser, running in a container.

- **Compose file:** `docker/code-server/docker-compose.yml`
- **Port:** `8443`
- **Workspace:** `/home/anass24/code` on the host mapped inside the container.

To start:

```bash
cd docker/code-server
docker compose up -d
```

Then access it either via local network: `https://<server-ip>:8443` or through
the Cloudflare hostname configured in `cloudflared/config.yml`.

> 🔐 Replace `CHANGE_ME_CODE_SERVER_PASSWORD` with a real, strong password.

---

### 4.2 filebrowser

Web file manager for the server filesystem.

- **Compose file:** `docker/filebrowser/docker-compose.yml`
- **Port:** `8082`
- **Host data folder:** `/data` (entire data tree)
- **Filebrowser DB:** `/data/filebrowser`

```bash
cd docker/filebrowser
docker compose up -d
```

Local access: `http://<server-ip>:8082`

---

### 4.3 Grafana

Metrics dashboard system.

- **Compose file:** `docker/grafana/docker-compose.yml`
- **Port:** `3000`
- **Volume:** named volume `grafana_data` for persistence

```bash
cd docker/grafana
docker compose up -d
```

Local access: `http://<server-ip>:3000`

> ℹ️ You can mount the volume to `/var/lib/grafana` inside the container if you
> want the standard data path. The current compose uses `/data/grafana` inside
> the container to match the original setup.

---

### 4.4 n8n

Workflow automation tool (zapier-like).

- **Compose file:** `docker/n8n/docker-compose.yml`
- **Port:** `5678`
- **Timezone:** `Europe/Madrid`
- **Data directory:** `/data/n8n` on the host

```bash
cd docker/n8n
docker compose up -d
```

Local access: `http://<server-ip>:5678`

`N8N_SECURE_COOKIE` is set to `false` here to make it easier to test behind
HTTP during development. For production behind HTTPS, set it back to `true`.

---

### 4.5 Nextcloud stack (Nextcloud + MariaDB + Adminer)

- **Compose file:** `docker/nextcloud/docker-compose.yml`
- **Components:**
  - `mariadb`: database for Nextcloud
  - `nextcloud`: main application
  - `adminer`: lightweight DB management UI
- **Ports:**
  - Nextcloud: `8081`
  - Adminer: `8083`
  - MariaDB: `3306`

**Important environment variables (placeholders):**

- `MYSQL_ROOT_PASSWORD`: `CHANGE_ME_DB_ROOT_PASSWORD`
- `MYSQL_PASSWORD`: `CHANGE_ME_DB_PASSWORD`
- `NEXTCLOUD_ADMIN_PASSWORD`: `CHANGE_ME_NEXTCLOUD_ADMIN_PASSWORD`
- `NEXTCLOUD_TRUSTED_DOMAINS`: includes local IP and `cloud.example.com`

Before first start, edit `docker/nextcloud/docker-compose.yml` and set all
placeholders to strong values.

Bring the stack up with:

```bash
cd docker/nextcloud
docker compose up -d
```

Access:

- Nextcloud: `http://<server-ip>:8081`
- Adminer: `http://<server-ip>:8083` (server name: `mariadb`)

---

### 4.6 nginx (Homelab dashboard)

Simple nginx container serving an `index.html` dashboard.

- **Compose file:** `docker/nginx/docker-compose.yml`
- **Port:** `8080`
- **Mount:** `./index.html` in the `nginx/` folder is served as the site root.

```bash
cd docker/nginx
# make sure index.html exists here
docker compose up -d
```

Access locally: `http://<server-ip>:8080`

You can customize `index.html` to be a modern dashboard with links to all
services (Nextcloud, Grafana, n8n, etc.).

---

### 4.7 Portainer

Web UI to manage Docker containers, volumes, networks, etc.

- **Compose file:** `docker/portainer/docker-compose.yml`
- **Ports:**
  - `9000` (HTTP)
  - `9443` (HTTPS)
- **Volumes:**
  - Docker socket for management
  - `portainer_data` for Portainer data

```bash
cd docker/portainer
docker compose up -d
```

Local access:

- `http://<server-ip>:9000`
- or `https://<server-ip>:9443`

---

## 5. Cloudflare Tunnel Configuration

The file `cloudflared/config.yml` contains an example configuration for a single
tunnel that exposes all services using different subdomains on the same domain.

Example (simplified):

```yaml
loglevel: debug
tunnel: <YOUR_TUNNEL_ID>
credentials-file: /root/.cloudflared/<YOUR_TUNNEL_ID>.json

ingress:
  - hostname: grafana.example.com
    service: http://localhost:3000
  - hostname: n8n.example.com
    service: http://localhost:5678
  - hostname: cloud.example.com
    service: http://localhost:8081
  - hostname: files.example.com
    service: http://localhost:8082
  - hostname: sql.example.com
    service: http://localhost:8083
  - hostname: movies.example.com
    service: http://localhost:8096
  - hostname: code.example.com
    service: http://localhost:8443
  - hostname: docker.example.com
    service: http://localhost:9000
  - hostname: cockpit.example.com
    service: http://localhost:9091
  - hostname: dashboard.example.com
    service: http://localhost:8080
  - service: http_status:404
```

### 5.1 Creating the tunnel

```bash
# Login to Cloudflare (opens browser)
cloudflared tunnel login

# Create the tunnel (example name: "homelab")
cloudflared tunnel create homelab

# List tunnels
cloudflared tunnel list
```

Copy the tunnel ID from the output and place it into `config.yml`.

### 5.2 Routing DNS

You can either use the Cloudflare dashboard, or the CLI:

```bash
cloudflared tunnel route dns homelab grafana.example.com
cloudflared tunnel route dns homelab n8n.example.com
cloudflared tunnel route dns homelab cloud.example.com
cloudflared tunnel route dns homelab files.example.com
cloudflared tunnel route dns homelab sql.example.com
cloudflared tunnel route dns homelab movies.example.com
cloudflared tunnel route dns homelab code.example.com
cloudflared tunnel route dns homelab docker.example.com
cloudflared tunnel route dns homelab cockpit.example.com
cloudflared tunnel route dns homelab dashboard.example.com
```

Replace `homelab` with your tunnel name if you used a different one.

### 5.3 Running cloudflared as a service

```bash
sudo cloudflared service install
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
sudo systemctl status cloudflared
```

This will run the tunnel automatically on boot using `/etc/cloudflared/config.yml`.

---

## 6. Cockpit

Cockpit was installed from Debian repositories and is running directly on the host.

- Default port: `9090`
- In this setup, the port was changed to `9091` (see your Cockpit config).
- Cloudflare Tunnel exposes it via `cockpit.example.com`.

You can use Cockpit as a lightweight web UI for system management (services, logs,
storage, networking, etc.).

---

## 7. How to Bring Everything Up on a Fresh Host

1. Install Debian 13, enable SSH.
2. Install the base packages and Docker (see sections above).
3. Create the `/data` directory and any additional host paths used in the compose files:
   - `/data`
   - `/data/filebrowser`
   - `/data/mariadb`
   - `/data/nextcloud`
   - `/data/n8n`
   - `/home/anass24/code` (or adjust to your actual username)
4. Clone this repository onto the server.
5. Edit all `CHANGE_ME_...` placeholders and replace `example.com` with your domain.
6. Start each Docker stack:
   ```bash
   cd docker/<service>
   docker compose up -d
   ```
7. Configure Cloudflare Tunnel using `cloudflared/config.yml` and link DNS records.
8. Optionally secure services further using Cloudflare Zero Trust, IP restrictions,
   and strong authentication.

---

## 8. Security Checklist

- [ ] Replace **all** placeholder passwords with strong unique passwords.
- [ ] Change `example.com` to your real domain in `cloudflared/config.yml` and DNS.
- [ ] Limit who can access your services using Cloudflare (Access/Zero Trust).
- [ ] Keep Debian and containers updated (`apt upgrade`, rebuild images regularly).
- [ ] Backup critical data:
  - `/data` (Nextcloud data, MariaDB, filebrowser DB, n8n data, etc.)
  - Docker named volumes (e.g. `grafana_data`, `portainer_data`).

This repo is meant as a **blueprint** of the homelab: a clean, documented version
of the real configuration without leaking secrets or your real domain.
