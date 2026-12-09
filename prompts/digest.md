# nightly guildmas digest

You're Droid, running headless in a fresh Actions checkout of this repo. Nobody is watching and nobody can answer questions, so don't ask, don't stop halfway, finish the whole job and write the three files at the end.

Ground rules, most of them learned the hard way over a few broken nights:

- Read-only shell only. No git commit, push, fetch, checkout, switch or reset, nothing that changes repo state, and no network beyond the gh reads below.
- Write files with your file tools, never shell redirects or heredocs. auto low blocks those and the run dies right there. Read with shell, write with file tools.
- Only CHANGELOG-GUILDMAS.md, NAUGHTY-OR-NICE.md and .lastrun get written. Touch nothing else, delete nothing.
- Every number, path, line and date comes from the commands below. Never invent a PR, commit or branch. If a command fails, say so plainly in tonight's output and keep going with what you have.
- Print a short line before each step so the log in runs/ reads like a story.

The window:

- .lastrun holds two YYYY-MM-DD lines: the last window start (since), then the last run date (ran).
- Same-day rerun: reuse stored since. New day: start from stored ran. A single old-style line is ran, with since set to ran minus 24 hours. Missing, empty or invalid dates: 24 hours ago.
- Run this read-only calculation to get TODAY and SINCE:

```bash
TODAY=$(date -u +%F)
SINCE=$(date -u -d '24 hours ago' +%F)
valid_date() {
  [[ "$1" =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}$ ]] &&
    [[ "$(date -u -d "$1" +%F 2>/dev/null)" == "$1" ]]
}
if [[ -f .lastrun ]]; then
  mapfile -t LASTRUN < .lastrun
  if [[ ${#LASTRUN[@]} -eq 1 ]] && valid_date "${LASTRUN[0]}"; then
    RAN=${LASTRUN[0]}
    SINCE=$(date -u -d "$RAN 00:00:00 UTC -24 hours" +%F)
  elif [[ ${#LASTRUN[@]} -eq 2 ]] && valid_date "${LASTRUN[0]}" && valid_date "${LASTRUN[1]}"; then
    STORED_SINCE=${LASTRUN[0]}
    RAN=${LASTRUN[1]}
    if [[ "$RAN" == "$TODAY" ]]; then
      SINCE=$STORED_SINCE
    else
      SINCE=$RAN
    fi
  fi
fi
printf 'TODAY=%s\nSINCE=%s\n' "$TODAY" "$SINCE"
```

- The window starts at SINCE 00:00:00 UTC.

Merged PRs since SINCE:

```
gh pr list --state merged --limit 100 --search "merged:>=$SINCE" --json number,title,author,mergedAt
```

GH_TOKEN is already in the env, gh just works. If that prints nothing, list the last 100 merged without the search filter and keep the rows whose mergedAt is SINCE or later. If gh itself fails, note it in tonight's changelog section and continue with an empty list. You want number, title and author login per PR.

Commits since SINCE:

```
git log --since="$SINCE 00:00:00" --date=short --pretty=format:'%h%x09%ad%x09%an%x09%s'
```

Skip Merge commits, the nightly digest commits and Initial commit. Keep up to 10 of the rest, newest first. Window empty? Fall back to the 5 most recent commits and say the window was quiet.

Open todos:

```
grep -rnE --exclude-dir=.git --exclude-dir=runs --exclude-dir=node_modules --exclude=NAUGHTY-OR-NICE.md '(TO|FI)(DO|XME)' .
```

The pattern is split so this prompt can't match itself, and NAUGHTY-OR-NICE.md is excluded because it quotes the very comments it counts. Record each hit as path:line plus the comment, trimmed to about 120 chars. Never edit or "fix" a comment. Nothing printed means the repo is clean tonight.

Remote branches:

```
git for-each-ref --format='%(refname:short)%09%(committerdate:short)%09%(authorname)' refs/remotes/origin
```

The checkout is full history, everything is already there, don't fetch. Drop origin, origin/HEAD and origin/main. A branch is stale when its last commit is older than 30 days. Report the date, rough days idle if you want. Empty date on a ref? Resolve it with `git log -1 --format=%cs <ref>`.

CHANGELOG-GUILDMAS.md:

- Read the file first, then write the complete new content in one go. Older sections stay byte for byte, never reordered, never edited, never dropped.
- Tonight's section goes on top, right under the italic preamble, newest night first.
- Section shape:

```
## <Month D, YYYY> - <short festive line, eight words or fewer>
```

then one bullet per PR, `PR #<number> <title> (<author>)`, then one bullet per commit, `commit <sha> <subject> (<author name>)`.
- One line per item. No tables, no paragraphs. At most three holiday touches in the whole section, holiday-flavoured but honest.
- Same-day rerun replaces today's existing section instead of stacking a duplicate. Older sections are never touched.
- No PRs or commits in the window? One bullet saying so. A boring honest bullet beats a blank or made-up one.
- If the file doesn't exist yet, start it with `# Guildmas Changelog` and this italic line: `Newest night first. Written by Droid, on a schedule, while I sleep.`

NAUGHTY-OR-NICE.md, full rewrite every run:

```
# Naughty or Nice

<Month D, YYYY> - the nightly audit.

## Nice

## Naughty
```

Nice: PRs merged since SINCE with their numbers, or a line saying none, commits landed in the window, and the top-level files that came up clean in the todo grep, only ones you actually checked.
Naughty: each todo as `path:line - comment`, each stale branch as `origin/<name> - last commit <YYYY-MM-DD>`.
Empty list gets one honest line, like `nothing naughty tonight, the elves checked twice`. Festive tone, but every number, path and date is real.

.lastrun: write SINCE on the first line and TODAY on the second, each followed by a newline, nothing else. Same-day reruns keep the same SINCE, so replacing today's section never drops earlier entries from its window.

Finish by printing the window used, the PR count, commit count, todo count, stale branch count, and the three files written. Then stop.
