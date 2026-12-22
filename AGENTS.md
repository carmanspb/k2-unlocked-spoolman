# K2 Unlocked Spoolman agent instructions

Start with the [shared K2 Unlocked agent instructions](https://github.com/carmanspb/k2-unlocked/blob/develop/AGENTS.md). Use the sibling `../k2-unlocked/AGENTS.md` when its checkout belongs to `carmanspb/k2-unlocked` and reflects the current `develop` guidance.

- Verify that `origin` identifies `carmanspb/k2-unlocked-spoolman` and `upstream` identifies `Donkie/Spoolman`.
- Keep `Upstream_Spoolman` for pristine syncs from upstream `master`. Merge upstream updates into `develop` through a PR.
- Base K2 Unlocked work on `develop` and use the shared task branch naming and PR rules. Target the dependency branch for stacked changes.
- Promote `develop` to `main` through an owner-merged PR with a merge commit. Keep the branch rules in [`.github/rulesets/`](.github/rulesets) aligned with GitHub.
- Run the relevant checks in [Spoolman CI](.github/workflows/ci.yml). The required `Spoolman CI` check covers lint, builds, backend tests, browser tests, and multi-architecture smoke tests.
