Welcome to the Internal Documentation site. This site contains comprehensive tutorials, guides, and documentation for our infrastructure.

## Documentation Sections

- **Network Configuration** - Network architecture using subnets (172.x for home/internal, 10.x for servers), OPNsense management, and IoT network isolation. Covers subnet-based traffic isolation instead of VLANs.

- **Server Setup** - Complete Ubuntu 24.04 server setup on Proxmox. Includes security hardening, runtime environments (Python, Node.js/pnpm), Cloudflare Tunnel configuration, NGINX setup, SSH access, and the multi-project automated deployment system.

- **Creating Websites** - Step-by-step checklist for deploying new websites using our automated deployment system. Covers Cloudflare Tunnel routes, NGINX configuration, and automated Git-based deployments with cron automation.

- **AI & Automation** - Agent prompts including our primary development strategy prompt, and automation scripts for infrastructure management.

## Infrastructure Overview

- **Platform**: Proxmox
- **OS**: Ubuntu 24.04 (preferred)
- **Networking**: OPNsense for internal IP/router management
- **Security**: Cloudflare Tunnel + Zero Trust
- **Deployment**: Automated Git-based deployments
- **Web Server**: NGINX

This documentation follows our development philosophy: simple, practical, and focused on getting things done efficiently. Use the sidebar to navigate to specific guides.

# System Documentation Index

## Server Setup
- [[Ubuntu Setup]]
- [[Security Hardening]]
- [[Runtime Environments]]
- [[Cloudflare Tunnel]]
- [[NGINX Setup]]
- [[SSH Access]]
- [[Auto Deploy System]]

## Network Configuration
- [[Architecture Overview]]
- [[172 Network]]
- [[10 Network]]
- [[IoT Segmentation]]
- [[OPNsense Management]]
- [[Subnet Isolation]]

## Creating Websites
- [[Deployment Checklist]]
- [[Cloudflare Routes]]
- [[NGINX Examples]]
- [[Auto Deploy Guide]]
- [[Troubleshooting]]