# Firewall Policy Automation using Ansible

## Overview
Automated firewall configuration across Linux servers using Ansible and Firewalld.

## Features
- Automated port management
- Service-based firewall rules
- External YAML configuration
- Dynamic rule deployment
- Centralized firewall management

## Technologies
- Ansible
- Firewalld
- Linux/RHEL
- YAML

## Usage

```bash
ansible-playbook -i inventory/hosts.ini playbooks/firewall.yml
