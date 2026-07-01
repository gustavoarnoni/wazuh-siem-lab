# Setup Guide

## Requirements

- VirtualBox
- 2x Ubuntu Server 24.04 ISO
- 8GB+ RAM recommended

## Network Configuration

Both VMs use two network adapters:
- **Adapter 1**: Host-only (192.168.56.x) — communication between VMs
- **Adapter 2**: NAT — internet access for installation

## VM Specs

| VM | RAM | CPU | Disk |
|---|---|---|---|
| wazuh-server | 4GB | 2 cores | 50GB |
| wazuh-agent | 2GB | 1 core | 20GB |

## Installing Wazuh Server

```bash
curl -o wazuh-install.sh https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash wazuh-install.sh -a
```

Access the dashboard at `https://192.168.56.102`

## Installing Wazuh Agent

```bash
curl -o wazuh-agent.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.0-1_amd64.deb
sudo WAZUH_MANAGER='192.168.56.102' dpkg -i ./wazuh-agent.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```
