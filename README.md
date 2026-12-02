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

The preset has no Terraform-specific rule. Repos such as atlas generate
`infra/main.tf` from `infra/config.ts` (and CI regenerates it before
`terraform init`), so a Renovate edit to the file is overwritten. Others keep a
hand-written `infra/main.tf` that should keep getting provider updates, so a
shared rule on that path would be wrong.

A repo that generates the file sets `rangeStrategy` to `in-range-only` for it in
its own `renovate.json`:

```json
{
  "packageRules": [
    {
      "matchManagers": ["terraform"],
      "matchFileNames": ["infra/main.tf"],
      "rangeStrategy": "in-range-only"
    }
  ]
}
```

Renovate then never rewrites the constraint in `main.tf`, but still updates
`infra/.terraform.lock.hcl` within the existing range
([`rangeStrategy`](https://docs.renovatebot.com/configuration-options/#rangestrategy),
[`matchFileNames`](https://docs.renovatebot.com/configuration-options/#packagerulesmatchfilenames)).
Don't use `"enabled": false`: `matchFileNames` also matches the lock file, and a
disabled package file loses its lock file updates too.

Provider floors for generated files live in the generator
(`@unstable-studios/terraform` in echo-libs).
