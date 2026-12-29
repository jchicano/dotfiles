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

## Monitoring & logs

- **[Uptime Kuma](https://uptime.kuma.pet/)** — MIT, self-hosted monitoring tool with a fancy UI: uptime checks for HTTP(s), TCP, ping, DNS, push and Docker containers, certificate info, status pages, and notifications to many services. Repo: [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma).

  `docker run -d --restart=always -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:2`

  Then open http://localhost:3001.
- **[Dozzle](https://dozzle.dev/)** — MIT, lightweight real-time log viewer for containers (Docker, Swarm and Kubernetes) in the browser. Repo: [amir20/dozzle](https://github.com/amir20/dozzle).

  `docker run -d --name dozzle --volume=/var/run/docker.sock:/var/run/docker.sock -v dozzle_data:/data -p 8080:8080 amir20/dozzle:latest`

  Then open http://localhost:8080.
