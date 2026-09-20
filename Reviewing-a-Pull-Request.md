# Reviewing a pull request

Every PR against the website, docs, or map gets a live preview, so you don't need to build locally.

## Finding the preview URL

Works even when the preview link isn't shown on the PR page. Get the deployment ID:

```bash
gh api repos/phillycommunitywireless/<repo>/deployments \
  --jq '.[] | select(.environment | test("PR #<number>")) | .id'
```

Then the URL:

```bash
gh api repos/phillycommunitywireless/<repo>/deployments/<id>/statuses \
  --jq '.[] | "\(.state) \(.environment_url)"'
```

Take `environment_url` from the `success` entry. `failure` means the preview build broke.

## Two things specific to our repos

**Anything under `themes/`** affects every page on the site, not just the one you were looking at.

**Production runs a pinned older Hugo.** A page that renders empty in a newer local Hugo is usually a version difference, not a broken branch — check the version in the [build workflow](https://github.com/phillycommunitywireless/phillycommunitywireless/blob/master/.github/workflows/main.yml).

## See also

- [[Deploy Previews]] · [[Repo Conventions]]
