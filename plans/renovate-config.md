# Add Renovate config

Add a `renovate.json` so Mend Renovate skips its onboarding PR and uses our settings.

1. Extend `config:recommended`.
2. Add a regex custom manager that tracks the `remote_theme` version
   (`mmistakes/minimal-mistakes@x.y.z`) in `_config.yml` against GitHub tags.
3. Keep Renovate PRs quiet: limit concurrent PRs.
