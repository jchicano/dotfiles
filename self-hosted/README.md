# Self-hosted

Cross-platform apps I run in Docker (homelab / servers).

## Docker management

- **[Dockhand](https://dockhand.pro/)** — Modern self-hosted Docker management UI (containers, stacks, multiple environments, Git-based stack deployments, activity log). Free tier for homelabs: SQLite by default, runs on a Raspberry Pi 4, zero telemetry, free SSO/OIDC; paid licenses add RBAC, LDAP/AD and compliance audit logging. Docs: [dockhand.pro](https://dockhand.pro/).

  ```bash
  docker run -d --name dockhand --restart unless-stopped \
    -p 3000:3000 \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v dockhand_data:/app/data \
    fnsys/dockhand:latest
  ```

  Then open http://localhost:3000. Note: mounting `docker.sock` gives it full control of the host's Docker.

## Networking

- **[Headscale](https://headscale.net/)** — Open source, self-hosted implementation of the Tailscale control server, compatible with the official Tailscale clients. Scoped to a single tailnet, for personal use or small organizations. BSD-3-Clause. Official installs: .deb packages for Debian/Ubuntu (recommended), standalone binaries, or the container image `docker.io/headscale/headscale`. Docs: [headscale.net](https://headscale.net/).

## Deployment

- **[Coolify](https://coolify.io/)** — Open-source (Apache-2.0), self-hostable platform for deploying apps, databases and 360+ one-click services on your own servers (VPS, bare metal, Raspberry Pi or an old Linux laptop) over SSH; an alternative to Heroku, Netlify and Vercel. Deploys from Git or Docker images with auto-deploy, PR previews, automatic HTTPS, backups and monitoring; REST API, CLI and MCP server. Optional managed Coolify Cloud. Repo: [coollabsio/coolify](https://github.com/coollabsio/coolify). Install on the server: `curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash`.

## Databases & backends

- **[Supabase](https://supabase.com/)** — Open-source (Apache-2.0) backend platform built on Postgres, an alternative to Firebase: database, authentication, file storage, realtime updates and auto-generated APIs. Hosted free and paid plans are available. When self-hosting with Docker Compose, you must set secure passwords and keys first and handle your own maintenance and backups. Repo: [supabase/supabase](https://github.com/supabase/supabase). Install: follow the [Docker self-hosting guide](https://supabase.com/docs/guides/self-hosting/docker); on Debian/Ubuntu and RHEL-family Linux servers, `curl -fsSL https://supabase.link/setup.sh | sh` starts the setup.

## Hosting

- **[Cloudflare Pages](https://www.cloudflare.com/products/pages/)** — Free hosting for static sites on Cloudflare's global network: deploy from a Git repo, upload prebuilt assets, or use the command line; includes preview deployments, custom domains and optional Pages Functions. Free plan: requests to static assets are free and unlimited; 500 builds per month (one at a time), 20,000 files per site, 25 MiB per file, 100 custom domains per project and 100 projects per account. Functions requests share the Workers free quota of 100,000 per day. Cloudflare now [recommends Workers](https://developers.cloudflare.com/workers/static-assets/get-started/) for new static sites and full-stack applications. Docs: [Pages limits](https://developers.cloudflare.com/pages/platform/limits/).

## Monitoring & logs

- **[Uptime Kuma](https://uptime.kuma.pet/)** — MIT, self-hosted monitoring tool with a fancy UI: uptime checks for HTTP(s), TCP, ping, DNS, push and Docker containers, certificate info, status pages, and notifications to many services. Repo: [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma).

  `docker run -d --restart=always -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:2`

  Then open http://localhost:3001.
- **[Dozzle](https://dozzle.dev/)** — MIT, lightweight real-time log viewer for containers (Docker, Swarm and Kubernetes) in the browser. Repo: [amir20/dozzle](https://github.com/amir20/dozzle).

  `docker run -d --name dozzle --volume=/var/run/docker.sock:/var/run/docker.sock -v dozzle_data:/data -p 8080:8080 amir20/dozzle:latest`

  Then open http://localhost:8080.

- **[Beszel](https://beszel.dev)** — MIT, lightweight self-hosted server monitoring: a central hub (web dashboard) collects metrics from an agent on each system, with CPU, memory, disk, network, temperature and GPU history, per-container Docker/Podman stats, S.M.A.R.T. disk health, alerts, multi-user support and automatic backups. Repo: [henrygd/beszel](https://github.com/henrygd/beszel).

  `docker volume create beszel_data && docker run -d --name beszel --restart=unless-stopped --volume beszel_data:/beszel_data -e APP_URL=http://localhost:8090 -p 8090:8090 henrygd/beszel`

  Then open http://localhost:8090 and add an agent to each system you want to monitor ([hub](https://beszel.dev/guide/hub-installation) and [quick start](https://beszel.dev/guide/getting-started) guides).
