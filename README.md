# guildmas-nightly

Every night a GitHub Action wakes up a Droid
on a key I pay for myself.

Nebius DeepSeek, BYOK. No Factory credits in the loop.
I already had the key lying around from poking at
deepseek pricing anyway, and a nightly run costs me
fractions of a cent, so it was an easy call.

Droid reads this repo and writes two files back:

- CHANGELOG-GUILDMAS.md
  merged PRs and recent commits, wrapped in tinsel
- NAUGHTY-OR-NICE.md
  every open todo and fixme comment,
  plus branches that have gone quiet for a month

It writes two dates in .lastrun too:
the window start, then the run date.
The next night starts from that run date.
Same-day reruns keep the original window.

The workflow commits all of it to main,
so the proof just sits there:
runs/ holds the raw logs, even when the digest fails,
named by UTC date, Actions run ID and a unique suffix.
Reruns never overwrite an old log,
the Actions tab has the history.

The model lives in droid-settings.json,
the instructions in prompts/digest.md,
the schedule in .github/workflows/nightly.yml,
and the key in a repo secret called NEBIUS_API_KEY.

## run it by hand

    gh workflow run nightly.yml

then watch it:

    gh run list --workflow nightly.yml
    gh run view --log

Built for Factory's 12 Days of Guildmas,
the 'Twas the Night stop.
https://factory.com/guildmas/stops/d
