# Ubuntu 24.04 Setup Guide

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
