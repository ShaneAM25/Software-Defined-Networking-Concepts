# Exercise 1 — Utilize Ansible

## Goals
- Install Ansible on AlmaLinux
- Deploy a playbook to configure pfSense DNS

## Quick steps
```bash
# AlmaLinux
sudo dnf install epel-release -y
sudo dnf install ansible -y
ansible-galaxy collection install pfsensible.core

# verify SSH trust
ssh admin@192.168.0.5
# accept fingerprint, enter password, exit

# Deploy playbook
cd Module_7
ansible-playbook -i hosts.yml pfsense_update_dns_server.yml
```

## Outputs to capture
- Installation logs
- SSH fingerprint acceptance
- PLAY RECAP confirming change
- Before/after `cat /etc/resolv.conf` on pfSense
