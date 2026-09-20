# Deploy previews and hosting

## What runs where

| Repository | Production | PR previews |
|---|---|---|
| [phillycommunitywireless](https://github.com/phillycommunitywireless/phillycommunitywireless) | GitHub Pages — `master` → `gh-pages` via [Actions](https://github.com/phillycommunitywireless/phillycommunitywireless/blob/master/.github/workflows/main.yml) | Render |
| [docs](https://github.com/phillycommunitywireless/docs) | Read the Docs, project `pcwdocs` | Render |
| [pcwnetworkmap](https://github.com/phillycommunitywireless/pcwnetworkmap) | GitHub Pages | Render |

## Preview URLs

- Site — `phillycommunitywireless-previews-pr-<number>.onrender.com`
- Map — `pcwnetworkmap-previews-pr-<number>.onrender.com`
- Docs — `docs-pr-<number>-<hash>.onrender.com`

The docs URL has a random suffix, so read it off the pull request. See [[Reviewing a Pull Request]].

## Netlify

We also run Netlify. Its configuration is in the Netlify dashboard only — nothing in any repository, which is why it's written down here.

A Netlify site exists to redirect an old URL to the canonical one:

1. Create a branch containing only a `netlify.toml`, e.g. `fake-prod`.
2. Add a catch-all redirect:

   ```toml
   [[redirects]]
     from = "/*"
     to = "https://docs.phillycommunitywireless.org"
     status = 302
     force = true
   ```

3. Set that branch as the production branch in the dashboard, then deploy.
4. Lock the deploy so pushes don't undo it: **Deploys → latest deploy → Lock deploy**.
5. Set the production branch back to `main`/`master` so PR previews still work. The lock holds.

Our Netlify account is on the free plan: **300 build minutes per month**.

Setting up previews on a new site: [Render](https://render.com/docs/preview-environments) · [Netlify](https://docs.netlify.com/site-deploys/deploy-previews/).

## See also

- [[Repo Conventions]] · [[Reviewing a Pull Request]]
