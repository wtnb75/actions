# node deps update action

update pnpm-lock.yaml and make PR

With pnpm workspaces, set `working-directory` to the workspace root.
`pnpm update` updates `catalog:` versions only with pnpm 10.12.0 or later.


## example

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: wtnb75/actions/node@main
    - id: nodeupdate
      uses: wtnb75/actions/nodeupdate@main
      with:
        github-token: value  # github token
        working-directory: value  # directory containing pnpm-lock.yaml (the workspace root for pnpm workspaces)
        test-args: value  # if set, run `pnpm run &lt;args&gt;` after update; PR is skipped when it fails. omit this entirely for repos with no matching script
        reviewers: value  # comma or newline separated GitHub usernames to request as PR reviewers
        branch: value  # PR branch name
```

# Inputs

| Name | Description | Default | Required |
|------|-------------|---------|----------|
| github-token | github token | ${{ github.token }} | False |
| working-directory | directory containing pnpm-lock.yaml (the workspace root for pnpm workspaces) | . | False |
| test-args | if set, run `pnpm run &lt;args&gt;` after update; PR is skipped when it fails. omit this entirely for repos with no matching script | n/a | False |
| reviewers | comma or newline separated GitHub usernames to request as PR reviewers | ${{ github.repository_owner }} | False |
| branch | PR branch name | chore/update-deps | False |
