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