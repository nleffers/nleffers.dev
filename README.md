# nleffers.dev

The source of [nleffers.dev](https://nleffers.dev), Nick Leffers' portfolio site: one page with a short introduction and a list of projects, each linking out to its own repo or app.

## How it's built

Plain HTML and CSS in [`public/`](public/), with no build step:

| File                | What                                          |
| ------------------- | --------------------------------------------- |
| `public/index.html` | The page                                      |
| `public/404.html`   | Served, with a 404 status, for any other path |
| `public/styles.css` | The styles, light and dark                    |

It's served by Cloudflare Workers as static assets, with no Worker script ([`wrangler.jsonc`](wrangler.jsonc)). The Worker is attached to `nleffers.dev` as a custom domain, so Cloudflare creates the DNS record and the certificate. It isn't served on a `workers.dev` URL or on preview URLs.

## Adding a project

Add an `<li class="project">` to the list in `public/index.html`: a heading, a short description, the main technologies, and links.

## Running it locally

You'll need Node 26 (the version is in [.node-version](.node-version)).

```sh
npm ci
npm run dev            # serves the site at http://localhost:8787
npm run format:check   # Prettier, as CI runs it
```

## Deploys

[CI](.github/workflows/ci.yml) runs on every pull request and every merge to `main`: the security audit, the formatting check, and a dry-run deploy. On a merge to `main`, it then deploys. There's one environment, production, and no staging or approval: a bad change is fixed by the next merge or by `npx wrangler rollback`.

The `production` GitHub environment (deploys from `main` only) holds:

| Secret                  | What                                                         |
| ----------------------- | ------------------------------------------------------------ |
| `CLOUDFLARE_API_TOKEN`  | A token from Cloudflare's "Edit Cloudflare Workers" template |
| `CLOUDFLARE_ACCOUNT_ID` | The Cloudflare account                                       |

`www.nleffers.dev` redirects to `nleffers.dev` with a Cloudflare redirect rule, set in the dashboard: a proxied `AAAA` record for `www` pointing to `100::`, and a single redirect from `www` to the root.

## Dependencies

Dependabot keeps the two dev dependencies, Prettier and wrangler, and the workflow's actions current:

- **Alerts and security updates** are on in the repo's settings. A package with a known advisory shows up under the Security tab, and Dependabot tries to open a pull request that moves it to a fixed version.
- **Version updates** are in [`.github/dependabot.yml`](.github/dependabot.yml). npm is checked weekly, with every minor and patch update in one pull request; major versions are ignored and done by hand. GitHub Actions are checked weekly, majors included, since actions are pinned to major tags like `@v7`.

Dependabot's pull requests run the `check` job like any other; it uses no secrets. Merging one deploys, like any merge to `main`.
