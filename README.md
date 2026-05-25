# Redmine Ansible Deployment

## Description

Automatic deployment of Redmine using:

- Ansible
- Docker
- nginx
- PostgreSQL

## Requirements

- Ubuntu server
- Ansible installed locally
- SSH access

## Run

```bash
ansible-playbook -i inventory.ini playbook.yml
Result

Redmine available on:

http://SERVER_IP


---
