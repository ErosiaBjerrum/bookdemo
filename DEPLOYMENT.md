# Deploy bookdemo

This project follows the [course deployment guide](https://3sem.kursusmaterialer.dk/toolbox/deployment-pipeline/frontend/): GitHub Actions builds `dist/` and copies it with rsync to the existing Caddy Droplet.

## API configuration

- Development: `http://localhost:7070/api/v1` from `.env.development`.
- Production: `https://bookapi.showcode.dk/api/v1` from `.env.production`.

The production hostname was supplied for this deployment; `/api/v1` is retained from the existing client. Verify that `/api/v1/books` and `/api/v1/loans` are served there. The hostname could not be resolved from the preparation environment.

Vite embeds the URL during `npm run build`. Change `.env.production` and rebuild to change the deployed API URL. These files contain public configuration only. For a local override, create an ignored `.env.development.local` with `VITE_API_URL=https://bookapi.showcode.dk/api/v1`, then restart Vite.

## One-time setup

1. Select the real frontend domain and point its DNS to the Droplet. `bookdemo.example.com` below is a placeholder.
2. Generate a dedicated deployment SSH key as described in the course guide. Install its public key in `/home/jetty/.ssh/authorized_keys` on the Droplet.
3. In `jonbertelsen/bookdemo`, add GitHub Actions repository secrets `DO_SSH_KEY` (the complete private key) and `DO_DROPLET_IP` (the Droplet IP).
4. As `jetty`, create `/home/jetty/deployment/site/bookdemo` and ensure it is writable by `jetty` and readable by Caddy.
5. Add the site block from `deployment/Caddyfile.example` to the existing Caddyfile, replacing the placeholder domain. Keep the existing backend site block.
6. Under the existing Compose Caddy service, ensure `./site:/srv` is mounted. The Compose directory is assumed to be `/home/jetty/deployment`.
7. From that directory, apply and validate the configuration:

```bash
sudo docker compose config --quiet
sudo docker compose up -d caddy
sudo docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo docker compose restart caddy
```

The host directory `site/bookdemo` maps to `/srv/bookdemo` inside Caddy. Ordinary frontend deployments do not require a Caddy restart.

In the Javalin backend, allow `http://localhost:5173` and the real frontend HTTPS origin in the CORS plugin. Include `config.bundledPlugins.enableHttpAllowedMethodsOnRoutes();`. If `anyHost()` is already configured, these origins are already allowed. Ensure authentication permits preflight requests, then rebuild and redeploy the backend if its configuration changed.

## Build and deploy

Use Node 24 (`nvm use` if you use nvm):

```bash
npm ci
npm run lint
npm run build
npm run preview
```

Preview uses the production API. To test it locally, also allow the preview origin (normally `http://localhost:4173`) in backend CORS.

Commit the configuration and workflow, then merge or push to `main`. The current preparation branch is `styling-tutorial`; it does not deploy. The workflow also supports manual execution with `main` selected. It never deploys pull requests or other branches.

The workflow writes only to `/home/jetty/deployment/site/bookdemo/`. Its rsync `--delete` option removes obsolete files in that app directory. SSH host checking follows the classroom guide; for production hardening, install a verified server host key in the runner's `known_hosts` and use strict checking.

## Verify after deployment

- Check the Actions run, open the real frontend domain over HTTPS and inspect Network requests for the production API URL.
- Verify the catalogue, login, a permitted write operation and logout.
- Inspect any `OPTIONS` preflight for allowed origin, method and headers (`Content-Type`, `Authorization`).
- Open a book detail route directly and reload it to verify the SPA fallback.
- If HTTPS or Caddy fails, inspect `sudo docker compose logs --tail=100 caddy`. Check DNS, ports 80/443, file permissions and the volume mount.

Repository preparation does not configure GitHub secrets, DNS, backend CORS or the Droplet. Complete those steps before the first deployment.
