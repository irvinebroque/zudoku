---
title: Cloudflare Workers
zuplo: false
---

[Cloudflare Workers](https://developers.cloudflare.com/workers/) serves your Zudoku documentation as
[Static Assets](https://developers.cloudflare.com/workers/static-assets/) on Cloudflare's global
network, with clean URLs, custom 404 pages, Git-connected builds, and optional server-side logic if
you need it later.

## Prerequisites

To deploy your site to Cloudflare Workers you will need:

- A Cloudflare account
- Node.js (latest LTS or active release)
- The [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/)

Install `cf` globally (or invoke it with `npx cf@latest`):

```bash
npm install --global cf@latest
```

## Deploy with the Cloudflare CLI

Build the static version of your Zudoku documentation first so the `dist` directory exists:

```bash
npm run build
```

Then run `cf init .` in your project root to automatically detect `dist` and set up the project:

```bash
cf init .
```

`cf init .` detects the built static site, installs `cf` as a dev dependency,
adds a `deploy` script to `package.json`, and generates
[`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/).

Preview the built site locally with Zudoku:

```bash
npx zudoku preview
```

Sign in and deploy to Cloudflare:

```bash
cf auth login
cf deploy ./dist
```

Because Zudoku builds static HTML files into `dist`, run `npm run build` before `cf deploy ./dist`
whenever your documentation changes (or update your `deploy` script in `package.json` to
`"npm run build && cf deploy ./dist"`). If you don't need custom Worker settings, you can skip
`cf init .` and deploy the built directory directly.

When `cloudflare.config.ts` is present, `cf deploy ./dist` applies its Worker name and `assets`
settings. Otherwise, it names the Worker after the `name` field in `package.json`.

## Custom 404 page

Zudoku generates prerendered HTML files for every page along with `dist/404.html`. Cloudflare
Workers serves clean URLs (such as `/quickstart` from `quickstart.html`) automatically, and you can
configure `cloudflare.config.ts` to serve Zudoku's `404.html` with a real `404` HTTP status instead
of an empty 404 response:

```ts title="cloudflare.config.ts"
import { defineConfig } from "cf/config";

export default defineConfig({
  worker: {
    name: "my-zudoku-docs",
    compatibilityDate: "2026-11-27",
    observability: {
      enabled: true,
    },
    assets: {
      notFoundHandling: "404-page",
    },
  },
});
```

Avoid setting `notFoundHandling: "single-page-application"` for Zudoku static sites, as falling back
unknown paths to `index.html` returns HTTP `200` (a soft 404) instead of `404`.

> Note: Set `"type": "module"` in `package.json` (the default for `create-zudoku`) so Node.js
> loads `cloudflare.config.ts` as an ES module without warnings.

## Git integration with Workers Builds

Use [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) to automatically build
and deploy your documentation whenever you push to GitHub or GitLab:

1. Run `npm run build` and `cf init .` locally, then commit `cloudflare.config.ts` and the updated
   `package.json` and lockfile.
2. In the Cloudflare dashboard, go to **Workers & Pages** → **Create application** and connect your
   GitHub or GitLab repository.
3. Configure the build settings:
   - **Build command**: `npm run build`
   - **Deploy command**: `npx cf deploy ./dist`
   - **Preview command** _(optional)_: `npx cf previews deploy ./dist`
4. Select **Save and Deploy**.

Make sure the Worker name in the Cloudflare dashboard matches `worker.name` in
`cloudflare.config.ts`.

## Deploy from GitHub Actions

To deploy from CI, add `cf` as a dev dependency (included when you run `cf init .`), commit
`cloudflare.config.ts`, and add `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` as repository
secrets. For token setup and options, see the
[Use `cf` in CI](https://developers.cloudflare.com/cf/ci/) guide.

```yaml title=".github/workflows/deploy.yml"
name: Deploy to Cloudflare Workers

on:
  pull_request:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v6
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run build
      - run: npx cf deploy ./dist --dry-run
      - if: github.event_name == 'push'
        run: npx cf deploy ./dist
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

Pull requests run `npx cf deploy ./dist --dry-run` without needing Cloudflare credentials, and
pushes to `main` deploy the built `dist` directory.

## Accurate Last Modified Dates

If you have enabled the [`showLastModified`](/docs/configuration/docs#showlastmodified) option,
Zudoku reads Git history to determine each page's last modified date. Shallow clones can produce
inaccurate dates for pages that have not changed recently:

- **GitHub Actions**: set `fetch-depth: 0` on `actions/checkout` (shown above).
- **Workers Builds**: prefix your build command to fetch full history before building:

```bash
if [ "$(git rev-parse --is-shallow-repository)" = true ]; then git fetch --unshallow; fi
npm run build
```
