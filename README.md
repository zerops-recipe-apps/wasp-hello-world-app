# Wasp Hello World Recipe App

<!-- #ZEROPS_EXTRACT_START:intro# -->
A minimal [Wasp](https://wasp.sh/) full-stack application — React client, Node.js API, PostgreSQL, and a Prisma query — deployed on [Zerops](https://zerops.io) as separate static and API services.
<!-- #ZEROPS_EXTRACT_END:intro# -->

Used within [Wasp Hello World recipe](https://app.zerops.io/recipes/wasp-hello-world) for [Zerops](https://zerops.io) platform.

⬇️ **Full recipe page and deploy with one-click**

[![Deploy on Zerops](https://github.com/zeropsio/recipe-shared-assets/blob/main/deploy-button/light/deploy-button.svg)](https://app.zerops.io/recipes/wasp-hello-world?environment=small-production)

![wasp cover](https://github.com/zerops-recipe-apps/wasp-hello-world-app/blob/main/docs/cover-wasp.svg)

## Integration Guide

<!-- #ZEROPS_EXTRACT_START:integration-guide# -->

### 1. Adding `zerops.yaml`

The main application configuration file you place at the root of your repository. It tells Zerops how to build, deploy, and run your Wasp app.

Wasp deploys as **two production services** from one repo:

- `prod-client` — builds the React SPA (`wasp build` + `vite build`) and serves static assets via Nginx.
- `prod-api` — runs the bundled Node.js server from `.wasp/out/server/bundle/` and applies Prisma migrations on deploy.

```yaml
# yaml-language-server: $schema=https://api.app-prg1.zerops.io/api/rest/public/settings/zerops-yaml-json-schema.json
# The 'prod-client' setup builds the Wasp React SPA for Nginx serving.
# The 'prod-api' setup runs the bundled Node.js server with Prisma migrations.
# The 'dev' setup deploys full source code for live development via SSH.
zerops:
  # Production client: compiles the Wasp React SPA into static
  # assets for Nginx. Requires REACT_APP_API_URL at build time so
  # the bundle points at the co-deployed API service.
  - setup: prod-client
    build:
      base: nodejs@24
      buildCommands:
        - npm install --min-release-age=0
        - npx wasp install
        - npx wasp build
        - npm run build:client
      envVariables:
        RUNTIME_APP_ENV: production
        # Wasp client key ← project value store API_URL (set once in import.yaml).
        REACT_APP_API_URL: ${API_URL}

      deployFiles:
        # Strip build/ prefix — index.html + assets become the Nginx docroot.
        - .wasp/out/web-app/build/~

      cache:
        - node_modules

    run:
      base: static

  # Production API: bundle via scripts/bundle-server.sh, clean deploy tree
  # (prepare-api-deploy.cjs — same idea as nextjs-ssr migrate.cjs / nestjs dist+node_modules).
  - setup: prod-api
    build:
      base: nodejs@24
      os: ubuntu
      buildCommands:
        - NPM_CONFIG_PRODUCTION=false NPM_CONFIG_ENGINE_STRICT=false NPM_CONFIG_AUDIT=false npm install --min-release-age=0
        - npx wasp install
        - npx wasp build
        - node scripts/patch-api-root.cjs
        - cp -R migrations/. .wasp/out/db/migrations/
        - sh scripts/bundle-server.sh
        - node scripts/prepare-api-deploy.cjs
        - test -f .zerops/deploy/.wasp/out/server/bundle/server.js
        - test -d .zerops/deploy/.wasp/out/server/node_modules/@wasp.sh/lib-auth
        - test -d .zerops/deploy/node_modules/prisma

      deployFiles:
        - .zerops/deploy/~

      cache:
        - node_modules

    deploy:
      readinessCheck:
        httpGet:
          port: 3001
          path: /auth/me

    run:
      base: nodejs@24
      os: ubuntu
      initCommands:
        # Separate execOnce keys — migrate and seed must both run once per deploy.
        - zsc execOnce ${appVersionId}-migrate --retryUntilSuccessful -- node scripts/migrate-prod.cjs
        - zsc execOnce ${appVersionId}-seed --retryUntilSuccessful -- node scripts/seed-demo-user.cjs
      ports:
        - port: 3001
          httpSupport: true
      envVariables:
        NODE_ENV: production
        PORT: 3001
        DATABASE_URL: postgresql://${db_user}:${db_password}@${db_hostname}:${db_port}/${db_dbName}
        APP_DB_NAME: ${db_dbName}
        JWT_SECRET: wasp-zerops-hello-world-demo-jwt-v1
        # Wasp runtime keys ← project value store (APP_URL / API_URL in import.yaml).
        # Do not self-reference (${WASP_SERVER_URL}) — that never resolves.
        WASP_SERVER_URL: ${API_URL}
        WASP_WEB_CLIENT_URL: ${APP_URL}
      start: sh -c 'cd .wasp/out/server && NODE_ENV=production node --enable-source-maps bundle/server.js'

  # Dev setup: deploys full source so a developer or agent can SSH
  # in and run `wasp start` (client :3000, server :3001).
  - setup: dev
    build:
      base: nodejs@24
      os: ubuntu
      buildCommands:
        - npm install --min-release-age=0
        - npx wasp install
      deployFiles: ./
      cache:
        - node_modules

    run:
      base: nodejs@24
      os: ubuntu
      ports:
        - port: 3000
          httpSupport: true
        - port: 3001
          httpSupport: true
      envVariables:
        DATABASE_URL: postgresql://${db_user}:${db_password}@${db_hostname}:${db_port}/${db_dbName}
        APP_DB_NAME: ${db_dbName}
      start: zsc noop --silent
```

### 2. Environment variables

Set these at the **project** level in your recipe `import.yaml` as a value store (not Wasp runtime key names). `zerops.yaml` maps them into the app:

| Import variable | Mapped in `zerops.yaml` | Purpose |
|-----------------|-------------------------|---------|
| `API_URL` | `REACT_APP_API_URL` (prod-client build), `WASP_SERVER_URL` (prod-api) | Public API URL (port 3001) |
| `APP_URL` | `WASP_WEB_CLIENT_URL` (prod-api) | Public SPA URL (hostname `app`) |

Keep them at the project level, because both services read them. `envVariables` on a single service in `import.yaml` are kept as well, but only that service sees them.

Demo login (seeded on deploy): **username** `demo`, **password** `demo-zerops1`. The home page requires auth; unauthenticated users are redirected to `/login`.

The API service receives `DATABASE_URL` from `${db_*}` placeholders and runs `migrate-prod.cjs` plus `seed-demo-user.cjs` on deploy. If the API returns 502, verify `APP_URL` and `API_URL` exist on the project (re-import `import.yaml` env if needed).

### 3. Local development

```bash
npm install --min-release-age=0
npx wasp install
npx wasp start db   # optional local Postgres via Wasp
npx wasp db migrate-dev
npx wasp db seed seedDemoUser
npx wasp start      # client :3000, server :3001 — sign in with demo / demo-zerops1
```

Production build locally:

```bash
export DATABASE_URL='postgresql://user:pass@localhost:5432/wasp'
wasp build
REACT_APP_API_URL='http://localhost:3001' npm run build:client
```
<!-- #ZEROPS_EXTRACT_END:integration-guide# -->
