# renovate-config

## npm release age

npm updates wait a day after release (`minimumReleaseAge`), as pnpm 11+
does, so CI doesn't reject a same-day version. `@unstable-studios/*` is
exempt; a repo on pnpm 11+ needs the same exemption on its side, in
`pnpm-workspace.yaml`:

```yaml
minimumReleaseAgeExclude:
  - '@unstable-studios/*'
```

Security updates don't wait: Renovate opens them right away, and pnpm may
reject one until it is a day old.

## Generated `infra/main.tf`

Terraform updates are disabled for `infra/main.tf`. Repos such as atlas
generate it from `infra/config.ts` (and CI regenerates it before
`terraform init`), so a Renovate bump to the file is overwritten. Raise a
provider floor in the generator, which for `@unstable-studios/terraform` is
the package's own provider constants.

The rule is a `packageRules` entry that matches the `terraform` manager and
the file name (see Renovate's
[`matchFileNames`](https://docs.renovatebot.com/configuration-options/#packagerulesmatchfilenames)),
not `ignorePaths`: a preset's `ignorePaths` would be easy to confuse with the
defaults `config:recommended` sets. A repo with a hand-written `infra/main.tf`
re-enables it in its own `renovate.json`:

```json
{
  "packageRules": [
    {
      "matchManagers": ["terraform"],
      "matchFileNames": ["**/infra/main.tf"],
      "enabled": true
    }
  ]
}
```
