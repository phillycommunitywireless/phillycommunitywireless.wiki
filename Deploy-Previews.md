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

Netlify's configuration lives only in its dashboard, not in any repository. One past use: redirecting an old address to the docs site with a branch that holds only a `netlify.toml` catch-all redirect, deployed as production and then locked so later pushes don't undo it.

Setting up previews on a new site: [Render](https://render.com/docs/preview-environments) · [Netlify](https://docs.netlify.com/site-deploys/deploy-previews/).

## See also

- [[Repo Conventions]] · [[Reviewing a Pull Request]]
