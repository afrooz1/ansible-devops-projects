# Ansible DevOps Projects

A collection of hands-on DevOps automation projects built using **Ansible**. This repository demonstrates practical infrastructure automation, application deployment, Linux server configuration, service management, and reusable automation practices.

The projects are developed and tested in a multi-VM Ubuntu lab environment.

## Projects

| Project | Description | Status |
|---|---|---|
| [Project 01 – Node.js Deployment](./project-01-nodejs-deployment/) | Automated Node.js application deployment on Ubuntu, including dependency installation, systemd service management, and application health checks. | Completed |
| [Project 02 – Nginx Automation](./project-02-nginx-automation/) | Automated Nginx installation, web server configuration, website deployment, and service validation. | Completed |
| [Project 03 – Linux Configuration](./project-03-linux-configuration/) | Automated Linux user and group management, package installation, directory permissions, SSH key configuration, and conditional tasks across multiple servers. | Completed |
| Project 04 – Docker Deployment | Automating Docker and Docker Compose deployment using Ansible. | Planned |
| Project 05 – Ansible Roles | Building reusable Ansible roles for infrastructure automation. | Planned |

## Technologies

- Ansible Core
- Ubuntu Linux
- YAML
- OpenSSH
- Linux systemd
- Nginx
- Node.js
- Docker and Docker Compose
- Git and GitHub

## Lab Architecture

The projects use three Ubuntu virtual machines:

| Machine | Hostname | Role |
|---|---|---|
| VM1 | afrooz1 | Ansible Control Node |
| VM2 | afrooz2 | Application Server |
| VM3 | afrooz3 | Web Server |

Ansible manages the remote servers over SSH using key-based authentication.

## Repository Structure

```text
ansible-devops-projects/
├── project-01-nodejs-deployment/
│
├── project-02-nginx-automation/
│
├── project-03-linux-configuration/
│   └── group_vars/
│
├── project-04-docker-deployment/   (Planned)
│
└── project-05-ansible-roles/       (Planned)
```

## Skills and Concepts Practiced

- Ansible inventory and host groups
- YAML playbooks and tasks
- Ansible modules
- Variables and group variables
- Loops and conditional execution
- Ansible facts
- SSH key-based authentication
- Linux user and group management
- Package and directory management
- Application deployment and systemd services
- Nginx configuration and website deployment
- Master playbooks using `import_playbook`
- Idempotency and configuration validation

## Learning Objectives

- Automate repetitive infrastructure tasks.
- Manage multiple Linux servers using Ansible.
- Deploy and configure applications and services.
- Write reusable and idempotent playbooks.
- Use variables, loops, conditions, and facts effectively.
- Validate configurations and troubleshoot automation tasks.
- Apply DevOps practices to practical infrastructure scenarios.

## About

This repository documents practical Ansible projects developed and tested in a virtual lab environment to build hands-on experience in infrastructure automation and DevOps engineering.

Each project includes its own README with implementation details, execution instructions, and verification results.
