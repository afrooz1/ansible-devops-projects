# Ansible Linux Server Configuration Automation

## Project Overview

This project automates common Linux server configuration tasks across multiple Ubuntu servers using Ansible.

It demonstrates how to manage users, groups, packages, directories, permissions, and SSH public keys through YAML playbooks. It also uses variables, loops, conditions, and Ansible facts to make automation reusable and flexible.

## Lab Architecture

The lab consists of three Ubuntu 24.04 virtual machines:

| Machine | Hostname | Role | IP Address |
|---|---|---|---|
| VM1 | afrooz1 | Ansible Control Node | 10.0.20.6 |
| VM2 | afrooz2 | Application Server | 10.0.20.21 |
| VM3 | afrooz3 | Web Server | 10.0.20.24 |

Ansible connects to the managed servers over SSH using key-based authentication.

## Technologies Used

- Ansible Core 2.16.3
- Ubuntu 24.04 LTS
- YAML
- OpenSSH
- APT Package Manager

## Project Structure

```text
project-03-linux-configuration/
├── group_vars/
│   └── all.yml
├── users-groups.yml
├── packages.yml
├── directories.yml
├── ssh-keys.yml
├── variables-test.yml
├── variables-loop.yml
├── conditions.yml
├── system-info.yml
├── web-server-packages.yml
├── site.yml
└── README.md
```

## Automation Tasks

### 1. User and Group Management
- Creates a `devops` group.
- Creates a `deploy` user.
- Configures the user's home directory and Bash shell.

### 2. Package Management
Installs essential Linux packages:
- curl
- git
- unzip
- htop
- tree

### 3. Directory and Permission Management
Creates a standard directory structure under `/opt/devops`:

- `/opt/devops`
- `/opt/devops/scripts`
- `/opt/devops/logs`
- `/opt/devops/config`

Configures ownership, group membership, and directory permissions.

### 4. SSH Key Management
- Creates the `.ssh` directory for the deploy user.
- Adds the Ansible control node's public key to the deploy user's authorized keys.
- Verifies key-based SSH access.

### 5. Ansible Variables and Reusability
Uses `group_vars/all.yml` to define reusable configuration values, including usernames, groups, directories, permissions, and package lists.

### 6. Conditions and Ansible Facts
- Uses conditions to execute tasks based on operating system and server group.
- Gathers hostname, operating system, IP address, CPU, and memory information.
- Installs Nginx only on servers belonging to the `web_servers` group.

## Running the Project

Run these commands from the Ansible control node's project root:

### Check connectivity

```bash
ansible all -m ping
```

### Check playbook syntax

```bash
ansible-playbook --syntax-check project-03-linux-configuration/site.yml
```

### Run the master playbook

```bash
ansible-playbook project-03-linux-configuration/site.yml
```

The master playbook imports the individual configuration playbooks in sequence.

## Verification and Testing

The project was tested on both managed Ubuntu servers.

Verification included:

- Checking user and group creation.
- Confirming installed packages.
- Checking directory ownership and permissions.
- Testing SSH access using the deploy account.
- Confirming Nginx was installed on the web server.
- Checking conditional task execution based on server groups.
- Running the master playbook multiple times to verify idempotency.

### Idempotency Results

The master playbook was executed twice successfully.

| Result | VM2 | VM3 |
|---|---:|---:|
| Successful tasks | 13 | 14 |
| Changed | 0 | 0 |
| Failed | 0 | 0 |
| Unreachable | 0 | 0 |

The second execution reported zero changes on both servers, confirming that the desired configuration was already in place.

## Ansible Concepts Practiced

- Inventory and host groups
- Playbooks and tasks
- Ansible modules
- Variables and group variables
- Loops
- Conditional execution
- Ansible facts
- SSH key-based authentication
- Master playbooks using `import_playbook`
- Idempotency

## Scope and Security Notes

This is a hands-on automation lab. SSH public key access was configured for the `deploy` user, while the existing root SSH access was retained to avoid accidental lockout during testing.

SSH daemon hardening and production security policies are outside the scope of this project.

## Learning Outcome

Built practical experience in automating repeatable Linux server configuration across multiple managed hosts using Ansible, with a focus on reusable playbooks, conditional execution, and idempotent automation.
