# Kubernetes Ansible Automation

This project uses Ansible to automate basic Kubernetes cluster health checks.

## Project Overview

The playbook checks Kubernetes cluster connectivity, node status, staging namespace pods, and Helm releases.

## Tools Used

- Ansible
- Kubernetes
- kubectl
- Helm
- kind
- Ubuntu Linux

## Project Structure

```text
k8s-ansible-config/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── playbooks/
│   └── cluster-health.yml
└── README.md
```
## How to Run
Check Ansible connectivity:

ansible local -m ping

Validate playbook syntax:

ansible-playbook playbooks/cluster-health.yml --syntax-check

Run the health check:

ansible-playbook playbooks/cluster-health.yml

## Features
- Kubernetes API connectivity check
- Kubernetes node status check
- Staging namespace pod status check
- Helm release status check
- Retry mechanism for Helm checks
