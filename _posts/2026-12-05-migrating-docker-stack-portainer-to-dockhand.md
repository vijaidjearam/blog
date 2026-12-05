---
date: 2026-12-05 11:02:00
title: Migrating Docker Stacks from Portainer to Dockhand - Complete Zero-Downtime Guide
category: dockhand
tags: portainer dockhand
---


Transitioning container management platforms across a homelab or production environment requires a precise understanding of container state, volume bindings, and stack configuration files. As community preferences evolve within the self-hosting ecosystem—highlighted by recent survey data showing Dockhand gaining equal traction alongside Portainer, combined with Portainer Community Edition's scheduled end-of-support in August 2027—migrating workloads to Dockhand offers a modern, lightweight interface.

This comprehensive guide details the technical workflow for migrating Docker stacks, standalone containers, and volume data from Portainer to Dockhand without losing application state or data volumes.


## 1. Executive Context & Architectural Storage Mechanics

Understanding how Docker isolates data persistence from orchestration platforms is the cornerstone of a safe migration. Neither Portainer nor Dockhand stores application database files or application states directly within their own binary software. Instead, both tools interact directly with the host system's Docker engine through the Docker UNIX socket (`/var/run/docker.sock`).

When Docker creates persistent volumes for a stack managed by Docker Compose, it assigns a deterministic name tag structured as `<stack_name>_<volume_name>`. For example, a password manager stack named `vaultwarden` utilizing a volume defined as `data` yields a persistent host storage locker named `vaultwarden_data`.

> **Critical Persistence Rule**: Because volume identifiers rely on the exact stack name, launching an application under an identical stack name in Dockhand instructs Docker to attach the pre-existing storage volume (`vaultwarden_data`). Launching the same application under a modified stack name (such as `passwords`) forces Docker to provision a brand-new, completely empty volume (`passwords_data`), resulting in apparent data loss.

### Workload Classification Matrix

Before initiating any commands, audit your existing Portainer instance to classify each application. Different container deployment methods require distinct migration paths.

| Control Type in Portainer | Description | Example Application | Required Migration Pathway |
| :--- | :--- | :--- | :--- |
| **Limited Control (Folder Stack)** | Created from host system Compose files residing in host directories. | Notification service (`ntfy`), Document management (`Paperless`) | Direct adoption via Dockhand folder scanner. |
| **Total Control (Editor Stack)** | Created directly inside Portainer's web editor; Compose files reside inside Portainer's internal storage volume. | Credential manager (`Vaultwarden`) | Extract Compose & `.env` files from Portainer volume prior to container removal. |
| **Unmanaged (`docker run`)** | Standalone containers executed via CLI commands without a Compose file. | Uptime monitor (`Uptime Kuma`) | Generate stack configuration via Dockhand Compose generator tab. |


## 2. Environment Prerequisites & Installation

To perform the migration, establish an SSH session with your target Linux host system (e.g., running Ubuntu with Docker 29 and active Portainer 2.45 deployments).

### Establishing Remote CLI Access

Execute the SSH connection command from your local terminal:

```bash
ssh user@10.37.0.54
```

Upon initial connection, accept the host fingerprint prompt by typing `yes` and entering your user account credentials when prompted.

### Deploying the Dockhand Container

Dockhand runs as a Docker container with administrative access to the Docker socket and explicit host directory mounts. Execute the deployment command using `sudo`:

```bash
sudo docker run -d \
  --name dockhand \
  --restart unless-stopped \
  -p 3000:3000 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /opt/dockhand:/opt/dockhand \
  -v /opt/stacks:/opt/stacks \
  kadirrangwala/dockhand:latest
```


## 3. Initial Setup: Environment Binding & Authentication

After starting the container, open a web browser and navigate to `http://YOUR_SERVER_IP:3000`. Upon initial access, Dockhand displays a warning banner indicating that authentication is currently disabled.

### Step 1: Binding the Docker Engine Environment

1. Navigate to **Settings** in the left sidebar and select **Add Environment**.
2. Configure the local Docker host environment settings:
   - **Environment Name**: `homelab`
   - **Connection Type**: Select `Unix socket` (manages the local Docker engine on the same machine).
   - **Public IP**: Input your server's local network IP address (e.g. `10.37.0.54`). This setting makes service port shortcuts directly clickable in the UI.
3. Click **Test Connection**. Dockhand will scan the socket and confirm the Docker daemon version (e.g., Docker 29 with active running containers).
4. Click **Add** to register the environment.


### Step 2: Enabling User Authentication & Security Hardening

1. Within **Settings**, select the **Authentication** tab and navigate to **Users**.
2. Click **Add User**, enter your desired administrative username, input a secure user password, and confirm the password.
3. Click **Create User**.
4. Return to the top of the **Authentication** tab and toggle the **Authentication** switch from **Off** to **On**. The platform will confirm with an *Authentication enabled* prompt.
5. Reload the page and log in using your newly created administrative credentials.

> **Security Advisory**: Keep Dockhand updated, enforce authentication at all times, and never expose the Dockhand interface directly to the open internet without an authenticated reverse proxy. Dockhand is free for home lab usage under a source-available license, transitioning to full open source four years after each release.


## 4. Migration Workflow 1: Server Folder Stacks (Limited Control)

Applications originally launched in Portainer from pre-existing host directories (marked as **Limited** control in Portainer's Stacks list) can be adopted directly into Dockhand without application downtime.

### Adopting the `ntfy` Notification Stack

1. Open the **Stacks** page in Dockhand. Portainer-managed applications appear listed with an **Untracked** status tag, indicating Dockhand detects the active containers but lacks the directory location of their source Compose files.
2. Click **Adopt** in the upper action menu.
3. Browse the directory tree to `/opt/stacks` and click **Scan this folder**.
4. The scan results will display identified subdirectories. Check the selection box next to `ntfy`.
5. Click **Adopt 1 Stack**.

The status label for `ntfy` immediately changes from **Untracked** to **Internal**, displaying its associated directory path `/opt/stacks/ntfy`. Adopting an active stack requires zero container restarts—the existing container remains active, retaining all cached notification payloads and system data (`ntfy_cache`).


## 5. Migration Workflow 2: Portainer Editor Stacks (Total Control)

Applications created directly within Portainer web editor (marked as **Total** control in Portainer) store their configuration files inside Portainer internal volume (`portainer_data`). If Portainer is deleted before these files are extracted, the stack configurations are permanently lost.

### Step 1: Extracting Stack Files from Portainer Storage

Connect to your server terminal. Portainer stores web editor stack configurations in a numbered directory structure inside `/var/lib/docker/volumes/portainer_data/_data/compose/`. The directory number corresponds to the Stack ID shown in Portainer URL bar when viewing the stack details (e.g., Stack ID `1` for `vaultwarden`).

Inspect the contents of the stack storage directory using `sudo`:

```bash
sudo ls -la /var/lib/docker/volumes/portainer_data/_data/compose/1/
```

Inside this directory are two essential files:
- `docker-compose.yml`: The main stack Compose configuration file.
- `stack.env`: Environment variables configured inside Portainer web editor.

### Step 2: Creating the Target Directory and Copying Configurations

Create a new directory under `/opt/stacks/`. The folder name **must match the Portainer stack name exactly** (`vaultwarden`):

```bash
sudo mkdir -p /opt/stacks/vaultwarden
```

Copy the stack compose file into the target directory, saving it specifically as `compose.yaml`:

```bash
sudo cp /var/lib/docker/volumes/portainer_data/_data/compose/1/docker-compose.yml /opt/stacks/vaultwarden/compose.yaml
```

Copy the environment configuration file, saving it specifically as `.env` (the standard hidden environment file recognized by Docker Compose):

```bash
sudo cp /var/lib/docker/volumes/portainer_data/_data/compose/1/stack.env /opt/stacks/vaultwarden/.env
```

Verify that both files are present in the target directory:

```bash
sudo ls -la /opt/stacks/vaultwarden
```

### Step 3: Transitioning the Stack from Portainer to Dockhand

1. In the Portainer web UI, select the `vaultwarden` stack and click **Stop this stack**. Stopping the stack removes the running container while keeping the `vaultwarden_data` volume intact on the host.
2. Open the Dockhand web UI and navigate to **Stacks**.
3. Click **Adopt**, navigate to `/opt/stacks`, and click **Scan this folder**.
4. Select `vaultwarden` (which will be pre-selected as an inactive stack folder) and click **Adopt 1 Stack**.
5. Locate `vaultwarden` in the Stacks list and click **Start**.

Dockhand starts the container, attaching to the existing `vaultwarden_data` volume. Navigating to the Vaultwarden web interface confirms all user accounts, master passwords, and encrypted vault records remain fully accessible.

### Troubleshooting: Resolving Mismatched Volume Names

If a stack folder is accidentally named `passwords` instead of `vaultwarden`, Dockhand creates a new empty volume named `passwords_data`, causing authentication failures due to an empty database.

To fix a volume mismatch error:
1. In Dockhand, select the misconfigured stack (`passwords`) and click **Remove**.
2. In the removal confirmation modal, verify that **only the newly created empty volume** (`passwords_data`) is selected under *Delete named volumes*. Never delete the original application volume (`vaultwarden_data`). Click **Remove**.
3. Rename the host directory using CLI commands:

```bash
sudo mv /opt/stacks/passwords /opt/stacks/vaultwarden
```

4. Re-adopt the stack in Dockhand from `/opt/stacks/vaultwarden` and click **Start**.


## 6. Migration Workflow 3: Stacks with Environment (.env) Files

Stacks utilizing external environment variables—such as document management system `Paperless` running database, redis cache, and application containers—rely on path definitions stored in `.env` files.

### Verifying Environment Variable Injection

1. Inspect the contents of your host stack directory using `cat` and `grep`:

```bash
cat /opt/stacks/paperless/.env
```

*Example output:*
```env
DATA_PATH=/srv/paperless
```

Verify how Compose maps this variable into volume configurations:

```bash
grep DATA_PATH /opt/stacks/paperless/compose.yaml
```

2. In Dockhand, click **Adopt**, scan `/opt/stacks`, select `paperless`, and click **Adopt 1 Stack**.
3. Open the `paperless` stack in Dockhand and select the **Editor** view.
4. Verify that Dockhand accurately detects and loads the `.env` tab alongside `compose.yaml`, displaying `DATA_PATH=/srv/paperless`.

> **Mount Path Note**: If `.env` variables fail to appear, verify that your Step 1 deployment command mounted the host stack path identically on both sides of the volume flag (`-v /opt/stacks:/opt/stacks`).

---

## 7. Migration Workflow 4: Converting Standalone Containers to Stacks

Containers deployed via legacy `docker run` commands (such as `Uptime Kuma`) lack Compose definition files. Dockhand can automatically generate stack definitions from active standalone containers.

### Generating a Stack Definition from an Active Container

1. In Dockhand, navigate to the **Containers** page and click on `uptime-kuma`.
2. Select the **Compose** tab. Dockhand automatically parses the container runtime configuration and maps its storage volume as an `external` volume named `uptime-kuma`.
3. Click **Save as new stack**, keep the stack name as `uptime-kuma`, and click **Create**.
4. Navigate back to **Containers**, select the original standalone `uptime-kuma` container, and click **Remove** -> **Confirm**. Removing the container leaves the external host storage volume untouched.
5. Open **Stacks**, locate the newly created `uptime-kuma` stack, and click **Start**.

The service resumes execution as a managed stack, retaining all historical uptime data and monitoring endpoints.


## 8. Replacing Watchtower with Native Dockhand Automation

Legacy automated container update tools such as Watchtower present compatibility issues with modern Docker daemons (e.g., Docker 29) due to deprecated API client libraries. Dockhand incorporates native update checks and container update scheduling.

### Step 1: Enabling Scheduled Image Update Checks

1. In Dockhand, navigate to **Settings** -> **Environments**.
2. Select and edit your `homelab` environment, then open the **Updates** tab.
3. Enable **Scheduled update check** and configure the execution schedule (e.g., daily at `04:00`).
4. Set your local timezone (e.g., `America/New_York`).
5. Keep **Automatically update containers** disabled to ensure Dockhand sends update notifications without making unauthorized container changes across your server.
6. Click **Save**.

### Step 2: Configuring Webhook Notifications via ntfy

1. In **Settings**, navigate to **Notifications** and click **Add Channel**.
2. Select **Webhooks** as the channel type and name the channel `ntfy`.
3. Enter your ntfy server topic URL using the following format:

`http://SERVER_IP:8080/dockhand`

4. Click **Test**. Verify that the test notification payload arrives successfully in your ntfy application.
5. Click **Add** to save the notification channel.
6. Return to **Settings** -> **Environments**, edit `homelab`, open the **Notifications** tab, attach the `ntfy` channel, and click **Save**.

### Step 3: Configuring Container-Specific Auto-Updates

For workloads where automated updates are desired (such as `Paperless` web frontend):

1. Navigate to **Containers**, locate the target container, and click **Edit**.
2. Enable **Automatic image updates**.
3. Select an update frequency schedule (**Daily**, **Weekly**, or **Custom Cron**).
4. Click **Update Container**.

### Step 4: Decommissioning Watchtower

After verifying Dockhand update notifications, stop and remove the legacy Watchtower container via SSH:

```bash
sudo docker stop watchtower
```

```bash
sudo docker rm watchtower
```


## 9. Decommissioning Portainer & Final System Verification

Allow your workloads to run under Dockhand management for several days to verify operational stability. Once confirmed, decommission Portainer and purge its internal storage volume.

### Decommissioning Portainer Commands

Stop and remove the Portainer container:

```bash
sudo docker stop portainer
```

```bash
sudo docker rm portainer
```

Remove Portainer internal host storage volume (only execute this after verifying all Web Editor stacks were successfully extracted in Workflow 2):

```bash
sudo docker volume rm portainer_data
```

### Final System Auditing

Verify that all active containers are running properly under Dockhand management:

```bash
sudo docker ps
```

Audit remaining host storage volumes to confirm all persistent application volumes are active:

```bash
sudo docker volume ls
```

By completing these steps, your Docker stacks, volumes, compose definitions, and automated updates are fully migrated to Dockhand with zero data loss.


| | |
|---|---|
| Video guide: | [![Watch on YouTube](https://img.youtube.com/vi/iEQ6XG0rzn8/hqdefault.jpg)](https://www.youtube.com/watch?v=iEQ6XG0rzn8) |


