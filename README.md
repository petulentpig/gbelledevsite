# Gypsy Belle theme

Source of truth for the Shopify theme on **The Gypsy Belle Boutique**
(`thegypsybelle.com`, admin domain `0f5ded-4.myshopify.com`).

The theme code lives in [`theme/`](theme). GitHub Actions move it between
environments:

| Branch    | Environment     | Shopify target                          | Workflow |
|-----------|-----------------|-----------------------------------------|----------|
| `develop` | dev (lower)     | Unpublished **Gypsy Belle DEV** theme   | `deploy-dev.yml` runs on every push |
| `main`    | live (upper)    | The published theme                     | `deploy-live.yml` runs on merge, after approval |

## Day-to-day flow

1. Branch from `develop`, make changes in `theme/`, open a PR into `develop`.
   Theme Check runs on the PR.
2. Merge it. The dev theme updates automatically; the run summary has the
   preview link.
3. When dev looks right, open a PR from `develop` into `main`. Besides Theme
   Check, a **live drift** check makes sure nobody has edited the live theme in
   the Shopify editor since `main` was last synced.
4. Merge it. The **Deploy to live** run waits for approval in the Actions tab.
   On approval it saves a backup of the current live theme (kept 90 days as a
   run artifact) and pushes `theme/` to the live theme.

`config/settings_data.json` (colors, fonts, logo and other global editor
settings) is never pushed to live from git. Edit those in the Shopify editor.

## Theme editor changes

Anyone can still customize the live store in the Shopify theme editor. The
**Sync from live store** workflow runs nightly (3 AM Eastern) and opens a
`sync/from-live` PR into `main` whenever live differs from the repo. Merge it,
then merge `main` back into `develop` so dev stays current.

## Rolling back

Re-run **Deploy to live** on an earlier commit of `main` (Actions, Deploy to
live, Run workflow), or download the `live-theme-backup-*` artifact from the
run that caused the problem and push it with the Shopify CLI.

## One-time setup

1. In Shopify admin, install the **Theme Access** app and create a password
   for GitHub. It is emailed to the store owner.
2. In GitHub, Settings, Secrets and variables, Actions, **Secrets** tab: add
   `SHOPIFY_CLI_THEME_TOKEN` with the Theme Access password. The store
   (`0f5ded-4.myshopify.com`) and dev theme id (`195136749849`) are built into
   the workflows; set the `SHOPIFY_STORE` or `SHOPIFY_DEV_THEME_ID` variables
   only to override them.
3. Settings, Environments: create `production` with yourself as a required
   reviewer, and `dev` with no rules.
4. Settings, Actions, General: allow GitHub Actions to create pull requests.
5. Run **Sync from live store** once and merge its PR to import the live
   theme, then create `develop` from `main`.

Using a separate Shopify development store instead of a dev theme only needs
`SHOPIFY_DEV_STORE` (variable) and `SHOPIFY_DEV_CLI_THEME_TOKEN` (secret) on
the `dev` environment.
