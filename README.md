# skryzhevskyi.com

Personal static website for Dmytro Skryzhevskyi (`index.html`, `portrait.webp`, and self-hosted fonts in `/fonts/`) served by Caddy on a Hetzner VPS.

## Deployment

Static files are deployed to `/root/skryzhevskyi.com/` on the target server (mounted into `/srv/skryzhevskyi.com` inside the Caddy container). No container restart is required when updating `index.html` or `portrait.webp`.

### GitHub Actions Secrets

Configure the following repository secrets under **Settings -> Secrets and variables -> Actions**:

- `HETZNER_HOST` — target server IP or hostname
- `HETZNER_SSH_PORT` — SSH port (e.g. `22`)
- `HETZNER_USER` — SSH user (e.g. `root`)
- `HETZNER_SSH_KEY` — private SSH key

### Manual Upload

```bash
scp -P <port> -i <path-to-private-key> ./index.html ./portrait.webp <user>@<host>:/root/[skryzhevskyi.com/](https://skryzhevskyi.com/)