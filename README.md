# skryzhevskyi.com

Open index.html locally to preview. The portrait and orbit are separate WebP files.
The page uses the site's existing self-hosted Inter files under /fonts/ when present and falls back to system fonts. The deployment does not delete or replace the server's font directory.

For an existing repository, copy index.html and orbit.webp into the root. Keep the existing portrait.webp, robots.txt and sitemap.xml. In .github/workflows/deploy.yml add orbit.webp to the file check and ./orbit.webp to the scp command. A sample workflow is included. Check the diff against the current workflow before merging. A push to main triggers deployment.

The included workflow uses the existing HETZNER_HOST, HETZNER_USER, HETZNER_SSH_PORT and HETZNER_SSH_KEY secrets. It uploads the site files to /root/skryzhevskyi.com/.
