# Project 04 — Docker and Docker Compose Deployment with Ansible

## Overview

This project automates the deployment of a containerized Node.js application and an Nginx reverse proxy using Ansible, Docker, and Docker Compose.

The application runs inside a Docker container on an application server, while Nginx runs in a separate container on a web server and forwards incoming HTTP requests to the application.

Ansible manages Docker installation, application deployment, Nginx configuration, container lifecycle, and deployment verification across both servers.

The project also uses a Jinja2 template to dynamically retrieve the backend application address from the Ansible inventory instead of hardcoding lab IP addresses in the project source.

## Architecture

The deployment uses three virtual machines:

| Server | Role | Responsibilities |
|---|---|---|
| afrooz1 | Ansible Control Node | Executes playbooks and manages both servers |
| afrooz2 | Application Server | Runs the Node.js application container |
| afrooz3 | Web Server | Runs the Nginx reverse proxy container |

### Request Flow

1. A client sends an HTTP request to the web server.
2. The Nginx container receives the request on port 80.
3. Nginx forwards the request to the Node.js application on the application server.
4. The Node.js application processes the request and returns a response.
5. Nginx forwards the response to the client.

The application and reverse proxy run on separate Docker hosts. Communication between them uses the application server's published host port.

## Technologies Used

- Ansible Core
- Docker Engine
- Docker Compose V2
- Node.js
- Express.js
- Nginx
- Ubuntu Server 24.04 LTS
- YAML
- Jinja2

## Project Structure

```text
project-04-docker-deployment/
│
├── app/
│   ├── Dockerfile
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
│
├── docker/
│   └── docker-compose.yml
│
├── nginx/
│   ├── docker-compose.yml
│   └── nginx.conf.j2
│
├── install-docker.yml
├── deploy-nodeapp.yml
├── deploy-nginx.yml
├── site.yml
└── README.md
```

## Implementation

### 1. Docker Installation and Configuration

Created an Ansible playbook to install and configure Docker on both application and web servers.

Tasks include:

- Update the APT package cache.
- Install Docker Engine.
- Install the Docker Compose V2 plugin.
- Enable and start the Docker service.
- Verify Docker Engine and Docker Compose versions.

### 2. Node.js Application Containerization

Used the Express.js application from Project 01 and created a Dockerfile to containerize it.

The Dockerfile:

- Uses the official Node.js Alpine image.
- Sets the application working directory.
- Copies package files.
- Installs production dependencies using `npm ci --omit=dev`.
- Copies the application source.
- Exposes port 3000.
- Starts the application using npm.

Docker Compose manages the application container and publishes port 3000 on the application server.

### 3. Nginx Reverse Proxy Deployment

Created a separate Docker Compose deployment for Nginx on the web server.

The Nginx container:

- Uses the official Nginx Alpine image.
- Publishes port 80.
- Mounts the Nginx configuration as a read-only file.
- Uses the `unless-stopped` restart policy.

### 4. Dynamic Nginx Configuration with Jinja2

The Nginx configuration uses an Ansible Jinja2 template (`nginx.conf.j2`).

Instead of hardcoding the application server address, the template retrieves it dynamically from the Ansible inventory using:

- `groups` to identify the application server group.
- `hostvars` to access the selected server's inventory variables.
- `ansible_host` to retrieve its configured address.

Ansible renders the template and deploys the generated configuration to:

`/opt/nginx/nginx.conf`

This keeps lab-specific IP addresses out of the public project source and makes the deployment easier to adapt to different inventories.

### 5. Master Playbook

Created `site.yml` to combine the deployment workflow using `import_playbook`.

The master playbook executes:

1. Docker installation on both servers.
2. Node.js application deployment on the application server.
3. Nginx reverse proxy deployment on the web server.

This provides a single entry point for the complete deployment.

## Deployment

Run the commands from the Ansible control node, from the repository root directory.

### Check Playbook Syntax

```bash
ansible-playbook project-04-docker-deployment/site.yml --syntax-check
```

### Run the Complete Deployment

```bash
ansible-playbook project-04-docker-deployment/site.yml
```

### Run Individual Playbooks

Install Docker:

```bash
ansible-playbook project-04-docker-deployment/install-docker.yml
```

Deploy the Node.js application:

```bash
ansible-playbook project-04-docker-deployment/deploy-nodeapp.yml
```

Deploy the Nginx reverse proxy:

```bash
ansible-playbook project-04-docker-deployment/deploy-nginx.yml
```

## Verification and Testing

The deployment was verified through Ansible and remote server checks.

### Docker Installation

Verified Docker Engine and Docker Compose versions on both servers.

### Container Status

Used the following command to inspect running containers:

```bash
ansible all -b -m command -a "docker ps"
```

Verified that:

- The Node.js application container was running on the application server.
- The Nginx reverse proxy container was running on the web server.
- The expected container ports were published.

### Application Health Check

Verified the application directly through its health endpoint:

```bash
ansible app_servers -m uri -a "url=http://127.0.0.1:3000/health"
```

Expected response:

```json
{
  "status": "healthy"
}
```

### Reverse Proxy Health Check

Verified the application through the Nginx reverse proxy:

```bash
ansible web_servers -m uri -a "url=http://127.0.0.1/health"
```

The request returned HTTP 200 with the expected application health response.

The Express response header confirmed that the request successfully reached the backend application through Nginx.

### Jinja2 Template Verification

Inspected the generated configuration on the web server:

```bash
ansible web_servers -b -m command -a "grep proxy_pass /opt/nginx/nginx.conf"
```

Verified that the template was rendered with the actual backend address from the inventory.

### Idempotency Testing

Executed the deployment playbooks multiple times.

The second execution completed without unnecessary changes.

The Nginx deployment returned:

```text
ok=6
changed=0
unreachable=0
failed=0
```

The complete deployment also completed successfully with zero changes on subsequent runs.

### Container Recovery Testing

Tested container recovery by gracefully stopping the Nginx process inside the running container:

```bash
docker exec nginx-proxy nginx -s quit
```

Verified that Docker restarted the container according to its configured restart policy.

Checked the container status and confirmed that the reverse proxy became available again and returned a successful HTTP response.

## Key Ansible Concepts Practiced

- Multi-host inventory management.
- Ansible playbooks and task execution.
- Privilege escalation with `become`.
- APT package management.
- File and directory management.
- Copy and template modules.
- Jinja2 templating.
- Inventory variables, `groups`, and `hostvars`.
- Docker and Docker Compose automation.
- Container lifecycle management.
- Application health checks using the URI module.
- Idempotent infrastructure automation.
- Service and container recovery verification.
- Master playbooks using `import_playbook`.

## Security and Lab Considerations

- No private lab IP addresses are hardcoded in the public project source.
- The Nginx configuration is generated dynamically from the Ansible inventory.
- The Nginx configuration is mounted read-only inside the container.
- The application and reverse proxy use separate Docker hosts.
- The application is exposed through its published host port for communication with the reverse proxy.
- Firewall and network access-control configuration are outside the scope of this project and are intended for separate security practice.

## Learning Outcomes

Through this project, I gained practical experience in:

- Automating Docker installation and configuration across multiple Linux servers.
- Containerizing a Node.js application.
- Deploying and managing containers with Docker Compose.
- Configuring Nginx as a reverse proxy.
- Using Jinja2 templates to generate environment-specific configurations.
- Managing multi-server deployments through Ansible.
- Validating application availability and container recovery.
- Testing idempotency to ensure repeatable infrastructure automation.

---
