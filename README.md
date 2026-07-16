# renovate-config

Shared Renovate policy preset for all YendiGB repos. Each repo onboards with a `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>YendiGB/renovate-config"]
}
```

Policy (`default.json`): non-major updates grouped into one PR; patch/minor automerge only when the repo has passing CI checks (no CI = the PR waits for manual merge); majors never automerge and get the `major` label. Change the policy here once — every repo inherits it on its next Renovate run.
