# Ansible Playbook for Nextcloud Deployment on Fedora 43

This Ansible playbook automates the deployment of a production-ready **Nextcloud** 
instance on a **Fedora 43** server. 

## Target Architecture

The playbook is structured into three specialized roles:
- **`common`:** Installs and enables `firewalld`, permanently opening standard network 
ports for HTTP and HTTPS traffic.
- **`database`:** Installs MariaDB server, performs basic software security isolation 
(root credential initialization), creates the Nextcloud storage schema, and maps dedicated database user permissions.
- **`nextcloud`:** Deploys native Fedora Nextcloud, Apache HTTPD, and SSL packages. 
It configures remote access via an Apache configuration symlink, 
waits for `config.php` initialization, and appends the network IP and domains into 
the required `trusted_domains` server whitelist.

---

## Prerequisites

Before executing the playbook, ensure you have fulfilled the following requirements:

1. **Control Node:** Ansible installed on your local deployment machine.
2. **Managed Node:** A remote server running **Fedora 43** with SSH access and 
a user with `sudo` privileges (default user for cloud images is usually `fedora`).
3. **Ansible Collections:** Install the required MySQL and Firewall collections on your local machine by running:
```bash
   ansible-galaxy collection install community.mysql ansible.posix

```

---

## Project Configuration

### 1. Update Global Variables (`group_vars/all.yml`)

Edit the `group_vars/all.yml` file to configure your desired database credentials and map your server's network parameters:

```yaml
---
# Database authentication and configuration variables
db_root_password: "Root_Password!"
db_nextcloud_user: "nextcloud_user"
db_nextcloud_password: "next_cloud_user_password!"
db_name: "nextcloud"

# Nextcloud network settings and trusted access locations
nextcloud_server_ip: ""          # Replace with your server's public IP address
nextcloud_trusted_domain: "docs.example.com" # Replace with your registered domain name

```

### 2. Define the Host Inventory (`hosts`)

Create an inventory file named `hosts` at the root of the project directory. 
Replace `192.168.1.10` with your actual server IP:

```ini
[nextcloud_servers]
192.168.1.10 ansible_user=fedora

```

---

## Execution Steps

### 1. Verify Connectivity

Test that Ansible can successfully reach your remote Fedora server using SSH:

```bash
ansible nextcloud_servers -i hosts -m ping

```

### 2. Run the Playbook

Execute the deployment using the following command. The playbook uses `become: true` 
to perform administrative tasks, so ensure your SSH user has passwordless sudo access 
or append `--ask-become-pass` if a password is required:

```bash
ansible-playbook -i hosts site.yml

```

---

## Post-Deployment Finalization

1. Once the playbook execution completes successfully, open a web browser and navigate to:
```text
http://<YOUR_SERVER_PUBLIC_IP>/nextcloud

```
2. You will be greeted by the Nextcloud graphical setup wizard.
3. Define your desired **Admin Account** username and password.
4. Under the **Database setup** section, choose **MySQL/MariaDB** and 
fill in the parameters matching your `group_vars/all.yml` file:
* **Database user:** `nextcloud_user`
* **Database password:** `next_cloud_user_password!`
* **Database name:** `nextcloud`
* **Database host:** `localhost`
5. Click **Install** to finalize the setup and enter in private cloud dashboard.
