# Node.js Application Deployment Using Ansible

## 1. Project Overview

This project demonstrates automated deployment of a Node.js application on an Ubuntu server using Ansible.

Ansible is used to configure the target server, install application dependencies, deploy application files, configure a systemd service, and verify application availability.

The deployment is designed to be repeatable and idempotent.

## 2. Objectives

- Automate Node.js and npm installation.
- Create a dedicated Linux user for the application.
- Configure application directories and permissions.
- Deploy application source files using Ansible.
- Install dependencies using `npm ci` and `package-lock.json`.
- Validate application syntax.
- Configure and manage the application using systemd.
- Verify application health through HTTP requests.
- Test automatic service recovery after a process failure.
- Demonstrate Ansible idempotency.

## 3. Lab Architecture

| Component | Responsibility |
|---|---|
| VM1 – afrooz1 | Ansible Control Node |
| VM2 – afrooz2 | Node.js Application Server |
| Operating System | Ubuntu 24.04 LTS |
| Application Port | 3000 |
| Application User | nodeapp |
| Service Manager | systemd |

Ansible connects to the managed server over SSH and executes the deployment tasks remotely.

## 4. Technologies Used

- Ansible Core 2.16.3
- Ubuntu 24.04 LTS
- Node.js 18
- npm
- Express.js 4
- Linux systemd
- YAML
- SSH

## 5. Project Structure

```text
project-01-nodejs-deployment/
├── app/
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
├── site.yml
├── install-nodejs.yml
├── create-app-user.yml
├── create-app-directory.yml
├── deploy-app-files.yml
├── install-dependencies.yml
├── validate-app.yml
├── configure-nodeapp-service.yml
└── README.md
```

## 6. Deployment

Run the complete deployment from the Ansible project root:

```bash
ansible-playbook project-01-nodejs-deployment/site.yml
```

The master playbook imports the individual playbooks in the correct execution order.

## 7. Application Endpoints

**Homepage**

```text
http://<server-ip>:3000/
```

**Health Check**

```text
http://<server-ip>:3000/health
```

Expected health response:

```json
{
  "status": "healthy"
}
```

## 8. Service Management

Check service status:

```bash
systemctl status nodeapp
```

Restart the service:

```bash
systemctl restart nodeapp
```

Check whether it starts automatically at boot:

```bash
systemctl is-enabled nodeapp
```

View application logs:

```bash
journalctl -u nodeapp
```

The application runs under the dedicated `nodeapp` Linux account instead of root.

## 9. Testing and Verification

The following tests were performed:

- Verified Node.js and npm installation.
- Verified application user and directory permissions.
- Verified application file deployment.
- Installed Express.js using `npm ci --omit=dev`.
- Validated JavaScript syntax using `npm run build`.
- Verified systemd service status.
- Verified homepage and health-check endpoints using Ansible's URI module.
- Restarted the application through Ansible.
- Simulated a process failure and verified automatic systemd recovery.
- Re-executed all playbooks to verify idempotency.

### Idempotency Result

The complete master playbook was executed again after deployment.

```text
PLAY RECAP
afrooz2 : ok=16 changed=0 unreachable=0 failed=0 skipped=1
```

This confirms that Ansible did not make unnecessary configuration changes during the second execution.

### Automatic Recovery Result

The Node.js process was deliberately terminated in the lab.

systemd successfully restarted the application using:

```ini
Restart=on-failure
RestartSec=5
```

The service returned to an active state, and the health endpoint responded with HTTP 200.

## 10. Key Learnings

- Ansible inventory and managed-node connectivity.
- Ansible modules and playbook execution.
- Linux users, permissions, and ownership.
- Application deployment automation.
- Reproducible dependency installation.
- systemd service management.
- Application health checks.
- Idempotency and automated recovery.
- Reusable playbooks and master playbook orchestration.

## 11. Future Improvements

- Introduce Ansible roles for reusable automation.
- Use Ansible Vault for sensitive variables.
- Configure Nginx as a reverse proxy.
- Add deployment handlers and application update notifications.
- Integrate the deployment workflow with GitHub Actions.
