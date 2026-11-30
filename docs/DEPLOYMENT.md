# Deployment

World Observatory runs on the Vercel Hobby project `world-observatory`.
Its production URL is <https://world-observatory.ericzwierzynski.dev> (also
<https://world-observatory.vercel.app>). The custom domain is a DNS-only
Cloudflare CNAME to Vercel.

## Architecture

`Browser → Vercel (Next.js pages + /api/metrics function) → public data sources`

Vercel builds the Next.js app from the repository root. The page ships with the
bundled snapshot in `app/data/metrics-snapshot.json`. The browser then calls
`/api/metrics`, a Node.js serverless function that refreshes the dataset from
public sources through `app/lib/providers.ts`. It falls back to the snapshot
when a refresh fails. The app needs no database, authentication, storage, API
keys, or environment variables.

## Deployment workflow

Vercel is connected to `ericshark/world-observatory` with production branch
`main`. Pushes to `main` build and deploy to production. GitHub Actions
(`.github/workflows/ci.yml`) runs the dependency audit and production build on
pushes and pull requests to `main`. CI and Vercel run at the same time, so
check both.

Check build logs and the active commit on the Vercel project's Deployments
page. To roll back, promote the previous production deployment (`vercel
rollback` or Instant Rollback in the dashboard).

## Maintenance

After a release, load the production URL. Then check that the map draws, a
metric switch recolors it, a country selection shows rankings and trends, and
`/api/metrics` returns JSON. To refresh the bundled snapshot, run
`pnpm data:refresh` and commit the result.

Limits: Vercel Hobby function and bandwidth limits apply. If the public sources
are unreachable, the dashboard shows the bundled snapshot. There is no recurring
cost.
