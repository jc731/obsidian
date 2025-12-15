# Creating Websites on Servers

Complete guide for deploying new websites on our servers. This covers the entire process from initial setup through automated deployments.

## Overview

Our deployment system supports:
- **Static sites** (HTML, CSS, JS)
- **Astro sites**
- **Node.js applications**
- **Python applications**
- **Any framework that can build to static output**

All deployments use:
- **Cloudflare Tunnel** for secure external access
- **NGINX** as the web server
- **Automated deployment system** for continuous updates
- **GitHub** for version control

## Deployment Checklist

When deploying a new site, follow this checklist in order:

### 1. Clone Repository

Clone the repository to the development directory:

```bash
git clone git@github.com:<user>/<repo>.git /var/devTemps/<repo>
```

Example:
```bash
git clone git@github.com:username/my-website.git /var/devTemps/my-website
```

### 2. Add Cloudflare Route

In the Cloudflare dashboard:

1. Navigate to: **Zero Trust → Networks → Tunnels → [your tunnel] → Published Application Routes**
2. Click **Add**
3. Configure:
   - **Hostname**: `yoursite.joncagle.com`
   - **Service**: `http://localhost:80`
   - **Tunnel**: your tunnel name
   - **Access Policies**: Ensure Access policies don't block public sites (use bypass for public sites)

**After Adding Route**: Restart cloudflared to ensure fresh tunnel routing:
```bash
sudo systemctl restart cloudflared
```

### 3. Add DNS CNAME

If Cloudflare doesn't auto-add the DNS record:

1. Go to **DNS** in Cloudflare dashboard
2. Add new record:
   - **Type**: CNAME
   - **Name**: `yoursite`
   - **Target**: `<tunnel-id>.cfargotunnel.com`
   - **Proxy**: Enabled (orange cloud)

### 4. Add NGINX Site Block

Create NGINX configuration:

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

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/yoursite.joncagle.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 5. Create Deploy Config

Create configuration file for automated deployment:

```bash
sudo tee /opt/deploy/projects/yoursite.conf > /dev/null << 'EOF'
PROJECT_NAME="yoursite"
REPO_DIR="/var/devTemps/my-website"
BRANCH="master"
BUILD_CMD="pnpm install && pnpm build"
BUILD_DIR="$REPO_DIR/dist"
TARGET_DIR="/var/www/static-sites/yoursite"
EOF
```

#### Configuration Options

- **PROJECT_NAME**: Short name for the project (used in logs)
- **REPO_DIR**: Full path to the cloned repository
- **BRANCH**: Git branch to deploy from (usually `master` or `main`)
- **BUILD_CMD**: Command to build the project
- **BUILD_DIR**: Directory containing build output (relative to REPO_DIR)
- **TARGET_DIR**: Where to deploy the built files (NGINX root)

#### Common Build Commands

**Astro**:
```bash
BUILD_CMD="pnpm install && pnpm build"
BUILD_DIR="$REPO_DIR/dist"
```

**Node.js static site**:
```bash
BUILD_CMD="npm install && npm run build"
BUILD_DIR="$REPO_DIR/build"
```

**Python static generator (e.g., Pelican)**:
```bash
BUILD_CMD="source venv/bin/activate && pelican content -o output"
BUILD_DIR="$REPO_DIR/output"
```

**Python App (FastAPI via Uvicorn/Gunicorn)**:
```bash
BUILD_CMD="source venv/bin/activate && pip install -r requirements.txt"
BUILD_DIR="$REPO_DIR"
# Note: For Python apps, you'll need NGINX proxy_pass configuration
# instead of static file serving (see NGINX config examples below)
```

**Simple static site (no build)**:
```bash
BUILD_CMD="echo 'No build needed'"
BUILD_DIR="$REPO_DIR"
```

### 6. Deploy Manually Once

Run the deployment script to perform the initial deployment:

```bash
/opt/deploy/deploy-all.sh
```

Check the output to ensure the deployment was successful. Verify the site is accessible at your domain.

### 7. Verify Automated Deployment

The cron job runs every 5 minutes. After the initial deployment:

1. Make a small change to your repository
2. Push to the configured branch
3. Wait up to 5 minutes
4. Verify the change is live

Check deployment logs:

```bash
tail -f /var/log/deploy-all.log
```

## Deployment System Details

### How It Works

1. **Cron Job**: Runs `/opt/deploy/deploy-all.sh` every 5 minutes
2. **Git Check**: Script checks each configured project for changes
3. **Auto Deploy**: If changes detected, pulls, builds, and deploys automatically
4. **Zero Downtime**: New files replace old files atomically

### Project Configuration

Each project has its own `.conf` file in `/opt/deploy/projects/`. The deploy script processes all `.conf` files automatically.

### Deployment Process

For each project:
1. Verify configuration is complete
2. Check if repository exists
3. Fetch latest changes from Git
4. Compare local vs remote commits
5. If changed: pull, build, and deploy
6. If unchanged: skip

## NGINX Configuration Details

### Basic Static Site

For most static sites and SPAs:

```nginx
server {
    listen 80;
    server_name yoursite.joncagle.com;

    root /var/www/static-sites/yoursite;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### Custom Configurations

For specific needs, you may need additional NGINX configuration:

**API Proxy**:
```nginx
location /api {
    proxy_pass http://localhost:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

**Python App (FastAPI via Uvicorn/Gunicorn)**:
```nginx
server {
    listen 80;
    server_name yoursite.joncagle.com;

    location / {
        proxy_pass http://127.0.0.1:8001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Custom Error Pages**:
```nginx
error_page 404 /404.html;
error_page 500 502 503 504 /50x.html;
```

**Security Headers**:
```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
```

## Troubleshooting

### Site Not Accessible

1. **Check Cloudflare Tunnel**: 
   - Verify route is configured correctly in Cloudflare dashboard
   - Check that hostname is resolving but page not loading
   - Verify tunnel DNS was auto-created (or create manually)
   - Restart cloudflared: `sudo systemctl restart cloudflared`
2. **Check DNS**: Verify CNAME record points to correct tunnel
3. **Check NGINX**: Verify config is enabled and syntax is correct
   ```bash
   sudo nginx -t
   sudo systemctl status nginx
   ```
4. **Check Files**: Verify files exist in target directory
   ```bash
   ls -la /var/www/static-sites/yoursite
   ```
5. **Check Permissions**: Verify correct permissions on deploy directories
   ```bash
   ls -la /var/www/static-sites/
   ```

### Deployment Not Working

1. **Check Logs**: Review deployment log
   ```bash
   tail -f /var/log/deploy-all.log
   ```
2. **Verify Config**: Check project configuration file
   ```bash
   cat /opt/deploy/projects/yoursite.conf
   ```
3. **Test Manually**: Run deploy script manually to see errors
   ```bash
   /opt/deploy/deploy-all.sh
   ```
4. **Check Git Access**: Verify GitHub SSH key is working
   ```bash
   ssh -T git@github.com
   ```
5. **"No Changes to Deploy" Despite New Commits**:
   - Verify branch name in config matches remote branch
   - Check if commits are on the correct branch
   - Force fetch: `cd /var/devTemps/<project> && git fetch origin && git log origin/master`
   - Verify cron job is running: `crontab -l`

### Build Failures

1. **Check Dependencies**: 
   - Verify Node.js/Python versions match requirements
   - Node version too old for framework? Update Node.js
   - Python version mismatch? Check venv activation
2. **Check Build Command**: Test build command manually in repo directory
3. **Check Permissions**: Verify user has write access to directories
4. **Check Disk Space**: Ensure enough disk space for build
5. **Python-Specific Issues**:
   - Streamlit/uvicorn app failing to import? Check virtual environment activation
   - Missing dependencies? Verify requirements.txt and venv setup
   - Port conflicts? Check if service is already running on target port

## Best Practices

1. **Use Version Control**: Always deploy from Git repositories
2. **Test Locally**: Test builds locally before deploying
3. **Monitor Logs**: Regularly check deployment logs
4. **Backup Configs**: Keep deployment configs in version control
5. **Document Changes**: Document any custom NGINX or deployment configs

## Backlog Items

### Website Deployments
- [ ] Add automated SSL cert generation (Cloudflare API → certbot plugin)
- [ ] Add staging environment support
- [ ] Optimize NGINX for caching and compression
- [ ] Add rolling deploy support
- [ ] Add health checks for deployments
- [ ] Optional GitHub Actions integration
- [ ] Pre-deployment testing hooks
- [ ] Rollback procedures
- [ ] Multi-environment support (staging, production)
- [ ] Deployment notifications (email, Slack, etc.)
- [ ] Performance monitoring integration
- [ ] Automated backup of deployed sites
- [ ] CDN configuration guide
- [ ] Database setup procedures (if needed)
- [ ] Advanced NGINX configs for high-traffic sites

## Related Documentation

- [Server Setup](/guides/server-setup/) - Initial server configuration
- [Network Configuration](/guides/network-config/) - Network considerations
