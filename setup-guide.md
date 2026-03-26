# SEED Labs CSRF Lab - VM Setup Guide

## VM Info

| Detail | Value |
|---|---|
| **Public IP** | `20.124.224.69` |
| **Username** | `azure` |
| **Password** | `SeedLab2026Az#` |
| **Size** | Standard_D2s_v3 (2 vCPUs, 8 GB RAM) |
| **Image** | Ubuntu Server 22.04 LTS |
| **Resource Group** | `seedlabs-rg` |
| **Open Ports** | 22 (SSH), 80, 443, 3389 (RDP) |

## Setup Steps

### Step 1: Create Azure VM
```bash
az group create --name seedlabs-rg --location eastus
az vm create \
  --resource-group seedlabs-rg \
  --name seedlab-csrf-vm \
  --image Canonical:0001-com-ubuntu-server-jammy:22_04-lts:latest \
  --size Standard_D2s_v3 \
  --admin-username azure \
  --admin-password 'SeedLab@2026!' \
  --authentication-type password \
  --public-ip-sku Standard
```

### Step 2: Open Ports on Azure
```bash
az vm open-port --resource-group seedlabs-rg --name seedlab-csrf-vm --port 80 --priority 1010
az vm open-port --resource-group seedlabs-rg --name seedlab-csrf-vm --port 443 --priority 1020
az vm open-port --resource-group seedlabs-rg --name seedlab-csrf-vm --port 3389 --priority 1030
```

### Step 3: Enable SSH Password Auth
Via `az vm run-command` (runs as root on VM):
```bash
az vm run-command invoke \
  --resource-group seedlabs-rg \
  --name seedlab-csrf-vm \
  --command-id RunShellScript \
  --scripts '
sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/" /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
systemctl restart sshd
'
```

### Step 4: SSH into VM and Install Docker
```bash
ssh azure@20.124.224.69
```
```bash
sudo apt update && sudo apt install -y docker.io docker-compose unzip curl
sudo usermod -aG docker azure
```

### Step 5: Upload and Extract Lab Files
From local machine (via SCP or SSH key):
```bash
scp Labsetup.zip azure@20.124.224.69:/home/azure/
```
On the VM:
```bash
cd ~
unzip -o Labsetup.zip
```

### Step 6: Configure /etc/hosts
```bash
sudo sh -c 'echo "10.9.0.5    www.seed-server.com" >> /etc/hosts'
sudo sh -c 'echo "10.9.0.5    www.example32.com" >> /etc/hosts'
sudo sh -c 'echo "10.9.0.105  www.attacker32.com" >> /etc/hosts'
```

### Step 7: Build and Start Containers
```bash
cd ~/Labsetup
docker-compose build
docker-compose up -d
docker ps
```
Running containers:
- `elgg-10.9.0.5` — Elgg web server (`www.seed-server.com`)
- `mysql-10.9.0.6` — MySQL database
- `attacker-10.9.0.105` — Attacker web server (`www.attacker32.com`)

### Step 8: Install Desktop Environment + xrdp + Firefox
```bash
sudo apt update
sudo DEBIAN_FRONTEND=noninteractive apt install -y xfce4 xfce4-goodies xrdp firefox
sudo systemctl enable xrdp
sudo systemctl start xrdp
echo "xfce4-session" > ~/.xsession
sudo systemctl restart xrdp
```

### Step 9: Connect via RDP
1. Open **Microsoft Remote Desktop** (Mac App Store) or **Remote Desktop Connection** (Windows)
2. Connect to: `20.124.224.69`
3. Username: `azure`
4. Password: `SeedLab2026Az#`
5. Open Firefox and visit `http://www.seed-server.com`

## Lab User Accounts

| Username | Password |
|---|---|
| admin | seedelgg |
| alice | seedalice |
| boby | seedboby |
| charlie | seedcharlie |
| samy | seedsamy |

## Useful Commands
```bash
# Check running containers
docker ps

# Restart containers
cd ~/Labsetup && docker-compose down && docker-compose up -d

# Get a shell inside a container
docker exec -it elgg-10.9.0.5 /bin/bash

# Attacker HTML files location (on VM)
~/Labsetup/attacker/
```
