# renovate-config

Shared [Renovate](https://docs.renovatebot.com/config-presets/) presets.

## Presets

| Preset | Use |
|---|---|
| `github>brpaz/renovate-config` | Base policy for every repo |
| `github>brpaz/renovate-config:node` | Base + Node runtime and React groups |
| `github>brpaz/renovate-config:nuxt` | Node + Nuxt core and Vue groups, `pnpmDedupe` |
| `github>brpaz/renovate-config:astro` | Node + Astro and Tailwind groups |
| `github>brpaz/renovate-config:go` | Base + Go modules rules |

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>brpaz/renovate-config:go"]
}
```

## Base policy

- `config:best-practices`, runs on weekends, 10 concurrent PRs, no hourly limit.
- 3 day release age; 7 days for Docker images, which are never automerged.
- Monthly automerged lock file maintenance.
- `*_VERSION` variables in GitHub workflows are updated when a `# renovate: datasource=… depName=…` comment is above them.
- Digest, pin and lock file updates skip the release age: they have no release timestamp, so the `renovate/stability-days` check would stay pending. Node presets keep the release age for lock file maintenance and have the package manager enforce it.
- Non-major updates share one automerged PR. Non-major Docker image updates share one PR. Presets may group some packages separately.
- Major updates are created from the Dependency Dashboard, are not automerged, and request review from and assign `brpaz`.
- Vulnerability alerts (OSV included) are titled `fix(security): …`, labelled `security` and assigned to `brpaz`.

## Validate

```sh
npx --yes --package renovate -- renovate-config-validator --strict default.json node.json astro.json nuxt.json go.json
```

## Not covered

Devenv: Renovate has no devenv manager (its Nix manager reads only `flake.lock`), so `devenv.lock` and `devenv.yaml` inputs are updated with `devenv update`.
