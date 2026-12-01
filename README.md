# renovate-config

Shared [Renovate](https://docs.renovatebot.com/config-presets/) presets.

## Presets

| Preset | Use |
|---|---|
| `github>brpaz/renovate-config` | Base policy for every repo |
| `github>brpaz/renovate-config:lockfile` | Monthly lock file maintenance |
| `github>brpaz/renovate-config:node` | Base + lockfile + Node, React, TypeScript rules |
| `github>brpaz/renovate-config:go` | Base + Go modules rules |

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>brpaz/renovate-config:go"]
}
```

## Base policy

- `config:best-practices`, Monday schedule, 5 concurrent PRs.
- 3 day release age; 7 days for Docker images, which are never automerged.
- Digest, pin and lock file updates skip the release age: they have no release timestamp, so the `renovate/stability-days` check would stay pending.
- Non-major dev dependency and GitHub Actions updates are grouped and automerged.
- Major updates are not automerged and request review from and assign `brpaz`.
- Vulnerability alerts (OSV included) are labelled `security` and assigned to `brpaz`.

## Validate

```sh
npx --yes --package renovate -- renovate-config-validator --strict default.json lockfile.json node.json go.json
```
