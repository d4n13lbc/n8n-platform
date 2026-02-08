# n8n Deployment on Raspberry Pi

This project provides a complete setup for running n8n with PostgreSQL, Redis, and a Worker using Docker Compose. It is configured to be "production-ready" from the first start, including community nodes and Cloudflare Tunnel integration.

## Installation Flow

### 1. Host Preparation (Docker & Cloudflare)

Run these commands on your Raspberry Pi to install the necessary tools:

```bash
# 1. Install Docker & add user to group
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh ./get-docker.sh
sudo usermod -aG docker $USER
newgrp docker

# 2. Install Docker Compose (ARM64 binary)
DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
mkdir -p $DOCKER_CONFIG/cli-plugins
curl -SL https://github.com/docker/compose/releases/download/v2.32.1/docker-compose-linux-aarch64 -o $DOCKER_CONFIG/cli-plugins/docker-compose
chmod +x $DOCKER_CONFIG/cli-plugins/docker-compose

# 3. Install cloudflared
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-public-v2.gpg | sudo tee /usr/share/keyrings/cloudflare-public-v2.gpg >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-public-v2.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt-get update && sudo apt-get install cloudflared
```

### 2. Configure Environment

Before starting, edit the `.env` file. This ensures n8n starts with the correct database credentials and community nodes already installed.

```bash
# Edit .env and set your passwords
# Ensure N8N_COMMUNITY_NODES_TO_INSTALL is set to the nodes you need
# Provide your CLOUDFLARE_TUNNEL_TOKEN
```

**Current `.env` configuration:**

- **Database:** PostgreSQL 16
- **Community Nodes:** `@devlikeapro/n8n-nodes-chatwoot`
- **Cloudflare:** Token stored as `CLOUDFLARE_TUNNEL_TOKEN`

### 3. Start Cloudflare Tunnel

Configure the tunnel to point `n8n.d4n13lbc.com` to `http://localhost:5678` in the Cloudflare dashboard. Then, use the token from your `.env` to install the service:

```bash
# Load the token from .env
export $(grep CLOUDFLARE_TUNNEL_TOKEN .env | xargs)

# Install the service using the environment variable
sudo cloudflared service install $CLOUDFLARE_TUNNEL_TOKEN
```

### 4. Deploy n8n Stack

Launch all services at once. No restarts required for initial configuration.

```bash
docker compose up -d
```

---

## Access & Maintenance

### Access

- **Remote:** [https://n8n.d4n13lbc.com/](https://n8n.d4n13lbc.com/)
- **Local:** `http://<PI_IP_ADDRESS>:5678`

### Useful Commands

- **Check Status:** `docker compose ps`
- **View Logs:** `docker compose logs -f`
- **Stop All:** `docker compose stop`
- **Wipe Data (Carefully):** `docker compose down -v`

---

## References

- [n8n Hosting Examples](https://github.com/n8n-io/n8n-hosting/tree/main)
- [n8n Chatwoot Community Node](https://github.com/devlikeapro/n8n-nodes-chatwoot)
- [Cloudflare Tunnel Guide](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [YouTube Tutorial](https://www.youtube.com/watch?v=8PyS6YW30R8)
