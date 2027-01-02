# Naughty or Nice

January 2, 2027 - the nightly audit.

## Nice

- No PRs merged since January 1, 2027
- Only the nightly digest commit 38c65c1 landed in the window; no other presents to unwrap
- Clean top-level files: CHANGELOG-GUILDMAS.md, LICENSE, README.md, droid-settings.json, .gitignore, .lastrun, prompts/

## Naughty

- .github/workflows/nightly.yml:50 - TODO: rotate the Nebius key before it expires, this repo runs on a personal BYOK key
- origin/experiment/old-idea - last commit 2026-09-25
