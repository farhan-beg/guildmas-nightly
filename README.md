# guildmas-nightly

Every night a GitHub Action wakes up a Droid
on a key I pay for myself.

Nebius DeepSeek, BYOK.
No Factory credits in the loop.

Droid reads this repo, then writes two files back:

- CHANGELOG-GUILDMAS.md
  merged PRs and recent commits, wrapped in tinsel
- NAUGHTY-OR-NICE.md
  every open todo and fixme comment,
  plus every branch that has gone quiet for a month

It also bumps the date in .lastrun,
which is the window the next night starts from.

The workflow commits all of it into main.
So the proof is sitting right there:
runs/ has the raw nightly logs,
and the Actions tab has the history.

The model lives in droid-settings.json,
the instructions in prompts/digest.md,
the schedule in .github/workflows/nightly.yml,
and the key in a repo secret called NEBIUS_API_KEY.

## run it by hand

    gh workflow run nightly.yml

Then watch it:

    gh run list --workflow nightly.yml
    gh run view --log

Built for Factory's 12 Days of Guildmas,
the 'Twas the Night stop.
https://factory.com/guildmas/stops/d
