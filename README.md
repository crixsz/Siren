# Siren

**A Serverless V2Ray Tunnel Optimized for Indonesia**

Siren is a lightweight and serverless V2Ray tunnel built on [Cloudflare Workers](https://workers.cloudflare.com/), supporting modern proxy protocols.  
It offers fast, secure, and scalable deployment without the need for a traditional VPS.

---

## 🔧 Features

- ✅ **Multi-Protocol Support**

  - VMess
  - Trojan
  - VLESS
  - Shadowsocks

- ✅ **Domain over HTTPS (DoH)**  
  Encrypts DNS queries for improved privacy and security.

---

## 🌐 Endpoints

| Endpoint | Description                       |
| -------- | --------------------------------- |
| `/`      | Main landing page                 |
| `/link`  | Generate shareable proxy links    |
| `/sub`   | Subscription endpoint for clients |

---

## 🚀 Deployment Guide

Siren can be deployed seamlessly using GitHub Actions with Cloudflare Workers.

### ⚙️ CI/CD via GitHub Actions

1. **Create a KV Namespace**

   - Go to Cloudflare Dashboard → Workers → KV.
   - Create a new namespace named `SIREN`.

2. **Configure `wrangler.toml`**

   - Add the KV namespace to your config file:
     ```toml
     [[kv_namespaces]]
     binding = "SIREN"
     id = "YOUR_KV_NAMESPACE_ID"
     ```

3. **Generate API Token**

   - [Create an API Token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) with:
     - Permissions: Workers & KV Storage

4. **Set GitHub Repository Secret**

   - Navigate to: GitHub → Your Repo → Settings → Secrets and variables → Actions
   - Add a new secret:
     - Name: `CLOUDFLARE_API_TOKEN`
     - Value: Your API token

5. **Enable GitHub Actions**

   - Open the **Actions** tab on GitHub.
   - Enable workflows if prompted.

6. **Trigger Deployment**

   - Push any commit or manually trigger the deployment workflow.

7. **Access Your Siren Instance**
   - Visit: `https://<YOUR-WORKERS-SUBDOMAIN>.workers.dev`

---

## 🛰️ Proxy-IP Scanner

Siren ships a Bun/TypeScript proxy scanner at `helper/proxyip.ts` that refreshes the
proxy-IP data used by the worker.

- **Input:** `rawProxyList.txt` (`address,port,country,org` per line)
- **Probe:** TLS connection to each candidate on port 443/8443/etc., sends a GET to
  `myip.ipeek.workers.dev/` and checks that the returned IP differs from the scanner's IP.
- **Concurrency:** up to 99 probes in flight, 5s socket timeout.
- **Outputs:**
  - `proxyList.txt` — active proxies (`address,port,country,asOrganization`), sorted by country.
  - `kvProxyList.json` — `country → up to 10 "ip:port"` entries, fetched by the worker and cached in KV for 24 hours.
  - `rawProxyList.txt` — deduplicated, country-sorted raw list.

Run locally:

```bash
bun install
bun run ./helper/proxyip.ts
```

### Daily scan workflow

`.github/workflows/scan.yaml` runs daily at `00:00 UTC` (and on manual dispatch). It checks
out the branch with `secrets.GIT_TOKEN || github.token` (`contents: write`), installs Bun,
runs the scanner, and commits the refreshed data files back to the same branch.

The worker loads `kvProxyList.json` from this fork:
`https://raw.githubusercontent.com/crixsz/Siren/refs/heads/master/kvProxyList.json`.
If you deploy from a different fork/branch, update that URL in `src/lib.rs`.
