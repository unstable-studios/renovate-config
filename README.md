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
