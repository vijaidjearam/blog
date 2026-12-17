---
date: 2026-12-17 15:37:00
title: Default Secret Encryption Key - for Nexus Repository
category: nexus
tags: docker nexus chocolatey
---

- `nexus1` → port `8082`, volume `chocolatey1-container-volume`.
- `nexus2` → port `8083`, volume `chocolatey2-container-volume`.

We can configure both directly in Dockhand without changing your existing repository volumes, container names, ports or network.

One important detail: **use a separate encryption key for each Nexus instance**. This avoids coupling their security configuration.

Your image is currently tagged `latest`, with a comment indicating version `3.99.2-01`. The following configuration retains your existing image declaration.

### **1. Create the encryption key files on the Docker host**

Connect to your Docker host using SSH and run:

```bash
sudo install -d -o 200 -g 200 -m 700 /opt/nexus/secrets

for instance in nexus1 nexus2; do
    KEY=$(openssl rand -hex 32)

    printf '{
  "active": "%s",
  "keys": [
    {
      "id": "%s",
      "key": "%s"
    }
  ]
}\n' "$instance" "$instance" "$KEY" \
    | sudo tee "/opt/nexus/secrets/${instance}.json" >/dev/null

    sudo chown 200:200 "/opt/nexus/secrets/${instance}.json"
    sudo chmod 600 "/opt/nexus/secrets/${instance}.json"

    unset KEY
done
```

This creates:

```
/opt/nexus/secrets/
├── nexus1.json
└── nexus2.json
```

The files are owned by UID 200, the Nexus container user.

### **2. Updated Dockhand Compose stack**

Here is your complete stack with the encryption configuration added.

```yaml

services:
  nexus1:
    image: sonatype/nexus3:latest #NEXUS_VERSION=3.99.2-01
    container_name: nexus1
    restart: unless-stopped

    ports:
      - "8082:8081"

    environment:
      NEXUS_SECRETS_KEY_FILE: /run/secrets/nexus-secrets.json

    volumes:
      - chocolatey1-container-volume:/nexus-data
      - /opt/nexus/secrets/nexus1.json:/run/secrets/nexus-secrets.json:ro
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    
    healthcheck:
      test:
        - CMD-SHELL
        - wget -q -O /dev/null http://127.0.0.1:8081/service/rest/v1/status || exit 1
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 5m

    networks:
      - network1

  nexus2:
    image: sonatype/nexus3:latest #NEXUS_VERSION=3.99.2-01
    container_name: nexus2
    restart: unless-stopped

    ports:
      - "8083:8081"

    environment:
      NEXUS_SECRETS_KEY_FILE: /run/secrets/nexus-secrets.json

    volumes:
      - chocolatey2-container-volume:/nexus-data
      - /opt/nexus/secrets/nexus2.json:/run/secrets/nexus-secrets.json:ro
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    healthcheck:
      test:
        - CMD-SHELL
        - wget -q -O /dev/null http://127.0.0.1:8081/service/rest/v1/status || exit 1
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 5m

    networks:
      - network1

networks:
  network1:
    name: nginx-proxy-manager_default
    external: true

volumes:
  chocolatey1-container-volume:
    external: true
    name: chocolatey1-container-volume

  chocolatey2-container-volume:
    external: true
    name: chocolatey2-container-volume

```

This preserves your existing named volumes and network. The encryption files are mounted read-only and independently for each instance.

The configuration follows Sonatype's documented `NEXUS_SECRETS_KEY_FILE` mechanism.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://help.sonatype.com\&sz=32)

Sonatype Help



### **3. Redeploy using Dockhand**

1. Open Dockhand.
2. Select your Nexus stack.
3. Replace the Compose configuration.
4. Redeploy the stack.
5. Wait until both containers are healthy.

Check that the files are accessible:

```bash
docker exec nexus1 ls -l /run/secrets/nexus-secrets.json
docker exec nexus2 ls -l /run/secrets/nexus-secrets.json
```

### **4. Trigger encryption migration**

This step is important. Configuring the custom key alone does not re-encrypt existing secrets.

For `nexus1`:

```bash
curl -u admin -X PUT \
  http://localhost:8082/service/rest/v1/secrets/encryption/re-encrypt \
  -H "Content-Type: application/json" \
  -d '{"secretKeyId":"nexus1"}'
```

For `nexus2`:

```bash
curl -u admin -X PUT \
  http://localhost:8083/service/rest/v1/secrets/encryption/re-encrypt \
  -H "Content-Type: application/json" \
  -d '{"secretKeyId":"nexus2"}'
```

You will be prompted for the respective Nexus admin passwords.

These requests schedule the re-encryption tasks. Check their completion under **Administration → System → Tasks**. Do not interrupt them.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://help.sonatype.com\&sz=32)

Sonatype Help



### **5. Verify the result**

Return to:

`Administration → System → Status`

You should now see:

**Default Secret Encryption Key — Healthy**

**Important backup recommendation:** Keep `/opt/nexus/secrets/` in your secure backup alongside your Nexus data volumes. Losing these encryption keys can make stored credentials unrecoverable.

