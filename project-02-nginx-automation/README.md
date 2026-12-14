# Project 02: Nginx Web Server Automation with Ansible

## Overview

This project automates the installation, configuration, and deployment of a static website using Ansible.

Ansible runs from a control node and manages an Ubuntu web server over SSH without requiring an agent on the managed server.

## Lab Environment

- Control Node: afrooz1
- Managed Node: afrooz3
- Operating System: Ubuntu 24.04 LTS
- Automation Tool: Ansible Core 2.16.3
- Web Server: Nginx 1.24.0
- Web Server Port: 80

## Project Structure

```text
project-02-nginx-automation/
├── files/
│   └── index.html
├── install-nginx.yml
├── configure-nginx.yml
├── deploy-website.yml
├── site.yml
└── README.md
```

## Automation Tasks

1. Update the APT package cache.
2. Install Nginx.
3. Enable and start the Nginx service.
4. Create the website directory.
5. Configure the Nginx server block.
6. Validate the Nginx configuration.
7. Reload Nginx when configuration changes.
8. Deploy the website HTML file.
9. Verify the deployment through HTTP.

## Execution

Run the complete automation from the Ansible project root:

```bash
ansible-playbook project-02-nginx-automation/site.yml
```

## Verification

Check Nginx service status:

```bash
ansible web_servers -m command -a "systemctl is-active nginx"
```

Check HTTP response:

```bash
ansible web_servers -m uri -a "url=http://127.0.0.1"
```

Expected HTTP status:

```text
200 OK
```

## Idempotency Testing

Executed the master playbook repeatedly.

Both executions completed successfully with:

- Successful tasks: 9
- Changed tasks: 0
- Failed tasks: 0
- Unreachable hosts: 0

## Key Ansible Concepts Practiced

- Inventory and host groups
- Playbooks and tasks
- APT package management
- File and directory management
- Copy module
- Nginx configuration
- Handlers and notifications
- Service management
- Master playbooks using `import_playbook`
- Idempotency and verification
