# Wrexer Cloud — Complete User Guide & Platform Handbook

> **Wrexer Cloud** ([https://wrexer.com](https://wrexer.com)) is a unified developer cloud control plane where you can run **Docker apps (deploy straight from Git, GitHub Actions Deploy Webhooks, or custom images)**, **hardware-isolated Kata MicroVM pods**, **private NVMe Managed Databases & S3 (PostgreSQL 16, MySQL 8.4, SQLite/libSQL, MinIO S3)**, **persistent Firecracker Linux MicroVMs**, and **managed Kubernetes clusters (vCluster & Firecracker K3s)** — with an **official Terraform provider (`wrexer/wrexer`)**, **official `wrexer` CLI + built-in MCP server**, **Ask Wrexer** docs assistant, single prepaid INR/USD wallet, **minute-level billing**, and **₹0/hr compute when paused**.

**Support:** `founder@wrexer.com` · In-console tickets at `/support` · Status endpoint: `/api/status`

---

## Table of Contents

1. [Quick Start & Concepts](#1-quick-start--concepts)
2. [Apps & Prebuilt Templates Guide](#2-apps--prebuilt-templates-guide)
3. [Connecting Services Together (App ↔ DB ↔ Redis ↔ App)](#3-connecting-services-together)
4. [Git Push CI/CD & GitHub Actions Webhooks](#4-git-push-cicd--github-actions-webhooks)
5. [Managed Databases & S3 Guide (PostgreSQL, MySQL, SQLite, MinIO)](#5-managed-databases--s3-guide)
6. [Managed Kubernetes Clusters (vCluster & Firecracker K3s)](#6-managed-kubernetes-clusters)
7. [Linux MicroVMs (Firecracker KVM, SSH, LVM Disks & Snapshots)](#7-linux-microvms)
8. [Domains, Free Aliases & Custom Domain HTTPS](#8-domains-free-aliases--custom-domain-https)
9. [Billing, Wallet Reserve Holds, Custom Top-Ups & Invoices](#9-billing-wallet-reserve-holds-custom-top-ups--invoices)
10. [Account Settings, API Keys, Registries, GitHub & Security](#10-account-settings-api-keys-registries-github--security)
11. [Official `wrexer` CLI, `wrexer init` & Built-In MCP Server](#11-official-wrexer-cli-wrexer-init--built-in-mcp-server)
12. [Official Terraform Provider (`wrexer/wrexer`)](#12-official-terraform-provider-wrexerwrexer)
13. [Complete Prebuilt Catalog Reference](#13-complete-prebuilt-catalog-reference)
14. [Pricing Table](#14-pricing-table)
15. [Troubleshooting FAQ (Solve Common Issues Fast)](#15-troubleshooting-faq)

---

## 1. Quick Start & Concepts

### Signing In
1. Go to [https://wrexer.com](https://wrexer.com).
2. Sign in with **Google**, **GitHub**, or click **Try Guest Preview** (read-only tour of the entire console without spending credits).
3. On your first real sign-in, Wrexer automatically creates:
   - Your isolated private network namespace.
   - Strict network isolation rules so databases and internal apps stay private to your account.
   - Resource quotas and a default wallet (start with the **Free Tiny App** at ₹0/hr, or add credits starting at ₹50).

### Navigating the Console
- **Sidebar (`Project`):**
  - `Overview` (`/dashboard`) — Unified view of every app, database, cluster, MicroVM, and active burn/hr.
  - `Apps` (`/apps`) — Prebuilt 17-stack catalog, custom Docker apps, Git CI, scaling, and shells.
  - `Databases` (`/databases`) — Private Kata-isolated PostgreSQL 16, MySQL 8.4, SQLite (libSQL), and MinIO S3 instances.
  - `Kubernetes` (`/clusters`) — vCluster (`runc`/`Kata`) and Firecracker K3s multi-node clusters.
  - `Linux MicroVMs` (`/vms`) — Persistent Ubuntu 24.04/22.04 Firecracker KVM machines, `/mnt/data` volumes, and snapshots.
- **Global Search (`⌘K` / `Ctrl+K`):** Jump instantly to any page, app, database, MicroVM, cluster, or verified domain.
- **Currency Switcher:** Toggle live display between **₹ INR** and **$ USD** (`$1 = ₹85`). Your choice persists across sessions in `/settings`.
- **Notifications Bell:** Receive real-time build completions, DB clone notifications, and low-balance warnings.
- **Activity Log (`/activity`):** Complete audit trail of deployments, restarts, rollbacks, DB operations, scaling, and security events.
- **Ask Wrexer (Bottom-Right Button):** Built-in docs and read-only workspace assistant. Ask anything about deploying apps, linking databases, CI/CD, DNS, or your current resources (never accesses passwords, tokens, or SSH keys). Rate limit: `25 req/hr` for signed-in users, `6 req/hr` for Guest Preview.

### Core Isolation Rule (Why Everything Works Cleanly)
Every account runs inside its own isolated private namespace:
- **Internal DNS** lets any App talk directly to another App or PostgreSQL database **over the private cluster network** with zero internet exposure.
- **Public HTTPS Ingress** routes traffic through Traefik to your App's `container_port` (or your MicroVM's `http_port`) automatically.
- **Managed Databases (Postgres, MySQL, SQLite, MinIO S3)** never expose database ports (`5432`, `3306`, `8080`, `9000`) to the public internet — only your apps inside your namespace can connect.

---

## 2. Apps & Prebuilt Templates Guide

### Option A: Deploy a One-Click Prebuilt Stack
1. Open **Apps** → click **Deploy App**.
2. Stay on **Prebuilt Catalog**, filter by category or search (e.g. `n8n`, `redis`, `pocketbase`, `meilisearch`, `vaultwarden`, `adminer`, `grafana`).
3. Click a template card. Image name, default port, startup args, and required env keys pre-fill automatically.
4. Fill in any required environment variables (marked clearly — e.g. `MEILI_MASTER_KEY`, `RABBITMQ_DEFAULT_PASS`).
5. Pick a plan (**Tiny Free** for eligible lightweight images like Nginx, Caddy, Whoami, PocketBase, Vaultwarden) and click **Deploy**.

### Option B: Deploy Any Custom Docker Image
1. Open **Apps** → **Deploy App** → **Custom Docker**.
2. Fill in:
   - **App Name:** Unique lowercase label (e.g. `my-api`).
   - **Docker Image:** Full image path (e.g. `nginx:alpine`, `node:20-alpine`, `ghcr.io/your-org/app:v1`, or your private Docker Hub/GHCR image after saving registry creds in **Settings → Registries**).
   - **Container Port:** The exact TCP port your server listens on inside the container (e.g. `3000` for Node/Next.js, `8000` for FastAPI/Django, `8080` for Go/Java, `80` for Nginx). **Your server MUST bind to `0.0.0.0`, NOT `127.0.0.1`!**
   - **Command / Args (Optional):** Override container entrypoint/args if needed (e.g. `["redis-server", "--save", "60", "1"]`).
   - **Environment Variables:** Add key/value rows or click **Bulk Paste `.env`** to paste an entire `.env` file at once.
   - **Plan & Runtime:** Choose standard `runc` (cheapest, fastest) or **Kata MicroVM** (dedicated VM kernel per pod for untrusted or security-sensitive workloads).
   - **Replicas:** Start with `1` (scale up or enable HPA anytime).

### Option C: Deploy Directly from Git (Zero Dummy Container)
1. Open **Apps** → **Deploy App** → **Deploy from Git**.
2. Choose your CI mode:
   - **GitHub Actions Deploy Webhook (Recommended):** Works even on the **Free Tiny** tier with zero server build load and no build queue.
   - **Build on Wrexer (Kaniko):** Wrexer builds your `Dockerfile` inside your namespace (paid plans `Small+`, queued fairly per user & cluster).
3. Enter your app name, port, optional free `*.wrexer.com` alias, and compute tier.
4. Click create — the app starts in **`awaiting_deploy`** / **`building`** at **₹0/hr** (compute billing only starts once your first image deploys!).
   - In GitHub Actions mode, copy the one-time **`WREXER_WEBHOOK_SECRET`** and ready-to-paste **`.github/workflows/deploy.yml`**.

### Reading Your App Row
Every App row displays 3 crisp lines:
1. **Name & Badges:** Click the name to open the slide-over **Inspect** drawer; check `Running`/`Stopped`, `Kata`, and `HPA` pills.
2. **Image, Specs & Internal DNS:** Shows full Docker image, replica count, plan, port, and a **copy button** for the internal ClusterIP / DNS (`app-<id>.<namespace>.svc.cluster.local:<port>`).
3. **Full Public URL Row (always below):** Shows the complete `https://...wrexer.com` default URL (never truncated), plus any attached free alias and verified custom domains.

### App Actions & Manage Modal (6 Tabs)
- **Start / Stop:** Stops container pods (`₹0/hr` compute billing) while preserving your URL, custom domains, env vars, and Git config. *Note: ephemeral container filesystem resets on stop/restart.*
- **Restart:** Triggers a zero-downtime rolling restart.
- **Shell:** Opens an interactive browser `xterm.js` terminal inside the running container.
- **Inspect Drawer:** Live container logs (filterable, auto-refreshing), env var editor, command/port editor, free alias manager, and settings.
- **Manage Modal:**
  1. **Scale & HPA:** Resize CPU/RAM plan or configure **Horizontal Pod Autoscaling** (min/max replicas + CPU utilization target %).
  2. **Git Deploy:** Switch between **GitHub Actions (Recommended)** and **Build on Wrexer (Kaniko)**, copy/rotate webhook secrets, copy `.github/workflows/deploy.yml`, trigger builds, or inspect/cancel queued & active builds (details in [Section 4](#4-git-push-cicd--github-actions-webhooks)).
  3. **Revisions:** View past image/plan/replica deployments and trigger a **1-click rollback**.
  4. **Link DB:** Select any managed **PostgreSQL 16**, **MySQL 8.4**, **SQLite (libSQL)**, or **MinIO S3** instance to automatically inject `DATABASE_URL` (or `S3_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` for MinIO) into the app and redeploy.
  5. **Events:** Live Kubernetes pod phase, restart counter, crash reason (`OOMKilled`, `CrashLoopBackOff`, `ImagePullBackOff`), and warning events.
  6. **Metrics:** 24-hour CPU (`m`) and RAM (`Mi`) sparkline charts.

> **Important Ephemeral Storage Note:** Regular Apps do **not** attach persistent PVCs yet. Store durable data in **Managed PostgreSQL 16, MySQL 8.4, SQLite (libSQL), or MinIO S3**, or deploy stateful self-hosted tools on a **Linux MicroVM** (which has persistent LVM root + movable `/mnt/data` volumes).

---

## 3. Connecting Services Together

Because every resource inside your account shares your private namespace, connecting them is fast, isolated inside the cluster mesh, and never crosses the public internet.

### A. App → Managed Databases & MinIO S3 (Recommended: 1-Click)
1. Provision a PostgreSQL, MySQL, SQLite (libSQL), or MinIO S3 instance in **Databases**.
2. Open **Apps** → click **Manage** on your app → go to **Link DB**.
3. Pick your instance and click **Link Database**.
4. Wrexer automatically sets `DATABASE_URL` (or `S3_ENDPOINT`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` for MinIO) inside your app's environment and rolls out the update.

### B. App → Managed PostgreSQL 16 (Manual)
1. On **Databases**, click **Copy URI** to copy:
   ```text
   postgresql://<db_user>:<db_password>@db-<shortId>.user-<userId>.svc.cluster.local:5432/<db_name>
   ```
2. Paste it into your app's env vars as `DATABASE_URL` (via **Inspect → Variables**).
3. Connection examples inside your app:
   - **Node.js (`pg`):**
     ```js
     import pg from 'pg';
     const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
     ```
   - **Prisma (`schema.prisma`):**
     ```prisma
     datasource db {
       provider = "postgresql"
       url      = env("DATABASE_URL")
     }
     ```
   - **Python (`psycopg` / SQLAlchemy):**
     ```python
     import os, psycopg
     conn = psycopg.connect(os.environ["DATABASE_URL"])
     ```
   - *SSL Note:* Internal cluster connections do not require `?sslmode=require`; if your ORM forces TLS, pass `?sslmode=disable`.

### C. App → App (Microservice to Microservice / API → Worker)
1. On the target app row in **Apps**, click the **copy icon** beside its internal IP to copy its Kubernetes DNS:
   ```text
   app-<shortId>.user-<userId>.svc.cluster.local:<internalPort>
   ```
2. Call it directly over HTTP/TCP from any other app in your namespace (e.g. `http://app-81ec392f.user-xxxx.svc.cluster.local:8080/health`).

### D. App → Redis 7 (Prebuilt Cache)
1. Deploy **Redis 7** from the Prebuilt Catalog (`port: 6379`).
2. Copy its internal DNS (`app-<shortId>.user-<userId>.svc.cluster.local:6379`).
3. Set `REDIS_URL=redis://app-<shortId>.user-<userId>.svc.cluster.local:6379` in your backend app.

### E. App → RabbitMQ (AMQP)
1. Deploy **RabbitMQ** from the Prebuilt Catalog.
2. Public HTTPS URL opens the **Management Web UI** (port `15672`).
3. Your apps connect over **private AMQP port `5672`** using the internal DNS host:
   ```text
   amqp://<RABBITMQ_DEFAULT_USER>:<RABBITMQ_DEFAULT_PASS>@app-<shortId>.user-<userId>.svc.cluster.local:5672
   ```

### F. App → Managed MinIO S3 / SQLite / MySQL
- **MySQL 8.4:** Connect on port `3306` (`mysql://user:pass@db-<shortId>.user-<userId>.svc.cluster.local:3306/<db>`).
- **SQLite (libSQL):** Connect via HTTP/libSQL on port `8080` (`http://db-<shortId>.user-<userId>.svc.cluster.local:8080`).
- **Managed MinIO S3 (in Databases):** Your apps talk to the **S3 API on port `9000`** internally over NVMe-backed persistent storage:
  ```text
  S3_ENDPOINT=http://db-<shortId>.user-<userId>.svc.cluster.local:9000
  ```
  *(Click **Copy Endpoint** on the MinIO S3 row in **Databases** for the exact host and credentials.)*

---

## 4. Git Push CI/CD & GitHub Actions Webhooks

Wrexer supports **two** CI/CD workflows—you can create an app straight from Git (`Deploy App → Deploy from Git`) or attach CI/CD to any existing app (`Manage → Git Deploy`):

### Mode A: GitHub Actions Deploy Webhook (Recommended · Zero Build Load)
GitHub's free runners build and push your Docker image (to GHCR or Docker Hub), then send an HMAC-signed `POST` to Wrexer's deploy webhook. Wrexer simply pulls the new image and rolls it out — **₹0/hr while waiting**, **Free Tiny tier supported**, and **zero queue wait**.

1. Create an app via **Apps → Deploy App → Deploy from Git → GitHub Actions Deploy Webhook** (or open **Manage → Git Deploy → GitHub Actions** on an existing app and click **Generate Secret**).
2. Add the shown secret to your GitHub repo (**Settings → Secrets and variables → Actions**) as `WREXER_WEBHOOK_SECRET`.
   *(If pushing private images, also add your registry pull credentials once in **Settings → Registries** on Wrexer.)*
3. Commit the ready-to-copy `.github/workflows/deploy.yml` file to your repository.
4. Every `git push` builds on GitHub, signs the payload with `X-Wrexer-Signature`, and rolls out automatically on Wrexer!

### Mode B: Build on Wrexer (Managed Kaniko)
Wrexer clones your repository inside a build pod, builds your `Dockerfile`, pushes an immutable `:sha-<7>` tag (plus `:latest`) to your registry, rolls out your app, saves a rollback revision, and notifies you.

> **Limits & Prerequisites:** Free Tiny apps (`p-tiny`) cannot run Kaniko builds (`402` — use Mode A instead). To keep shared worker nodes fast for everyone, Kaniko builds are capped at **1 active build per account** (**2 cluster-wide**) with a **FIFO queue (up to 3 queued builds per account)**.

#### Step 1: Save a Container Registry (One-Time)
1. Open **Settings → Registries**.
2. Add your registry credentials:
   - **Docker Hub:** host `docker.io` (or `https://index.docker.io/v1/`), username + Personal Access Token (Read & Write scope).
   - **GitHub Container Registry (GHCR):** host `ghcr.io`, GitHub username + PAT (`write:packages`, `read:packages`).
   - **GitLab Container Registry:** host `registry.gitlab.com`, username + Deploy Token / PAT (`write_registry`).
   - **Custom Registry:** any HTTPS Docker v2 registry host.

### Step 2: Connect GitHub (For Private Repos)
- **Option 1 (OAuth):** Open **Settings → GitHub** → click **Connect GitHub** to authorize `repo` scope and browse all your public & private repositories directly inside the dropdown.
- **Option 2 (Personal Access Token):** Save a GitHub PAT (`repo` read access) in **Settings → GitHub**, **or** enter a **per-app Git Token** directly inside the app's **Manage → Git Deploy** tab.
  - Tokens are injected exclusively as secure secret environment variables — never passed on CLI arguments or printed in logs.

### Step 3: Link Repo & Push-to-Deploy Webhook
1. Open **Apps** → click **Manage** on your app → **Git Deploy** tab.
2. Pick a repository from the dropdown (or paste `https://github.com/owner/repo.git`).
3. Toggle **Private repository** if it is private.
4. Enter:
   - **Branch:** e.g. `main`
   - **Dockerfile Path:** e.g. `Dockerfile` (or `apps/api/Dockerfile`)
   - **Target Registry:** select your saved registry
   - **Target Image:** e.g. `ghcr.io/yourname/my-api` (no tag needed; Wrexer appends `:sha-<7>` & `:latest`)
5. Click **Save Git Config**.
6. Copy the generated **Webhook URL** and **Webhook Secret**:
   - On GitHub: Repo → **Settings → Webhooks → Add webhook**
   - Payload URL: paste Wrexer Webhook URL
   - Content type: **`application/json`**
   - Secret: paste Wrexer Webhook Secret
   - Events: **Just the `push` event**
7. Click **Trigger Build** (or `git push origin main`). Watch live auto-polling logs, view build history, or click **Cancel** if a build stalls.

### Minimal Dockerfile Examples
**Node.js (Express / Fastify):**
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
ENV PORT=3000
EXPOSE 3000
CMD ["node", "server.js"]
```
**Python (FastAPI):**
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 5. Managed Databases & S3 Guide

Every managed database and object store runs inside a **Kata MicroVM-isolated** pod backed by a persistent NVMe PVC.

### Provisioning
1. Go to **Databases** → **New Database**.
2. Pick your engine:
   - **PostgreSQL 16** (`2Gi` / `5Gi` / `10Gi` NVMe · port `5432`)
   - **MySQL 8.4** (`2Gi` / `5Gi` / `10Gi` NVMe · port `3306`)
   - **SQLite (libSQL)** (`1Gi` / `3Gi` / `10Gi` NVMe · port `8080`)
   - **MinIO S3** (`5Gi` / `10Gi` / `25Gi` NVMe · S3 API `9000` / Console `9001`)
3. Name it (e.g. `prod-pg`) and pick a tier (`Small`, `Medium`, `Large`).
4. Once status is `Running`, click **Copy URI** / **Copy URL** / **Copy Endpoint** for instant internal cluster DNS (`db-<shortId>.user-<userId>.svc.cluster.local`).

### Inspecting Tables & Buckets Visually (No Public Port Needed!)
Because managed databases and MinIO S3 are private inside your namespace, you have three clean ways to browse data:
1. **Built-in Web DB Shell:** Click **Shell** on the database row and run:
   ```bash
   # PostgreSQL 16
   psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"

   # MySQL 8.4
   mysql -u "$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"
   ```
   *(For **MinIO S3**, port `9000` is the S3 API and port `9001` is the Web Console — both stay private inside your namespace; connect from your apps or use `mc` in Shell.)*
2. **Deploy Adminer (lightweight) or pgAdmin** from the **Prebuilt Catalog**:
   - In **Adminer**, choose **System:** `PostgreSQL` or `MySQL`, **Server:** `db-<shortId>.user-<userId>.svc.cluster.local`, and paste credentials from your **Inspect** drawer or Copy URI.
   - Delete the public Adminer/pgAdmin app when finished for security!
3. **One-Click SQL Dump Download:** Click **Backup** on any running Postgres or MySQL database to download a `.sql` dump directly to your laptop.

### Snapshots, Restore, Clone & Resize (**Manage** Modal)
- **Take Snapshot:** Creates an instant compressed snapshot inside Wrexer (automated daily backups also retain the last 7 snapshots).
- **Upload `.sql` Restore:** Upload any plain `.sql` dump (up to **10 MiB**; unsafe `psql` meta-commands are blocked automatically for security).
- **Clone Database:** Spin up a brand-new database (fresh or pre-seeded from any snapshot) for staging or testing migrations safely.
- **Resize Tier:** Upgrade/change CPU & RAM (`db-small` → `db-medium` → `db-large`) while preserving your NVMe volume intact.
- **Stop / Start:** Stopping cuts compute billing to ₹0/hr while keeping your NVMe disk intact (`₹0.03/GiB/hr` disk rate continues while the PVC exists).

---

## 6. Managed Kubernetes Clusters

Wrexer offers two Kubernetes tiers under **Kubernetes** (`/clusters`):

| Tier | Architecture | Best For | Key Features |
|---|---|---|---|
| **Tier 1: vCluster** (`runc` or `Kata`) | Virtual control plane in an isolated namespace | Fast dev/staging K8s, Helm charts, CI testing | Boots in ~20s, downloadable `kubeconfig`, Web `kubectl`, resize, optional Kata pod isolation |
| **Tier 2: Firecracker K3s** (`1` or `2+` nodes) | Dedicated Ubuntu KVM MicroVMs running real K3s | Production K8s learning, full node access, DaemonSets/CNI | Root SSH per node, **Add / Remove Worker Nodes** (hourly price updates dynamically!), `kubeconfig`, Web SSH & node logs |

### Connecting Locally with `kubectl`
1. Wait until the cluster badge reads **Running**.
2. Click **Kubeconfig** and save the file as `~/wrexer-k8s.yaml`.
3. Run locally:
   ```bash
   export KUBECONFIG=~/wrexer-k8s.yaml
   kubectl get nodes
   kubectl get pods -A
   ```
4. No local `kubectl`? Click **Shell** on the cluster row to launch the browser terminal directly.

### Scaling Firecracker K3s Worker Nodes
- Click **Add Node** to provision an extra Firecracker K3s worker VM automatically joined to your cluster control plane.
- Click **Remove Node** on any worker node to drain/delete it and **automatically reduce** your hourly billing rate & refund unused reserve.

### Pod Resource Quota Tip (`vCluster`)
In Tier 1 **vCluster** (`runc` & `Kata`), namespace `ResourceQuota` enforces CPU/memory requests & limits — always specify `resources.requests` and `resources.limits` in your Pod/Deployment YAML (otherwise Kubernetes rejects creation with `must specify limits/requests`). Tier 2 **Firecracker K3s** gives you full dedicated VM nodes with no shared host namespace quota.

---

## 7. Linux MicroVMs

Full **Ubuntu 24.04 LTS** or **22.04 LTS** Firecracker KVM instances running an independent Linux kernel with passwordless `sudo` and persistent LVM thin-pool storage.

### Launching a MicroVM
1. Open **Linux MicroVMs** → **Launch MicroVM**.
2. Enter a lowercase name (2–24 chars, hyphens ok).
3. Choose **Ubuntu 24.04 LTS**, **Ubuntu 22.04 LTS**, or boot directly from a saved **Snapshot**.
4. Pick **Persistent Root Disk size** (`5`, `10`, `20`, or `40 GiB` — billed at `₹0.03/GiB/hr`, retained when stopped).
5. Choose compute tier: **Micro** (`1 vCPU / 1Gi`), **Small** (`2 vCPU / 2Gi`), or **Medium** (`2 vCPU / 4Gi`).
6. *(Optional)* Expand **Advanced options**:
   - **Ingress Target Port** (default `80`; change anytime later on the VM card).
   - **Insert saved SSH key** from **Settings → SSH Keys** or paste an `ssh-ed25519` public key.
7. Click **Launch MicroVM**. Firecracker boots in ~2 seconds; cloud-init configures SSH in ~20 seconds (`Cloud-Init Booting` → `SSH Ready`).

### Connecting via SSH
**Option 1 — Browser Web SSH:** Click **Shell** on the VM card (works immediately once `SSH Ready`).

**Option 2 — Local Terminal (macOS / Linux / Windows PowerShell):**
1. Click **SSH Key** → **Download `.pem`** (or use your own saved ed25519 key if you inserted it on launch).
2. Copy the **Public SSH** command displayed on the VM card:
   ```bash
   chmod 400 myvm-12345678.pem
   ssh -i myvm-12345678.pem -p <sshNodePort> ubuntu@<vmSshHost>
   ```
3. You have full `sudo` privileges (`sudo apt update`, install Docker, Nginx, PM2, systemd services, etc.).

### Exposing a Web App Running Inside Your MicroVM
1. Start your web server inside the VM bound to **`0.0.0.0:<port>`** (e.g. `3000`, `8080`, or `80`).
2. On the VM card, set **Port** to `<port>` and click **Apply**.
3. Open `https://vm-<name>-<id>.wrexer.com` (or attach a free alias / custom domain!). Traefik automatically terminates HTTPS and forwards traffic to your VM port.

### Using Movable Persistent Data Volumes (`/mnt/data`)
1. Under **Persistent Data Volumes**, click **New Disk** (`1–40 GiB`).
2. **Stop** the target MicroVM (disks must be attached/detached safely while stopped).
3. Select the VM and click **Attach**.
4. **Start** the MicroVM — Wrexer automatically mounts the volume at **`/mnt/data`** (subsequent disks mount at `/mnt/data2`, `/mnt/data3`, etc.).
5. Verify inside SSH:
   ```bash
   df -h /mnt/data
   ls -la /mnt/data
   ```
6. Before detaching or moving the disk to a new VM, flush writes (`sync`), run `sudo umount /mnt/data`, stop the VM, then click **Detach**.

### Instant CoW Snapshots (Custom Images)
1. Click **Snapshot** on any MicroVM card.
2. Give it a name (e.g. `ubuntu-docker-ready`).
3. To clone or restore later, click **Launch VM** right beside the snapshot — a fresh MicroVM boots with all installed packages, configs, and files intact.

### Power Controls
- **Stop:** Cuts compute billing to ₹0/hr while retaining the LVM root disk (`₹0.03/GiB/hr`).
- **Start:** Reboots cleanly with all data intact.
- **Reboot:** Sends `sync && sudo reboot` over SSH (~15s reconnect).

---

## 8. Domains, Free Aliases & Custom Domain HTTPS

Every App and MicroVM supports **up to 2 URLs**:
- Default `*.wrexer.com` URL (always included, free) **+** either **1 Free `*.wrexer.com` Alias** OR **1 Custom Domain**.

### Attaching a Free `*.wrexer.com` Alias
1. Go to **Domains & Aliases** (`/domains`).
2. Scroll to **Free `*.wrexer.com` Aliases**.
3. Choose an App or MicroVM, enter your slug (e.g. `my-brand`), and click **Attach Free Slug**.
4. Release anytime to free the slug or swap it to another workload.

### Connecting Your Own Custom Domain (Automatic Let's Encrypt HTTPS)
1. Go to **Domains & Aliases** → enter `app.yourdomain.com` → **Add Custom Domain**.
2. Add the two DNS records shown on the card at your registrar (GoDaddy, Namecheap, Cloudflare, Route53, etc.):
   - **`A` Record:** Host `app.yourdomain.com` → **the IP address displayed on your domain card**.
   - **`TXT` Record:** Host `_wrexer-verify.app.yourdomain.com` → verification token shown on card.
   - *Cloudflare tip:* Start with **DNS Only (grey cloud)** so DNS verification and Let's Encrypt HTTP-01 certificate issuance succeed immediately.
3. Click **Verify DNS** (DNS changes usually propagate in 1–5 minutes).
4. Once `Verified`, choose your App or MicroVM from the dropdown to route traffic.
5. **cert-manager** automatically provisions a trusted **Let's Encrypt TLS certificate** within ~30–90 seconds.

---

## 9. Billing, Wallet Reserve Holds, Custom Top-Ups & Invoices

### How Prepaid Hourly Billing Works (No Surprise Bills)
1. **Top up credits:** Go to **Billing & Usage** (`/billing`). Choose presets (**₹50, ₹100, ₹200, ₹500**) or click **Custom Amount** to enter any whole INR value from **₹1,000 to ₹20,000**.
2. **Checkout:** Pay securely via **Cashfree (INR)** using UPI, Debit/Credit Cards, or NetBanking for instant wallet credit.
3. **1-Hour Reserve Hold:** When you launch/start a resource, Wrexer temporarily moves 1 hour of its cost from **Available** → **Reserved** (`Start Reserve Hold`).
4. **10-Second Settlement Ticks:** As workloads run, usage burns continuously in integer paise.
5. **Stop / Delete Refund:** When you stop or delete a resource, Wrexer posts a **Usage Receipt (`pod_burn_receipt`)** for the exact seconds it ran and **immediately refunds any unused reserve** back to your Available balance!
6. **Zero-Balance Protection:** If your wallet hits ₹0, running workloads pause automatically with a **3-day grace period** on persistent disks before deletion — topping up resumes grace-period databases automatically.

### Reading the Split Ledger
- **Top-ups & Usage Receipts (left scrollable box):** Clean record of verified wallet top-ups, settled runtime receipts, and aliases — click **Receipt** on any row to print or save a PDF invoice.
- **Reserves & Refunds (right scrollable box):** Audit log of temporary 1-hour reserve holds and automatic unused refunds when resources stop.
- **Wallet Runway & Monthly Forecast:** Shows projected monthly cost (`×730 hrs`), estimated days/hours until wallet exhaustion, and a collapsible per-resource breakdown.
- **Export CSV:** Download up to 1,000 transactions (`wrexer_transactions_YYYY-MM-DD.csv`).

### Adding Company Name & GSTIN to Invoices
Go to **Settings → Billing & GSTIN**, fill in your legal name, company name, billing address, and **GSTIN**, then click Save. Every receipt modal you open afterward prints those exact details via **Print / PDF**.

---

## 10. Account Settings, API Keys, Registries, GitHub & Security

Open **Settings** (`/settings`, 8 tabs):
1. **Profile:** Email, linked OAuth providers (Google / GitHub), namespace ID, and synced INR/USD display currency.
2. **API Keys:** Create up to **10 named API keys** with independent revocation and `last_used_at` tracking. Shown once at creation. Use with the **`wrexer` CLI**, MCP server, scripts, or direct API calls:
   ```bash
   curl -H "Authorization: Bearer <your-api-key>" https://wrexer.com/api/apps
   ```
3. **Registries:** Save multiple private Docker registry logins (`ghcr.io`, `docker.io`, `registry.gitlab.com`). Credentials sync automatically into your namespace for private image pulls and Kaniko builds.
4. **GitHub:** Link GitHub via OAuth (`repo` scope) or save a Personal Access Token for private Kaniko builds and the repo dropdown picker.
5. **SSH Keys:** Save your local `ed25519` public keys once (fingerprint verified) and insert them with 1 click when launching Linux MicroVMs.
6. **Billing & GSTIN:** Legal name, company, address, and GSTIN for receipts.
7. **Alerts:** Configure low-balance warning threshold and email event toggles.
8. **Security:**
   - **Log out all devices:** Immediately invalidates every active session across all browsers and devices.
   - **Delete account:** Permanently deletes account & resources (requires typing `DELETE`).

### Quick Cheat Sheet: When Do I Need API Keys, Registries, or GitHub?

| Setting Tab | You NEED it when… | You do NOT need it when… |
|---|---|---|
| **API Keys** | Using the `wrexer` CLI, `wrexer mcp`, scripts, or CI calling Wrexer's REST API. | Using the web console, or using **GitHub Actions Deploy Webhook** (uses `WREXER_WEBHOOK_SECRET`). |
| **Registries** | Pulling a **private** image, OR running **Wrexer Kaniko builds** (Kaniko pushes to your registry). | Pulling **public** Docker Hub / GHCR images or public GHCR packages from GitHub Actions. |
| **GitHub** | Running **Wrexer Kaniko** on a **private** repo, OR wanting the repo picker dropdown. | Using **GitHub Actions Deploy Webhook** (GitHub Actions already accesses your private repo directly). |

---

## 11. Official `wrexer` CLI, `wrexer init` & Built-In MCP Server

Manage your entire Wrexer account from your terminal, CI scripts, or AI coding agents (**Antigravity**, **Claude Code**, **Cursor**, **Codex**) using one lightweight npm package with zero external dependencies (Node.js 18.17+).

### Install & Authenticate
```bash
# Install globally (or run with `npx wrexer ...`)
npm install -g wrexer

# Sign in with an API key from Settings → API Keys (saved to ~/.wrexer/config.json, mode 0600)
wrexer login

# Or use an environment variable (best for CI & scripts)
export WREXER_API_KEY="wx_..."
```

### Everyday Commands
Add **`--json`** to any command for clean machine-readable output. Destructive commands require **`--yes`**.

```bash
# Account, status & billing
wrexer whoami
wrexer status
wrexer billing balance
wrexer billing plans
wrexer billing forecast
wrexer billing transactions

# Apps (Prebuilt / Custom / Direct from Git)
wrexer apps list
wrexer apps get <app>
wrexer apps create --name web --image nginx:alpine --port 80 --plan p-small --env NODE_ENV=production
wrexer apps from-git --name my-api --port 3000 --mode external --plan p-tiny --json
wrexer apps update <app> --image user/app:v2 --env KEY=VAL
wrexer apps start|stop|restart <app>
wrexer apps resize <app> --plan p-basic
wrexer apps autoscale <app> --min 1 --max 3 --cpu 70
wrexer apps logs <app>
wrexer apps events <app>
wrexer apps deployments <app>
wrexer apps rollback <app> <deploymentId>
wrexer apps link-db <app> <db>
wrexer apps git-status <app>
wrexer apps git-deploy <app>
wrexer apps builds <app>
wrexer apps cancel-build <app> <buildId>
wrexer apps alias <app> <slug>
wrexer apps wait <app>
wrexer apps delete <app> --yes

# Databases & S3 (postgres | mysql | sqlite | minio)
wrexer db list
wrexer db create --name prod-pg --engine postgres
wrexer db creds <db>
wrexer db start|stop <db>
wrexer db resize <db> --plan db-medium
wrexer db clone <db> --name staging-pg
wrexer db snapshot <db>
wrexer db backups <db>
wrexer db restore <db> <backupId>
wrexer db restore <db> --file dump.sql
wrexer db logs <db>
wrexer db events <db>
wrexer db delete <db> --yes

# Linux MicroVMs, Volumes & Snapshots
wrexer vms list
wrexer vms create --name dev-vm --plan vm-micro --os ubuntu-24.04 --disk 10
wrexer vms start|stop|reboot <vm>
wrexer vms port <vm> 3000
wrexer vms ssh-key <vm> --out dev-vm.pem
wrexer vms snapshot <vm> --name clean-base
wrexer vms volumes
wrexer vms snapshots
wrexer vms delete <vm> --yes

# Managed Kubernetes Clusters
wrexer clusters list
wrexer clusters create --name k8s-dev --plan vc-starter
wrexer clusters kubeconfig <cluster> --out kubeconfig.yaml
wrexer clusters logs <cluster> --pod <pod> --ns <ns>
wrexer clusters add-node <cluster>
wrexer clusters remove-node <cluster> <suffix> --yes
wrexer clusters resize <cluster> --plan vc-pro
wrexer clusters delete <cluster> --yes

# Custom Domains & Built-in Docs Bot
wrexer domains list
wrexer domains add app.example.com
wrexer domains verify app.example.com
wrexer domains assign app.example.com <app>
wrexer domains unassign app.example.com
wrexer domains delete app.example.com --yes
wrexer ask "how do I connect an app to postgres?"
```

### Using `wrexer` with AI Coding Agents (`wrexer init` + `wrexer mcp`)

**1. Project Setup (`wrexer init`)**
Inside any project folder:
```bash
wrexer init
# optional flags: --claude-md or --agents-md
```
This links the directory (`.wrexer.json`) and installs `.agents/skills/wrexer/SKILL.md` so Antigravity, Claude Code, Codex, and Cursor automatically understand exact `wrexer` commands, `--json` output, `0.0.0.0` binding, internal DB DNS (`?sslmode=disable`), and confirmation rules.

**2. Built-In MCP Server (`wrexer mcp`)**
No extra package needed — `wrexer mcp` runs a stdio MCP server exposing typed tools for apps, Git deploy, logs, events, databases, MicroVMs, clusters, domains, billing, and the docs assistant. After running `wrexer login`, it reads `~/.wrexer/config.json` automatically (no need to repeat your key in the JSON unless you haven't logged in on that machine):

- **Antigravity IDE:** View/manage servers via **Additional Options (`...`) → MCP Servers**, or edit `~/.gemini/config/mcp_config.json`:
  ```json
  {
    "mcpServers": {
      "wrexer": {
        "command": "wrexer",
        "args": ["mcp"]
      }
    }
  }
  ```
  *(If your editor can't find the global `wrexer` binary on its `PATH`, use `"command": "npx", "args": ["-y", "wrexer", "mcp"]`. On a machine without `wrexer login`, add `"env": { "WREXER_API_KEY": "wx_..." }`.)*
- **Cursor:** Add the same `mcpServers` block in Cursor MCP settings.
- **Claude Code:**
  ```bash
  claude mcp add wrexer -- wrexer mcp
  ```

---

## 12. Official Terraform Provider (`wrexer/wrexer`)

Manage your Wrexer Cloud infrastructure declaratively using **Terraform** (or OpenTofu) — published publicly on the official Terraform Registry.

- **Terraform Registry:** [registry.terraform.io/providers/wrexer/wrexer/latest](https://registry.terraform.io/providers/wrexer/wrexer/latest)
- **Source & Examples:** [github.com/wrexer/terraform-provider-wrexer](https://github.com/wrexer/terraform-provider-wrexer)
- **Console Guide:** [wrexer.com/guides/terraform-provider-wrexer](https://wrexer.com/guides/terraform-provider-wrexer)

### Quick Start (3 Steps)

1. Authenticate once with your API key (create one in **Settings → API Keys**):
   ```bash
   wrexer login
   # or: export WREXER_API_KEY="wx_..."
   ```
2. Create `main.tf`:
   ```hcl
   terraform {
     required_providers {
       wrexer = {
         source  = "wrexer/wrexer"
         version = "~> 0.1"
       }
     }
   }

   provider "wrexer" {}

   resource "wrexer_app" "hello" {
     name    = "tf-hello"
     image   = "nginx:alpine"
     port    = 80
     plan_id = "p-tiny"
   }

   output "url" {
     value = wrexer_app.hello.url
   }
   ```
3. Apply:
   ```bash
   terraform init
   terraform plan
   terraform apply
   ```

> **Auth resolution order:** `provider "wrexer" {}` attributes (`api_key`, `endpoint`) → env vars (`WREXER_API_KEY`, `WREXER_API_URL`) → `~/.wrexer/config.json` (written by `wrexer login`) → default `https://wrexer.com/api`.

### Available Data Sources & Resources

| Type | Name | What It Manages |
|---|---|---|
| Data Source | `wrexer_plans` | Lists available plans (optional `runtime` filter). |
| Data Source | `wrexer_balance` | Reads prepaid wallet & reserve balance. |
| Resource | `wrexer_app` | Container Apps: rolling image/env/replica updates, `plan_id` resize, `alias`, `connected_database_id`, `autoscale` (HPA). |
| Resource | `wrexer_database` | Private Kata-isolated PostgreSQL 16, MySQL 8.4, SQLite/libSQL, and MinIO S3 (in-place resize + sensitive `/credentials`). |
| Resource | `wrexer_domain` | Custom domains with DNS `A`/`TXT` verification outputs, optional `verify = true`, and `app_id` attach. |
| Resource | `wrexer_vm` | Firecracker KVM MicroVMs (in-place `http_port`/`alias`, SSH endpoint + sensitive `private_key`). |
| Resource | `wrexer_vm_volume` | Persistent LVM block volumes (`1–40 GiB`). |
| Resource | `wrexer_vm_volume_attachment` | Attaches a volume at `/mnt/data` (auto-stops/restarts running VMs when `manage_vm_power = true`). |
| Resource | `wrexer_cluster` | Tier-1 vCluster (in-place resize) & Tier-2 Firecracker K3s (`worker_count` scaling); exports sensitive `kubeconfig`. |
| Resource | `wrexer_ssh_key` | Reusable account SSH public keys. |
| Resource | `wrexer_registry` | Private container registry credentials (write-only sensitive `token`). |

### Full-Stack Example (DB → App + HPA, MicroVM + Ansible Inventory, Kubernetes)

```hcl
resource "wrexer_database" "main" {
  name    = "shop-db"
  engine  = "postgres"
  plan_id = "db-small"

  lifecycle {
    prevent_destroy = true
  }
}

resource "wrexer_app" "api" {
  name                  = "shop-api"
  image                 = "ghcr.io/you/shop-api:1.0.0"
  port                  = 3000
  plan_id               = "p-small"
  replicas              = 2
  alias                 = "my-shop-api"
  connected_database_id = wrexer_database.main.id

  autoscale {
    min_replicas = 2
    max_replicas = 5
    cpu_target   = 70
  }

  env = {
    NODE_ENV = "production"
  }
}

resource "wrexer_vm" "worker" {
  name           = "tf-worker"
  plan_id        = "vm-micro"
  os_id          = "ubuntu-24.04"
  disk_size_gb   = 5
  http_port      = 8080
  ssh_public_key = file("~/.ssh/id_ed25519.pub")
}

resource "wrexer_cluster" "k8s" {
  name    = "tf-cluster"
  plan_id = "vc-starter"
}
```

### Importing Existing Resources & Remote State

- **Import** any existing console/CLI resource by its UUID:
  ```bash
  terraform import wrexer_app.api <app-uuid>
  terraform import wrexer_database.main <database-uuid>
  terraform import wrexer_vm.worker <vm-uuid>
  terraform import wrexer_cluster.k8s <cluster-uuid>
  ```
- **Remote State:** For Terraform running from your laptop or CI (e.g., GitHub Actions), store `.tfstate` locally (default for learning) or use a publicly reachable backend like **Cloudflare R2** (free S3-compatible tier), **AWS S3**, or **HCP Terraform**. *(Note: Wrexer's Managed **MinIO S3** has no public port on `:9000` by design, so it cannot be used as `backend "s3"` from outside your cluster namespace.)*
- **Terraform + Ansible:** Use `wrexer_vm`'s `ssh_host`, `ssh_port`, and `username` outputs with `templatefile()` / `local_file` to auto-generate an Ansible `inventory.ini` for configuring inside your MicroVMs over SSH.
- **Day-1 vs. Day-2:** Use **Terraform** to create/update/destroy infrastructure, and **`wrexer` CLI** for logs, events, DB backups, restarts, and MCP workflows.

### Upgrading the Provider
- Fresh projects with `version = "~> 0.1"` pull the latest `0.1.x` automatically on `terraform init`.
- Existing projects run `terraform init -upgrade` to update `.terraform.lock.hcl`.

---

## 13. Complete Prebuilt Catalog Reference

### Managed Databases & Object Storage (Persistent NVMe, Kata-Isolated)

| Engine | Location | Port | Plan | Key Notes |
|---|---|---:|---|---|
| **PostgreSQL 16** | **Databases** (`/databases`) | `5432` | `db-small` | Private Kata NVMe DB, zero public port, backups & clone |
| **MySQL 8.4** | **Databases** (`/databases`) | `3306` | `db-mysql-small` | Private Kata NVMe DB, SQL backups, clone & resize |
| **SQLite (libSQL)** | **Databases** (`/databases`) | `8080` | `db-sqlite-small` | Persistent HTTP/libSQL server on Kata NVMe |
| **MinIO S3** | **Databases** (`/databases`) | `9000` / `9001` | `db-s3-small` | Persistent S3-compatible object store on Kata NVMe (private inside namespace) |

### Prebuilt Apps Catalog (Ephemeral Container Disk Unless Backed by a Managed DB)

> ⚠️ **Persistence Reminder:** Apps do not attach persistent PVCs. Any local SQLite/disk state resets on stop/restart — connect a Managed DB where supported, or deploy stateful tools on a **Linux MicroVM** (`/vms`) for persistent LVM storage.

| Stack | Category | Default Port | Plan | Persistence / Required Env |
|---|---|---:|---|---|
| **Redis 7** | Databases & Cache | `6379` | `p-small` | Ephemeral in-memory private mesh cache |
| **Adminer** | Databases & Cache | `8080` | `p-small` | Stateless DB web UI (Postgres/MySQL); delete when done |
| **pgAdmin** | Databases & Cache | `80` | `p-small` | Requires `PGADMIN_DEFAULT_EMAIL`, `PGADMIN_DEFAULT_PASSWORD` |
| **RabbitMQ** | Databases & Cache | `15672` | `p-small` | Public URL = Mgmt UI (`:15672`); AMQP is `:5672` internal. Requires `RABBITMQ_DEFAULT_USER`, `RABBITMQ_DEFAULT_PASS`; ephemeral disk |
| **PocketBase** | Databases & Cache | `8090` | `p-tiny` | ⚠️ **Ephemeral (SQLite on local disk)** — demo/testing only; use a Linux MicroVM for persistent data |
| **Meilisearch** | Databases & Cache | `7700` | `p-small` | ⚠️ **Ephemeral** — requires `MEILI_MASTER_KEY` (16+ bytes); demo/testing or re-indexable data only |
| **n8n Automation** | Automation & AI | `5678` | `p-medium` | `N8N_PROXY_HOPS=1` preconfigured; set `DB_TYPE=postgresdb` + `DB_POSTGRESDB_*` env vars to persist workflows in Managed Postgres |
| **NocoDB** | Automation & AI | `8080` | `p-medium` | Set `NC_DB` to Wrexer Postgres URI for persistent tables |
| **Nginx** | Web & CMS | `80` | `p-tiny` | Stateless · Free Tier Ready |
| **Caddy** | Web & CMS | `80` | `p-tiny` | Stateless · Free Tier Ready |
| **Ghost CMS** | Web & CMS | `2368` | `p-medium` | ⚠️ **Ephemeral** dev mode; back with Managed MySQL or use a Linux MicroVM |
| **WordPress** | Web & CMS | `80` | `p-medium` | Connect to Managed MySQL 8.4 via `WORDPRESS_DB_*` env vars |
| **HTTP Echo / Whoami** | Storage & DevTools | `80` | `p-tiny` | Stateless · Free Tier Ready; debug headers & routing |
| **IT-Tools** | Storage & DevTools | `80` | `p-small` | Stateless developer utilities suite |
| **Grafana** | Storage & DevTools | `3000` | `p-small` | Requires `GF_SECURITY_ADMIN_USER`, `GF_SECURITY_ADMIN_PASSWORD`; set `GF_DATABASE_TYPE=postgres` + `GF_DATABASE_*` env vars to persist dashboards |
| **Uptime Kuma** | Storage & DevTools | `3001` | `p-small` | ⚠️ **Ephemeral (SQLite on local disk)** — demo/testing only; use a Linux MicroVM for persistent monitors |
| **Vaultwarden** | Storage & DevTools | `80` | `p-tiny` | Set `DATABASE_URL` to Managed Postgres/MySQL (`?sslmode=disable`) for persistent vaults & `SIGNUPS_ALLOWED=false`; **do not use ephemeral disk for real passwords** |

---

## 14. Pricing Table

All rates in **INR** (toggle USD in console at `$1 = ₹85`). Monthly estimates = `×730 hrs`.

| Category | Plan | CPU | RAM | Storage / Isolation | Hourly | Est. Monthly |
|---|---|---:|---:|---|---:|---:|
| **Apps (runc)** | Tiny | 100m | 128Mi | Ephemeral (1/acct) | **Free** | ₹0 |
| | Small | 250m | 256Mi | Ephemeral | ₹0.25/hr | ~₹183/mo |
| | Basic | 500m | 512Mi | Ephemeral | ₹0.45/hr | ~₹329/mo |
| | Medium | 1 vCPU | 1Gi | Ephemeral | ₹0.70/hr | ~₹511/mo |
| | Large | 2 vCPU | 2Gi | Ephemeral | ₹1.30/hr | ~₹949/mo |
| | XLarge | 4 vCPU | 4Gi | Ephemeral | ₹2.40/hr | ~₹1,752/mo |
| **Kata Pods** | Kata Small | 250m | 256Mi | Dedicated VM kernel | ₹0.35/hr | ~₹256/mo |
| | Kata Medium | 1 vCPU | 1Gi | Dedicated VM kernel | ₹0.85/hr | ~₹621/mo |
| | Kata Large | 2 vCPU | 2Gi | Dedicated VM kernel | ₹1.60/hr | ~₹1,168/mo |
| **PostgreSQL / MySQL** | DB Small | 500m | 1Gi | 2Gi NVMe · Kata (incl.) | ₹0.76/hr | ~₹555/mo |
| | DB Medium | 1 vCPU | 2Gi | 5Gi NVMe · Kata (incl.) | ₹1.45/hr | ~₹1,059/mo |
| | DB Large | 2 vCPU | 4Gi | 10Gi NVMe · Kata (incl.) | ₹2.70/hr | ~₹1,971/mo |
| **SQLite (libSQL)** | SQLite Small | 250m | 512Mi | 1Gi NVMe · Kata (incl.) | ₹0.48/hr | ~₹350/mo |
| | SQLite Medium | 500m | 1Gi | 3Gi NVMe · Kata (incl.) | ₹0.79/hr | ~₹577/mo |
| | SQLite Large | 1 vCPU | 2Gi | 10Gi NVMe · Kata (incl.) | ₹1.60/hr | ~₹1,168/mo |
| **MinIO S3** | S3 Small | 500m | 1Gi | 5Gi NVMe · Kata (incl.) | ₹0.85/hr | ~₹621/mo |
| | S3 Medium | 1 vCPU | 2Gi | 10Gi NVMe · Kata (incl.) | ₹1.60/hr | ~₹1,168/mo |
| | S3 Large | 2 vCPU | 4Gi | 25Gi NVMe · Kata (incl.) | ₹3.15/hr | ~₹2,300/mo |
| **Linux MicroVMs** | Micro | 1 vCPU | 1Gi | 5Gi+ LVM Root (incl.) | ₹1.10/hr | ~₹803/mo |
| | Small | 2 vCPU | 2Gi | 5Gi+ LVM Root (incl.) | ₹1.90/hr | ~₹1,387/mo |
| | Medium | 2 vCPU | 4Gi | 5Gi+ LVM Root (incl.) | ₹3.35/hr | ~₹2,446/mo |
| **Managed K8s** | vCluster Starter | 2 vCPU | 2Gi | 10Gi PVC · runc | ₹1.90/hr | ~₹1,387/mo |
| | vCluster Pro | 4 vCPU | 4Gi | 25Gi PVC · runc | ₹3.40/hr | ~₹2,482/mo |
| | Kata Cluster Starter | 2 vCPU | 2Gi | 10Gi PVC · Kata | ₹2.40/hr | ~₹1,752/mo |
| | Kata Cluster Pro | 4 vCPU | 4Gi | 25Gi PVC · Kata | ₹4.20/hr | ~₹3,066/mo |
| | Firecracker K8s Starter | 2 vCPU | 2Gi | 5Gi LVM · 1 Node | ₹2.90/hr | ~₹2,117/mo |
| | Firecracker K8s Multi-Node | 3 vCPU | 3Gi | 10Gi LVM · 2 Nodes | ₹4.60/hr | ~₹3,358/mo |

*Extra NVMe volumes, LVM disks, CoW snapshots & stopped persistent storage bill at **₹0.03/GiB/hr (~₹22/GiB/mo)**.*

---

## 15. Troubleshooting FAQ

### App shows `502 Bad Gateway` or `503 Service Unavailable`
1. Confirm your container listens on **`0.0.0.0`**, not `127.0.0.1` / `localhost`.
2. Confirm the **Container Port** in Wrexer matches the port your app actually binds to.
3. Open **Inspect → Logs** and **Manage → Events** to check if the app crashed or is still starting.

### App stuck in `CrashLoopBackOff` / `Error`
1. Check **Manage → Events** for `OOMKilled` (upgrade RAM tier), missing env vars, or wrong startup `command`/`args`.
2. If you see `ImagePullBackOff`, verify the image tag exists and, for private images, save valid credentials in **Settings → Registries**.

### Cannot connect to Managed Databases / MinIO S3 from outside Wrexer
By design, managed **PostgreSQL 16, MySQL 8.4, SQLite (libSQL), and MinIO S3** instances have **no public IP or port** — they are isolated inside your private Kubernetes namespace. Connect from your Wrexer App via **Link DB** or internal DNS, use **Web DB Shell**, or temporarily deploy **Adminer / pgAdmin**.

### App says `Connection Refused` to PostgreSQL
- Use the exact internal hostname (`db-<shortId>.user-<userId>.svc.cluster.local:5432`), NOT `localhost`.
- Verify the database status is **`Running`**.
- Append `?sslmode=disable` if your ORM tries TLS against the private mesh endpoint.

### Git Deploy build fails or returns `401` / `402` / `409` / `429`
- **`402`:** Free Tiny apps cannot run in-cluster Kaniko builds — either switch to **GitHub Actions Deploy Webhook** (free tier supported!) or upgrade plan to `Small+`.
- **`409`:** A build is already running or queued for that app — wait for it or click **Cancel** in **Manage → Git Deploy**.
- **`429`:** Your account reached the queue cap (3 queued Kaniko builds) — wait for one to finish or use **GitHub Actions Deploy Webhook**.
- **Private repo clone fails:** Re-check **Private repository** toggle and verify your GitHub OAuth connection or PAT (`repo` scope) in **Settings → GitHub**.
- **Registry push denied:** Re-save your registry PAT (`write:packages` for GHCR, Read & Write for Docker Hub) in **Settings → Registries**.
- **Webhook not triggering:** For Kaniko push webhooks, confirm Content type is `application/json`, event is `push`, and the HMAC secret matches. For GitHub Actions deploy webhooks, confirm `WREXER_WEBHOOK_SECRET` is set in GitHub repo secrets and `X-Wrexer-Signature` is sent.

### Linux MicroVM SSH says `Connection refused` or `Permission denied`
- Wait ~20 seconds until the badge switches from `Cloud-Init Booting` to **`SSH Ready`**.
- Confirm permissions on your downloaded key: `chmod 400 <file>.pem`.
- Confirm username is **`ubuntu`** and port is the **SSH NodePort** (`-p 31xxx`), not `22`.

### Custom Domain stuck on `Pending DNS` or HTTP instead of HTTPS
- Verify both `A` and `TXT` records exist publicly (try `dig` or dnschecker.org).
- On Cloudflare, switch proxy status to **DNS Only (grey cloud)** before clicking **Verify DNS**.
- After verification and assignment, cert-manager issues Let's Encrypt TLS within ~30–90 seconds.

### `Insufficient wallet balance` even though I have credits
Launch checks require **1 hour of combined compute + storage reserve** in your **Available** balance (not already locked in **Reserved**). Stop unused resources or top up in **Billing & Usage**.

### Why am I still billed a tiny amount when my DB or MicroVM is Stopped?
Compute billing drops to **₹0/hr** when stopped. Only **persistent NVMe/LVM disk storage** (and any saved standalone volumes/snapshots) continues at `₹0.03/GiB/hr` so your data stays intact. Delete the resource if you want ₹0 total billing.

### Still stuck?
Open a ticket at **Support** (`/support`) and include your App/DB/VM name, ID, and relevant error snippet from **Events** or **Logs** — or email `founder@wrexer.com`.

---

© 2026 **Wrexer Cloud** ([wrexer.com](https://wrexer.com)) · Support: `founder@wrexer.com`
