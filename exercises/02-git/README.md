# Exercise 2 — Utilize Git

## Goals
- Install Git
- Initialize a repo, add and commit a playbook
- Modify and manage version changes

## Quick steps
```bash
# Install git
sudo dnf install git

# Configure user
git config --global user.name "aciadmin"
git config --global user.email "aciadmin@acidomain.com"

# Init repo & add file
cd Module_7
git init
git add pfsense_update_dns_server.yml
git commit -m "Initial commit: add playbook"

# Modify & commit again
nano pfsense_update_dns_server.yml
# change dns_addresses value

git add pfsense_update_dns_server.yml
git commit -m "Modified DNS server address"
git log
```

## Outputs to capture
- `git status` results before and after commits
- `git log` showing history of changes
- Modified playbook with updated DNS address
