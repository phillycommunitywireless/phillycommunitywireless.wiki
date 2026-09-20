# Repository conventions

We license our repositories **MIT**.

To add one: [Adding a license to a repository](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/adding-a-license-to-a-repository). Name the file `LICENSE`, no extension, to match the ones we have.

Find repos missing one:

```
gh repo list phillycommunitywireless --limit 60 \
  --json name,licenseInfo,isArchived \
  --jq '.[] | select(.isArchived==false) | "\(.name) \(.licenseInfo.key // "NONE")"'
```

## See also

- [[Deploy Previews]]
- [[Reviewing a Pull Request]]
