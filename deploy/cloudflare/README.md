# Self-host Ladder privately behind Cloudflare Tunnel + Cloudflare Access

This recipe runs the stock `ghcr.io/everywall/ladder:latest` container on a
box you control and exposes it **only** through a [Cloudflare
Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/),
gated by a [Cloudflare
Access](https://developers.cloudflare.com/cloudflare-one/applications/) policy
that allows a single email address.

The result: your Ladder instance has **no published host port** and is
unreachable on the public internet. The only way in is through Cloudflare's
edge, and Cloudflare Access requires you to authenticate before any request
ever reaches the container. Everything not matched by your Access policy is
denied by default.

```
You ──HTTPS──> Cloudflare edge ──(Access check)──> Tunnel ──> cloudflared ──> ladder:8080
                                     │
                                     └─ deny everyone whose email isn't allow-listed
```

This is **not** a Cloudflare Workers deployment. Workers run short-lived
JS/WASM isolates and cannot host Ladder's long-running fasthttp server, so that
path is out of scope. Ladder runs as an ordinary container; Cloudflare only
provides ingress and authentication.

---

## Prerequisites

- A domain already onboarded to Cloudflare (its nameservers point at
  Cloudflare). The tunnel and Access app live on a hostname under this domain,
  e.g. `ladder.example.com`.
- A 24/7 host (small VPS, home server, Raspberry Pi, …) with **Docker** and the
  **Docker Compose** plugin installed. The host needs only outbound internet —
  no inbound ports, no port forwarding, no public IP.
- **Cloudflare Zero Trust** enabled on your account. The free plan covers up to
  50 users, which is plenty for a single-user setup. From the Cloudflare
  dashboard, open **Zero Trust** and complete the one-time team-name setup if
  you haven't already.

---

## 1. Create the Tunnel

1. In the Cloudflare dashboard go to **Zero Trust → Networks → Tunnels** and
   click **Create a tunnel**.
2. Choose the **Cloudflared** connector type, give the tunnel a name (e.g.
   `ladder`), and click **Save tunnel**.
3. On the install page, **do not** run the shown `cloudflared` command. Instead
   copy just the **connector token** — the long opaque string that follows
   `--token` in the install snippet.
4. On your host, drop the token into `.env`:

   ```bash
   cd deploy/cloudflare
   cp .env.example .env
   # edit .env and paste the token after TUNNEL_TOKEN=
   ```

5. Start the stack:

   ```bash
   docker compose up -d
   ```

6. Back in the dashboard, the tunnel should flip to **Healthy** within a few
   seconds (the `cloudflared` container has connected outbound). If it stays
   down, check `docker compose logs cloudflared`.

> The token is the only secret here. `.env` is git-ignored — never commit it.
> Treat the token like a password; anyone holding it can register a connector
> for your tunnel.

---

## 2. Add a Public Hostname

Still on the tunnel's configuration page, open the **Public Hostname** tab and
**Add a public hostname**:

| Field      | Value                         |
| ---------- | ----------------------------- |
| Subdomain  | `ladder`                      |
| Domain     | `example.com` (your domain)   |
| Type       | `HTTP`                        |
| URL        | `ladder:8080`                 |

The service URL is `http://ladder:8080`. `cloudflared` resolves the hostname
`ladder` over the internal Docker Compose network — that is the
`container_name`/service name of the Ladder container, **not** a public DNS
record — so the port is never exposed to the host or the internet. Cloudflare
automatically creates the `ladder.example.com` DNS record (proxied) for you.

At this point `https://ladder.example.com` will load Ladder — but it is open to
the world. The next step locks it down. **Do not skip it.**

---

## 3. Lock it down with Cloudflare Access

1. Go to **Zero Trust → Access → Applications → Add an application** and choose
   **Self-hosted**.
2. Give it a name (e.g. `Ladder`) and set the application domain to the same
   hostname you mapped above: subdomain `ladder`, domain `example.com`.
3. Continue to the policy step and add a policy:
   - **Action:** `Allow`
   - **Include:** rule type **Emails** → enter **only your own email address**.

   Because Access denies anything not matched by an Allow policy, listing just
   your email means you — and no one else — can get in.
4. Pick a login method. **One-time PIN** works with zero extra setup: Cloudflare
   emails you a code, you enter it, done. (You can wire up Google, GitHub, etc.
   later via **Settings → Authentication** if you prefer.)
5. Save. Visit `https://ladder.example.com` in a fresh/incognito window — you
   should hit the Cloudflare Access login screen, authenticate with your email,
   and only then reach Ladder. Anyone else is denied.

---

## Using Ladder

Once you've authenticated, browse to `https://ladder.example.com` and use it
exactly as you would the local build. The in-browser **bookmarklet** works too:
your browser already holds the Cloudflare Access session cookie
(`CF_Authorization`), so it rides along on the bookmarklet's request to your
Ladder hostname — no second login, no extra configuration.

---

## Hardening notes

This deployment is deliberately minimal-attack-surface:

- **No published host port.** The `ladder` service uses `expose:` (advertised
  only on the internal Docker network), never `ports:`. Nothing listens on the
  host's public interfaces, so there is nothing to scan or hit directly — the
  Cloudflare edge is the only ingress.
- **Access email allowlist is the auth layer.** A single-email `Allow` policy
  means every request is authenticated at Cloudflare's edge before it reaches
  the tunnel. Everything else is denied by default.
- **`USERPASS` is intentionally omitted.** Ladder's built-in Basic Auth would
  be redundant behind Access and just adds a second password to manage. If you
  want belt-and-suspenders, you *can* add `USERPASS=user:pass` to the `ladder`
  environment — but for a single-user setup, Access alone is the cleaner story.
- **Optional `ALLOWED_DOMAINS`.** To restrict which upstream sites Ladder will
  proxy (defense-in-depth, independent of who can log in), set
  `ALLOWED_DOMAINS=example.com,example.org` on the `ladder` service.
- **Keep the token secret.** The tunnel connector token lives only in `.env`,
  which is git-ignored. Don't bake it into the compose file or commit it.

---

## Optional: FlareSolverr

Some sites sit behind Cloudflare's own anti-bot challenge. Ladder can delegate
those to [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr). The
commented-out `flaresolverr` service in `docker-compose.yaml` mirrors the
top-level compose file. To enable it:

1. Uncomment the entire `flaresolverr:` block in `docker-compose.yaml`.
2. Uncomment the `FLARESOLVERR_HOST=http://flaresolverr:8191` line in the
   `ladder` service's environment.
3. `docker compose up -d` to apply.

Like `ladder`, FlareSolverr is reached only over the internal Docker network
(it uses `expose:`, not `ports:`), so it is never exposed to the host.
