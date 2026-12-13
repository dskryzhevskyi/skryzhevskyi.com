# skryzhevskyi.com

Personal static website for Dmytro Skryzhevskyi (`index.html`, `portrait.webp`, and self-hosted fonts in `/fonts/`) served by Caddy on a Hetzner VPS (`46.225.208.70`).

## Deployment

Static files are deployed to `/root/skryzhevskyi.com/` on the Hetzner server (`skrzpro-caddy-1` mounts `/root/skryzhevskyi.com` into `/srv/skryzhevskyi.com`). No container restart is required when updating `index.html` or `portrait.webp`.

### GitHub Actions Secrets

Configure the following repository secrets under **Settings -> Secrets and variables -> Actions**:

- `HETZNER_HOST` — server IP or hostname (`46.225.208.70`)
- `HETZNER_SSH_PORT` — SSH port (`22`)
- `HETZNER_USER` — SSH user (`root`)
- `HETZNER_SSH_KEY` — private SSH key (`hetznerblog`)

### Manual Upload (PowerShell)

```powershell
scp -i C:\Users\dskri\hetznerblog C:\_Active\Projects\skryzhevskyi.com\index.html C:\_Active\Projects\skryzhevskyi.com\portrait.webp root@46.225.208.70:/root/[skryzhevskyi.com/](https://skryzhevskyi.com/)