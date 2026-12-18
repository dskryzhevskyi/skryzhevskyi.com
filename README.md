# skryzhevskyi.com

[Personal website of Dmytro Skryzhevskyi](https://skryzhevskyi.com/), served by Caddy on a Hetzner VPS.

## Deployment

A push to `main` runs [Deploy static site](.github/workflows/deploy.yml). The workflow copies these files from the repository root to `/root/skryzhevskyi.com/` on the VPS.

| Path | Contents |
| --- | --- |
| `index.html` | Homepage |
| `portrait.webp` | Profile photo |
| `robots.txt` | Crawler rules and sitemap location |
| `sitemap.xml` | Canonical homepage URL |

Caddy mounts this directory at `/srv/skryzhevskyi.com`. Static file updates require no container restart. Uploads overwrite matching files and leave other files on the server in place.

## GitHub Actions secrets

In **Settings → Secrets and variables → Actions**, add the following repository secrets.

| Secret | Value |
| --- | --- |
| `HETZNER_HOST` | Server IP address or hostname |
| `HETZNER_SSH_PORT` | SSH port, typically `22` |
| `HETZNER_USER` | SSH user with write access to the deployment directory |
| `HETZNER_SSH_KEY` | Private SSH key for that user |

The workflow uses `ssh-keyscan` on each run. This accepts the host key presented at connection time without independently verifying the server identity.

## Manual upload

Run from the repository root in Bash. Set the host, user and port to the values above and set `KEY_PATH` to the local private key file.

```bash
scp -P "${HETZNER_SSH_PORT:-22}" -i "${KEY_PATH:?Set KEY_PATH}" \
  ./index.html ./portrait.webp ./robots.txt ./sitemap.xml \
  "${HETZNER_USER:?}@${HETZNER_HOST:?}:/root/skryzhevskyi.com/"
```

## Verify the deployment

Open the [homepage](https://skryzhevskyi.com/) and check the portrait. Confirm that [robots.txt](https://skryzhevskyi.com/robots.txt) returns plain text and [sitemap.xml](https://skryzhevskyi.com/sitemap.xml) returns XML listing the homepage.

Submit `https://skryzhevskyi.com/sitemap.xml` in Bing Webmaster Tools and Google Search Console once the file is publicly accessible.
