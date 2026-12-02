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

The preset doesn't touch Terraform files. Repos such as atlas generate
`infra/main.tf` from `infra/config.ts` (and CI regenerates it before
`terraform init`), so a Renovate bump to the file is overwritten. Others keep a
hand-written `infra/main.tf` that should keep getting provider updates, so a
shared rule on that path would be wrong.

A repo that generates the file disables the `terraform` manager for it in its
own `renovate.json` (see Renovate's
[`matchFileNames`](https://docs.renovatebot.com/configuration-options/#packagerulesmatchfilenames)):

```json
{
  "packageRules": [
    {
      "matchManagers": ["terraform"],
      "matchFileNames": ["infra/main.tf"],
      "enabled": false
    }
  ]
}
```

Provider floors for generated files live in the generator
(`@unstable-studios/terraform` in echo-libs).
