# Naughty or Nice

December 26, 2026 - the nightly audit.

## Nice

- No PRs merged since December 25, 2026
- No non-digest commits landed in the window; the last five were f0888fc, 2a76dc6, 31476a9, 8ec7c0b, ddc7071, all December 9, 2026
- Clean top-level files: CHANGELOG-GUILDMAS.md, LICENSE, README.md, droid-settings.json, .gitignore, .lastrun

## Naughty

- .github/workflows/nightly.yml:50 - TODO: rotate the Nebius key before it expires, this repo runs on a personal BYOK key
- origin/experiment/old-idea - last commit 2026-09-25
