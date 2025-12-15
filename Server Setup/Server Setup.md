# Server Setup

Complete guide for setting up new servers in our infrastructure. This covers Ubuntu 24.04 setup, security hardening, runtime environments, and deployment configuration.

## Prerequisites

- **Platform**: Proxmox
- **OS**: Ubuntu 24.04 (preferred)
- **Network**: Servers configured with option for 172.x (home/internal) and 10.x (server) networks

## 1. New [[Server Setup]] (Ubuntu 24.04)

### Update & Basic Packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git ufw nginx unzip
```

### Create Deployment User

```bash
sudo adduser master
sudo usermod -aG sudo master
```

### Disable Sudo Password for Master

```bash
echo "master ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/master
```

## 2. [[Security Hardening]]

### UFW Firewall

UFW firewall configuration (optional if fully behind Cloudflare Tunnel):

**Policy**: Deny-by-default policy with specific allow rules.

**Rules**:
- Allow inbound SSH only from trusted networks (internal/172.x network)
- Allow web ports: 80/443 for NGINX (internal traffic only via tunnel)

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

**Note**: Since all traffic flows through Cloudflare Tunnel, these ports are primarily for internal tunnel traffic. No raw external exposure.

### Fail2ban

Install and enable fail2ban for additional security:

```bash
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
```

**Current Configuration**:
- Default SSH jail enabled (protects against brute-force attacks)
- Future plans for custom NGINX jails

### SSH Hardening

SSH access is hardened and secured:

**Authentication**:
- Public-key authentication required
- SSH tunneled via Cloudflare Access
- No raw external SSH exposure (no port forwarding needed)

**Configuration**: SSH config on clients includes Cloudflare tunnel:

```
Host pyhost
    HostName pyhost.joncagle.com
    User master
    ProxyCommand cloudflared access ssh --hostname %h
```

**Benefits**:
- No port forwarding required
- No external exposure
- Uses Cloudflare Access as transport layer
- Supports SCP/rsync/WinSCP via ProxyCommand method

### Backlog Items

- [ ] Proxmox-specific security hardening procedures
- [ ] Network-level firewall rules via OPNsense integration
- [ ] Custom NGINX fail2ban jails
- [ ] Advanced auditing & monitoring (Netdata, Prometheus, etc.)
- [ ] Centralized logging stack

## 3. Install Runtime Environments

### Python

Install Python with virtual environment support:

```bash
sudo apt install -y python3 python3-venv python3-pip
```

**Supported Versions**: Python 3.10+

**Features**:
- `venv` for per-project isolation
- Support for FastAPI applications
- Support for Streamlit applications
- General Python web app support

**Usage**: Create virtual environments per project for dependency isolation.

### Node.js + pnpm (Latest LTS)

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
sudo corepack enable
corepack prepare pnpm@latest --activate
```

## 4. Configure Server for Web Hosting

### Directory Structure

Our servers use the following standardized directory structure:

```
/var/devTemps/                 → cloned repos
/var/www/static-sites/         → static build outputs for NGINX
/opt/deploy/                   → deployment engine
/opt/deploy/projects/          → project config files
```

### Create Folders

```bash
sudo mkdir -p /var/devTemps
sudo mkdir -p /var/www/static-sites
sudo mkdir -p /opt/deploy/projects
sudo chown -R master:master /var/devTemps /var/www /opt/deploy
```

## 5. Install & Configure Cloudflare Tunnel

### Install cloudflared

```bash
sudo mkdir -p /etc/cloudflared
sudo curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o /usr/local/bin/cloudflared
sudo chmod +x /usr/local/bin/cloudflared
```

### Authenticate

```bash
cloudflared tunnel login
```

### Create a Tunnel

```bash
cloudflared tunnel create <TUNNELNAME>
```

**Important**: Record the **Tunnel ID** and **CNAME target** for later use.

### Install Systemd Service

```bash
cloudflared service install
sudo systemctl enable --now cloudflared
```

**Role**: Cloudflare Tunnel is the primary access layer for all HTTP/S and SSH traffic.

## 6. Cloudflare Dashboard Setup (New UI)

### Add a Published Route

Path: **Zero Trust → Networks → Tunnels → [your tunnel] → Published Application Routes**

Add:
- **Hostname**: `yoursite.joncagle.com`
- **Service**: `http://localhost:80`
- **Tunnel**: your tunnel name

**Access Policies**: Most routes use bypass (public access) unless authentication is specifically needed. Configure access policies per route as required.

### Add DNS Record Manually (if Cloudflare doesn't auto-add)

```
Type: CNAME
Name: yoursite
Target: <tunnel-id>.cfargotunnel.com
Proxy: Enabled
```

## 7. NGINX Configuration (Per Site)

NGINX acts as the local web server for all sites.

**Standard Configuration**:
- One config file per domain
- Serves static assets from `/var/www/static-sites/<project>`
- Internal (tunnel) traffic only - no direct external access
- Fallback routing via `try_files` (important for Astro/Vite SPAs)

Create a site config:

```bash
sudo tee /etc/nginx/sites-available/yoursite.joncagle.com > /dev/null << 'EOF'
server {
    listen 80;
    server_name yoursite.joncagle.com;

    root /var/www/static-sites/yoursite;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
EOF
```

**Fallback Routing**: The `try_files $uri $uri/ /index.html;` directive is crucial for single-page applications (SPAs) built with Astro, Vite, React, etc. It ensures that client-side routing works correctly by falling back to `index.html` when a file isn't found.

Enable & reload:

```bash
sudo ln -s /etc/nginx/sites-available/yoursite.joncagle.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

## 8. SSH Access Through Cloudflare Tunnel

### On the Server (Optional)

```bash
cloudflared access ssh --hostname pyhost.joncagle.com
```

### On a Client (Windows/Linux)

Add to `~/.ssh/config`:

```
Host pyhost
    HostName pyhost.joncagle.com
    User master
    ProxyCommand cloudflared access ssh --hostname %h
```

Connect:

```bash
ssh pyhost
```

## 9. GitHub Access

### Create SSH Key on Server

```bash
ssh-keygen -t ed25519 -C "master@py-host"
cat ~/.ssh/id_ed25519.pub
```

Add it to GitHub → Settings → SSH Keys.

Test:

```bash
ssh -T git@github.com
```

## 10. Multi-Project Auto Deploy System

The deploy engine automatically manages multiple projects:

**Capabilities**:
- Loads config files from `/opt/deploy/projects/*.conf`
- Checks git branch for new commits
- Runs project-specific build commands
- Pushes built artifacts into `/var/www/static-sites/<project>`

**Supported Build Types**:
- Astro projects
- React/Vite projects
- Python static outputs (Pelican, etc.)
- Anything that produces a `dist/` or build folder

### 1. Create Config Per Site

Example: `/opt/deploy/projects/nfhs.conf`

```bash
PROJECT_NAME="nfhs"
REPO_DIR="/var/devTemps/nfhs-basketball-casebook"
BRANCH="master"
BUILD_CMD="pnpm install && pnpm build"
BUILD_DIR="$REPO_DIR/dist"
TARGET_DIR="/var/www/static-sites/nfhs"
```

### 2. Create the Deploy Engine

Create `/opt/deploy/deploy-all.sh`:

```bash
#!/usr/bin/env bash
set -e

CONFIG_DIR="/opt/deploy/projects"

for CONF in "$CONFIG_DIR"/*.conf; do
  [ -e "$CONF" ] || continue
  . "$CONF"

  echo "=== [$PROJECT_NAME] Deploy check at $(date) ==="

  if [ -z "$REPO_DIR" ] || [ -z "$BRANCH" ] || [ -z "$BUILD_CMD" ] \
     || [ -z "$BUILD_DIR" ] || [ -z "$TARGET_DIR" ]; then
    echo "[$PROJECT_NAME] Config incomplete, skipping."
    continue
  fi

  if [ ! -d "$REPO_DIR/.git" ]; then
    echo "[$PROJECT_NAME] Repo missing or not a git repo, skipping."
    continue
  fi

  cd "$REPO_DIR"
  git fetch origin "$BRANCH"

  LOCAL_COMMIT=$(git rev-parse HEAD)
  REMOTE_COMMIT=$(git rev-parse "origin/$BRANCH")

  if [ "$LOCAL_COMMIT" = "$REMOTE_COMMIT" ]; then
    echo "[$PROJECT_NAME] No changes."
    continue
  fi

  echo "[$PROJECT_NAME] Updating…"
  git pull --ff-only origin "$BRANCH"

  echo "[$PROJECT_NAME] Building..."
  eval "$BUILD_CMD"

  echo "[$PROJECT_NAME] Deploying to $TARGET_DIR"
  rm -rf "$TARGET_DIR"/*
  cp -r "$BUILD_DIR"/* "$TARGET_DIR"/

  echo "[$PROJECT_NAME] Deploy completed."
done
```

Make executable:

```bash
chmod +x /opt/deploy/deploy-all.sh
```

### 3. Cron Automation

```bash
crontab -e
```

Add:

```bash
*/5 * * * * /opt/deploy/deploy-all.sh >> /var/log/deploy-all.log 2>&1
```

This runs the deploy check every 5 minutes and logs output to `/var/log/deploy-all.log`.

**Execution**: The script processes all `.conf` files in `/opt/deploy/projects/` automatically, checking each project for changes and deploying only when updates are detected.

## Backlog Items

### Server Setup
- [ ] Proxmox VM template creation for faster server provisioning
- [ ] Automated initial server configuration script
- [ ] Proxmox-specific optimizations and configurations
- [ ] Advanced auditing & monitoring (Netdata, Prometheus, etc.)
- [ ] Centralized logging stack
- [ ] Automated SSL/TLS handling
- [ ] Multi-environment support (dev/staging/prod)
- [ ] Containerized application support
- [ ] Backup procedures and automation
- [ ] Log rotation and management
- [ ] Server maintenance schedule and procedures
