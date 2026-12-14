
# Wrexer Cloud — User & Platform Guide

> **Deploy Docker apps, Kata MicroVM pods, private PostgreSQL 16 databases, persistent Firecracker Linux MicroVMs, and dedicated Kubernetes clusters from one unified control plane.**

🌐 **Website:** [https://wrexer.com](https://wrexer.com) · **Founder & Architecture:** [wrexer.com/about](https://wrexer.com/about) · **Support:** `founder@wrexer.com`

---

## Table of Contents

1. [Quick Start (First 2 Minutes)](#1-quick-start-first-2-minutes)
2. [Navigation & Workspace Overview](#2-navigation--workspace-overview)
3. [Apps & Prebuilt Stacks (Docker & Kata Pods)](#3-apps--prebuilt-stacks-docker--kata-pods)
4. [Managed PostgreSQL 16 Databases](#4-managed-postgresql-16-databases)
5. [EC2 Firecracker MicroVMs (Linux VMs, Volumes & Snapshots)](#5-ec2-firecracker-microvms-linux-vms-volumes--snapshots)
6. [Managed Kubernetes Clusters (vCluster & Firecracker K3s)](#6-managed-kubernetes-clusters-vcluster--firecracker-k3s)
7. [Custom Domains & Free `*.wrexer.com` Subdomains](#7-custom-domains--free-wrexercom-subdomains)
8. [Billing, Wallet Top-Ups & Pricing](#8-billing-wallet-top-ups--pricing)
9. [Profile Settings, Private Docker Hub & Support](#9-profile-settings-private-docker-hub--support)

---

## 1. Quick Start (First 2 Minutes)

1. **Sign In:** Go to [https://wrexer.com](https://wrexer.com) and click **Continue with Google** or **Continue with GitHub**. Wrexer automatically provisions your isolated tenant workspace.
2. **Choose Display Currency:** Click the **`₹ INR` / `$ USD`** toggle in the top navigation bar (or in **Profile & Settings**) anytime to view all pricing, wallet balances, and burn rates in your preferred currency (`$1 = ₹85`).
3. **Top Up Wallet (Optional for Free Tier):**
   - Your account can launch **1 Free `Tiny` App** (`100m CPU`, `128Mi RAM`) at `₹0/hr`.
   - For paid Apps, Databases, MicroVMs, or Kubernetes clusters, open **Billing & Usage** and top up enough balance to cover the **1-hour reserve hold** of the plan you want.
4. **Deploy Your First Workload:** Press **`⌘K`** (macOS) or **`Ctrl+K`** (Windows/Linux) anywhere inside the console — or click **Deploy New App** from **Overview**.

---

## 2. Navigation & Workspace Overview

Once signed in, the left sidebar groups every feature into three sections:

- **Project**
  - **Overview** (`/dashboard`): Unified view of all active Apps, Databases, Kubernetes Clusters, and EC2 MicroVMs with quick filters, search, live CPU/RAM gauges, hourly burn summary, and the **One-Click Prebuilt Catalog**.
  - **Apps** (`/apps`): Container workloads (`runc` & `Kata` MicroVM pods).
  - **Databases** (`/databases`): Private NVMe-backed PostgreSQL 16 instances.
  - **Kubernetes** (`/clusters`): Dual-tier Managed Kubernetes (`vCluster` and `Firecracker K3s`).
  - **EC2 MicroVMs** (`/vms`): Persistent Ubuntu KVM MicroVMs, Data Volumes, and Snapshots.
- **Network & Billing**
  - **Domains & Aliases** (`/domains`): Bring-Your-Own Custom Domains (`BYOD`) and free `*.wrexer.com` aliases.
  - **Billing & Usage** (`/billing`): Wallet balance, Cashfree/PayPal recharge, per-service burn breakdown, and hourly transaction ledger.
- **Account**
  - **Profile & Settings** (`/settings`): Account info, currency preference, and private Docker Hub registry credentials.
  - **Support** (`/dashboard/support`): Direct support tickets tracked inside your console.

---

## 3. Apps & Prebuilt Stacks (Docker & Kata Pods)

Use **Apps** (`/apps`) to run web APIs, background workers, reverse proxies, dashboards, or any containerized app.

### Option A: One-Click Prebuilt Catalog
From **Overview** or **Apps**, pick from 14+ preconfigured stacks (ports, startup flags, and env var templates included):
- **Databases & Cache:** PostgreSQL 16, Redis 7, Adminer, pgAdmin, RabbitMQ
- **Automation & Monitoring:** n8n Workflows, Uptime Kuma, Grafana
- **Web, CMS & Storage:** Nginx, Caddy, WordPress, Ghost CMS, MinIO S3, IT-Tools, HTTP Echo (`whoami`)

### Option B: Custom Docker Image
1. Open **Apps → Deploy App**.
2. Enter an **App Name** and any public or private **Docker Image** (e.g., `ghcr.io/org/api:latest`, `node:20-alpine`, `python:3.12-slim`) + **Container Port** (default `80` / `3000` / `8000`).
3. Choose a **Compute Tier**:
   - **Standard (`runc`)**: `Tiny (Free)` up to `XLarge` (`4 vCPU / 4Gi RAM`) — best cost efficiency for web apps and APIs.
   - **Kata MicroVM (`Kata Small / Medium / Large`)**: Hardware-virtualized MicroVM isolation per pod — ideal for untrusted workloads or sandboxed code execution.
4. *(Optional)* Expand **Advanced Options** to set:
   - **Environment Variables** (`KEY=value` rows or bulk **Paste `.env`** import)
   - **Startup Command & Arguments**
   - **Replicas**
   - **Free `*.wrexer.com` Subdomain Slug**
   - **Loopback Proxy Sidecar** *(only if your container binds strictly to `127.0.0.1` instead of `0.0.0.0`)*
5. Click **Deploy App**. Wrexer automatically provisions an HTTPS endpoint (`https://app-<name>-<id>.wrexer.com`).

> **Storage Note:** Standard app containers include a `2Gi` isolated ephemeral container workspace (`ephemeral-storage`). Use **Managed PostgreSQL** or **EC2 MicroVMs** for persistent storage.

### Managing Running Apps
Every App card keeps consistent controls in fixed positions:
- **`Start` / `Stop`**: Pause an app anytime to drop compute billing to `₹0/hr` while keeping its URL, custom domains, and environment variables intact *(note: local ephemeral container files reset on stop)*.
- **`Shell`**: Open an interactive browser terminal (`xterm.js` PTY) inside your running container *(disabled while stopped)*.
- **`Inspect`**: Opens the right-hand **Inspector Drawer** with 4 tabs:
  - **Overview**: Live CPU & RAM telemetry, internal Kubernetes DNS (`app-<id>.user-<id>.svc.cluster.local:<port>`), private IP, uptime, and public URLs.
  - **Logs**: Real-time container stdout/stderr logs with keyword search and auto-refresh.
  - **Variables & Config**: Update Docker image, port, replicas, command/args, or `.env` variables and trigger a rolling update.
  - **Settings**: Scale plan size or inspect workload configuration.
- **`Delete`**: Permanently removes the deployment, ingress, and billing timer.

---

## 4. Managed PostgreSQL 16 Databases

Use **Databases** (`/databases`) for production-ready, persistent NVMe PostgreSQL 16 instances.

### Creating a Database
1. Go to **Databases → Create Database**.
2. Enter a **Database Name** and choose a plan:
   - **DB Small:** `500m CPU · 1Gi RAM · 5Gi NVMe`
   - **DB Medium:** `1000m CPU · 2Gi RAM · 10Gi NVMe`
   - **DB Large:** `2000m CPU · 4Gi RAM · 20Gi NVMe`
3. Click **Launch Database**. Credentials (`username`, `password`, `database`) are generated automatically and displayed once — or copy the full URI anytime from your database card using **`Copy URI`**.

### Connecting Apps to Your Database
- **Private Network Security:** Databases bind strictly inside your isolated tenant Kubernetes NetworkPolicy — **no public port is exposed to the internet**.
- **Internal DNS Host:** Connect from any App in your account using the private DNS hostname shown on the card:
  ```text
  db-<short-id>.user-<user-id>.svc.cluster.local:5432
  ```
- **Web Admin UI:** To browse tables visually in a browser, launch **Adminer** or **pgAdmin** from **Overview → Prebuilt Templates** inside the same account and enter your internal DNS host.

### Managing Databases
- **`Start` / `Stop`**: Pause database compute billing (`₹0/hr` compute) while preserving your persistent NVMe volume (`₹0.03/GiB/hr` storage continues while stopped so data is safe).
- **`Shell`**: Launch an interactive browser **`psql`** terminal directly connected to your database *(disabled while stopped)*.
- **`Backup`**: Download an instant **`pg_dump` `.sql` export** straight from your browser.
- **`Delete`**: Permanently destroys the database pod and its NVMe volume after confirmation.

---

## 5. EC2 Firecracker MicroVMs (Linux VMs, Volumes & Snapshots)

Use **EC2 MicroVMs** (`/vms`) when you need a dedicated Ubuntu Linux OS with hardware KVM isolation, root `sudo` access, Docker/systemd support, persistent storage, and snapshots.

### Launching a MicroVM
1. Go to **EC2 MicroVMs → Launch MicroVM**.
2. Configure your instance:
   - **VM Name** and **Plan** (`EC2 Micro`: `1 vCPU / 1Gi`, `EC2 Small`: `2 vCPU / 2Gi`, `EC2 Medium`: `2 vCPU / 4Gi`).
   - **OS Image:** `Ubuntu 24.04 LTS` (Noble Numbat) or `Ubuntu 22.04 LTS` (Jammy Jellyfish), **or boot directly from an existing Snapshot**.
   - **Root Disk Size (LVM):** `5Gi`, `10Gi`, `20Gi`, or `40Gi` persistent NVMe thin-pool root volume.
   - *(Optional)* **Advanced Options:** Custom **HTTP Ingress Port** (default `80`) routed to `https://vm-<name>-<id>.wrexer.com`, and/or your personal **SSH Public Key** (`~/.ssh/id_ed25519.pub`).
3. Click **Launch MicroVM**. Cloud-init finishes configuring SSH in ~20 seconds.

### Connecting to Your MicroVM
- **Browser Web SSH (`Shell`):** Click **`Shell`** on any running VM card for an instant root-sudo browser terminal (`ubuntu` user).
- **Local Terminal SSH (`SSH Key`):** Click **`SSH Key`** to download the auto-generated `.pem` private key, then run the copyable command displayed on the card:
  ```bash
  chmod 400 <vm-name>.pem
  ssh -i <vm-name>.pem -p <ssh-port> ubuntu@<ssh-host>
  ```
- **Automatic HTTPS Endpoint:** Any web service running on your MicroVM's configured HTTP port is automatically served over HTTPS at its `*.wrexer.com` URL (or attach a custom domain in **Domains & Aliases**).

### Power Control, Snapshots & Persistent Data Volumes (`/mnt`)
- **`Start` / `Stop`:** Cleanly stop a MicroVM to pause compute billing (`₹0/hr`) while preserving your installed software, OS configuration, and LVM root disk (`₹0.03/GiB/hr` disk rate applies while stopped). Start it back up anytime.
- **`Snapshot` (Copy-on-Write):** Click **`Snapshot`** on any MicroVM to capture an instant Copy-on-Write image of its root filesystem (`₹0.03/GiB/hr`). Launch new identical MicroVMs from that snapshot under **OS / Boot Source**.
- **Movable Data Volumes (`/mnt`):**
  1. Scroll to **Persistent Data Volumes** on the **EC2 MicroVMs** page and click **Create Volume** (`1Gi`, `5Gi`, `10Gi`, `20Gi`, or `40Gi`).
  2. Click **Attach** and choose a target MicroVM. Wrexer attaches the NVMe block device and mounts it automatically at **`/mnt`** inside the MicroVM.
  3. Click **Detach** anytime to unmount cleanly and move the disk (with all your data intact) to another MicroVM.
- **`Delete`:** Terminates the MicroVM and deletes its root LVM disk (any attached Data Volumes are safely unmounted and marked `available`).

---

## 6. Managed Kubernetes Clusters (vCluster & Firecracker K3s)

Use **Kubernetes** (`/clusters`) to provision isolated Kubernetes control planes you can manage with `kubectl` and `helm`.

### Choosing a Tier
- **Tier 1 — Virtual Clusters (`vCluster` v1.36, ready in ~20s):**
  - `Cluster Starter` (`2 vCPU / 2Gi / 10Gi PVC`) & `Cluster Pro` (`4 vCPU / 4Gi / 25Gi PVC`) — fast standard `runc` pod scheduling.
  - `Kata Cluster Starter` & `Kata Cluster Pro` — every pod inside your cluster runs hardware-virtualized inside a **Kata MicroVM**.
  - *Security note:* Host namespaces enforce Kubernetes PodSecurity `baseline` and disable host `NodePort` / `LoadBalancer` bindings.
- **Tier 2 — Dedicated Firecracker K3s KVM Nodes (ready in ~45s):**
  - `Firecracker K8s Starter` (`2 vCPU / 2Gi / 5Gi LVM · 1 Dedicated KVM Node`)
  - `Firecracker K8s Multi-Node` (`3 vCPU / 3Gi / 10Gi LVM · 2 KVM Nodes: Control Plane + Worker`)
  - Gives you dedicated Ubuntu KVM nodes with full K3s OS, per-node `5Gi` LVM disk quotas, and direct node SSH.

### Using & Managing Your Cluster
1. **Local `kubectl` / `Helm`:** Click **`Kubeconfig`** on the cluster card, download the file, and run locally:
   ```bash
   export KUBECONFIG=~/Downloads/<cluster-name>-kubeconfig.yaml
   kubectl get nodes
   kubectl get pods -A
   ```
2. **Browser `Cluster Terminal`:** Click **`Cluster Terminal`** to launch an integrated shell preconfigured with `kubectl` and `helm`.
3. **Logs Inspector (`Logs`):** Switch seamlessly between **Control Plane**, **Worker Node** (Tier 2), and any **running Pod** across your cluster namespaces.
4. **Tier 2 Node SSH:** In the **Firecracker KVM Nodes** panel, click **`Node .pem Key`**, copy the per-node `ssh` command, or click **`Node SSH`** directly for a browser terminal on either Control Plane or Worker nodes.
5. **`Delete`:** Removes the cluster, all virtual pods/nodes, ingress endpoints, and LVM node disks cleanly.

---

## 7. Custom Domains & Free `*.wrexer.com` Subdomains

Manage all public routing from **Domains & Aliases** (`/domains`).

### Attach a Custom Domain (BYOD)
1. Enter your domain (`app.yourdomain.com` or apex domain) and click **Add Custom Domain**.
2. Copy the DNS instructions displayed (`CNAME` pointing to Wrexer's ingress target, or `A` record as shown) and save them at your DNS registrar (Cloudflare, Namecheap, Route53, etc.).
3. Click **Verify DNS**. Once verified, Wrexer issues an automatic TLS HTTPS certificate.
4. Select any target **App** or **EC2 MicroVM** from the dropdown and click **Attach**. You can **Release** a domain and re-attach it to a different workload anytime without re-verifying DNS.

### Attach a Free `*.wrexer.com` Alias
1. In the **Free Subdomain Aliases** section, type a custom slug (e.g., `my-api` → `https://my-api.wrexer.com`).
2. Select any target **App** or **EC2 MicroVM** and click **Attach Alias**.
3. Aliases are completely free; release an alias anytime to free the slug or point a new alias elsewhere. *(Each workload supports its default URL plus up to one custom domain or free alias.)*

---

## 8. Billing, Wallet Top-Ups & Pricing

Wrexer uses **transparent pay-per-hour prepaid billing** with no monthly seat fees or hidden bandwidth/Load Balancer surcharges.

### How Wallet & Stop/Start Billing Work
- **Prepaid Balance:** Launching a paid workload places a **1-hour reserve hold** from your wallet balance.
- **Accurate Per-Minute / Hourly Settlement:** When you **Stop** or **Delete** a workload before the hour ends, any unused portion of the reserve is automatically refunded to your wallet ledger.
- **Stopping Saves Compute Cost:**
  - **Apps:** Stopping sets billing to `₹0/hr`.
  - **Databases & EC2 MicroVMs:** Stopping sets compute to `₹0/hr`; only persistent NVMe/LVM storage continues at `₹0.03/GiB/hr`.
- **Adding Credits:** Go to **Billing & Usage** (`/billing`), select a quick preset (`50`, `100`, `200`, `500`) or custom amount, and pay via:
  - **Cashfree** (`₹ INR`): UPI, Debit/Credit Cards, NetBanking
  - **PayPal** (`$ USD`): Global cards & PayPal balance

### Current Rate Card (`1 USD = ₹85`)

| Service | Plan | Specs | Hourly Rate (INR) | Est. Monthly (~730h) |
| :--- | :--- | :--- | :--- | :--- |
| **Apps (`runc`)** | Tiny | `100m` CPU · `128Mi` RAM | **Free** | **Free** *(1/account)* |
| | Small | `250m` CPU · `256Mi` RAM | `₹0.28/hr` | `₹204/mo` (`$2.40`) |
| | Basic | `500m` CPU · `512Mi` RAM | `₹0.52/hr` | `₹380/mo` (`$4.47`) |
| | Medium | `1 vCPU` · `1Gi` RAM | `₹0.98/hr` | `₹715/mo` (`$8.41`) |
| | Large | `2 vCPU` · `2Gi` RAM | `₹1.85/hr` | `₹1,351/mo` (`$15.89`) |
| | XLarge | `4 vCPU` · `4Gi` RAM | `₹3.40/hr` | `₹2,482/mo` (`$29.20`) |
| **Kata Apps** | Kata Small | `250m` CPU · `256Mi` RAM | `₹0.45/hr` | `₹329/mo` (`$3.87`) |
| | Kata Medium | `1 vCPU` · `1Gi` RAM | `₹1.35/hr` | `₹986/mo` (`$11.60`) |
| | Kata Large | `2 vCPU` · `2Gi` RAM | `₹2.60/hr` | `₹1,898/mo` (`$22.33`) |
| **Databases** | DB Small | `500m` · `1Gi` · `5Gi` NVMe | `₹0.80/hr` *(incl. NVMe)* | `₹584/mo` (`$6.87`) |
| | DB Medium | `1 vCPU` · `2Gi` · `10Gi` NVMe | `₹1.45/hr` *(incl. NVMe)* | `₹1,059/mo` (`$12.46`) |
| | DB Large | `2 vCPU` · `4Gi` · `20Gi` NVMe | `₹2.70/hr` *(incl. NVMe)* | `₹1,971/mo` (`$23.19`) |
| **EC2 MicroVMs** | EC2 Micro | `1 vCPU` · `1Gi` · `5Gi` LVM | `₹1.25/hr` *(incl. 5Gi root)* | `₹913/mo` (`$10.74`) |
| | EC2 Small | `2 vCPU` · `2Gi` · `5Gi` LVM | `₹2.20/hr` *(incl. 5Gi root)* | `₹1,606/mo` (`$18.89`) |
| | EC2 Medium | `2 vCPU` · `4Gi` · `5Gi` LVM | `₹3.80/hr` *(incl. 5Gi root)* | `₹2,774/mo` (`$32.64`) |
| **Kubernetes** | Cluster Starter (`vCluster`) | `2 vCPU` · `2Gi` · `10Gi` PVC | `₹1.25/hr` | `₹913/mo` (`$10.74`) |
| | Cluster Pro (`vCluster`) | `4 vCPU` · `4Gi` · `25Gi` PVC | `₹2.30/hr` | `₹1,679/mo` (`$19.75`) |
| | Kata Cluster Starter | `2 vCPU` · `2Gi` · `10Gi` PVC | `₹1.80/hr` | `₹1,314/mo` (`$15.46`) |
| | Kata Cluster Pro | `4 vCPU` · `4Gi` · `25Gi` PVC | `₹3.20/hr` | `₹2,336/mo` (`$27.48`) |
| | Firecracker K8s Starter | `2 vCPU` · `2Gi` · `5Gi` LVM (1 Node) | `₹2.60/hr` | `₹1,898/mo` (`$22.33`) |
| | Firecracker K8s Multi-Node | `3 vCPU` · `3Gi` · `10Gi` LVM (2 Nodes) | `₹3.90/hr` | `₹2,847/mo` (`$33.49`) |
| **Extra Storage** | Block Volumes & Snapshots | Persistent LVM NVMe (`1Gi–40Gi`) | `₹0.03/GiB/hr` | `~₹22/GiB/mo` (`$0.26`) |

---

## 9. Profile Settings, Private Docker Hub & Support

- **Private Docker Hub Images:** Go to **Profile & Settings** (`/settings`), enter your **Docker Hub Username** and **Personal Access Token (PAT)** (`read-only` scope recommended), and save. Wrexer automatically injects pull secrets into your tenant namespace whenever you deploy private images.
- **Support Tickets:** Open **Support** (`/dashboard/support`) inside the console to submit issues with resource IDs and track replies, or use the public contact form at [wrexer.com/contact](https://wrexer.com/contact).
- **Direct Founder Contact:** `founder@wrexer.com`

---

<p align="center">
  Built and maintained by <strong>Amarnath Gangurde</strong> · Chhatrapati Sambhajinagar, Maharashtra, India<br/>
  <a href="https://wrexer.com">wrexer.com</a> · <a href="https://www.linkedin.com/company/wrexer">LinkedIn</a> · <a href="https://github.com/wrexer">GitHub</a> · <a href="https://twitter.com/FounderWrexer">X / Twitter</a>
</p>
