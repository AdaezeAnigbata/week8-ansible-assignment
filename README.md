# Pay-API Infrastructure Automation

This repository contains the Ansible automation code to configure the staging environment for the `pay-api` microservice. 

## Features
* **Multi-OS Support:** Handles both RedHat (Amazon Linux 2023) and Debian (Ubuntu) web servers dynamically using `when` conditions.
* **Database Configuration:** Installs, starts, and enables `mariadb105-server` strictly on the database nodes.
* **Dynamic Templating:** Uses Jinja2 templates to push server-specific facts (like IP and OS) and database variables to the web nodes.
* **Idempotency:** Utilizes Ansible Handlers to ensure web services are only restarted when configuration files actually change.
* **Role-Based Structure:** Refactored from a flat playbook into a highly reusable Ansible Role for easy sharing with QA and other teams.
