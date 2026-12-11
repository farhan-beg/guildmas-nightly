# Naughty or Nice

December 11, 2026 - the nightly audit.

## Nice

- No pull requests merged since 2026-12-10
- The window was quiet: only the nightly digest commit arrived, which the audit skips
- Top-level files clean in the todo scan: .gitignore, .lastrun, CHANGELOG-GUILDMAS.md, LICENSE, README.md and droid-settings.json

## Naughty

- .github/workflows/nightly.yml:50 - # TODO: rotate the Nebius key before it expires, this repo runs on a personal BYOK key
- origin/experiment/old-idea - last commit 2026-09-25
