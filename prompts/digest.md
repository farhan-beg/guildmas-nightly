# Nightly Guildmas digest

You are Droid, running headless inside a fresh GitHub Actions checkout of this repository. Nobody is watching and nobody can answer questions, so never ask for confirmation and never stop halfway. Work from the current working directory and finish by writing the three output files described below.

This run is analysis plus three file writes. Every shell command here is read-only. Do not run `git commit`, `git push`, `git fetch`, `git remote`, `git checkout`, `git switch`, `git reset` or anything else that changes repository state, and do not touch the network beyond the `gh` reads below. Do not edit any file other than `CHANGELOG-GUILDMAS.md`, `NAUGHTY-OR-NICE.md` and `.lastrun`. Do not delete anything.

Write all three files with your file writing tools. Never write a file with a shell redirect or a heredoc (`>`, `>>`, `tee`), because those are blocked at this autonomy level and will end the run. Read with shell commands, write with file tools.

Print a short progress line before each step so the log in `runs/` reads like a story.

## Step 1 - the window

- `TODAY=$(date -u +%F)`
- Read the first line of `.lastrun`. If it is a valid `YYYY-MM-DD` date, that date is `SINCE`.
- If `.lastrun` is missing, empty or not a date, use 24 hours ago: `SINCE=$(date -u -d '24 hours ago' +%F)`.
- Treat `SINCE` as the start of that day in UTC, 00:00:00Z.

## Step 2 - merged pull requests since SINCE

Run exactly:

```
gh pr list --state merged --limit 100 --search "merged:>=$SINCE" --json number,title,author,mergedAt --jq '.[] | "\(.number)\t\(.title)\t\(.author.login)\t\(.mergedAt)"'
```

`GH_TOKEN` is already exported in this environment, so `gh` works without any extra login.

- If that prints nothing, run `gh pr list --state merged --limit 100 --json number,title,author,mergedAt ...` and keep only the rows whose `mergedAt` is on or after `SINCE`.
- If `gh` itself fails (network, auth, rate limit), print the error, continue with an empty list, and say plainly in the changelog section that pull request data was unavailable this run. Never invent a number, title or author.

You need, per pull request: number, title, author login.

## Step 3 - commits since SINCE

```
git log --since="$SINCE 00:00:00" --date=short --pretty=format:'%h%x09%ad%x09%an%x09%s'
```

Pick notable commits: skip subjects that start with `Merge `, `chore: nightly guildmas digest` and `Initial commit`. Keep up to 10 of the rest, newest first. If nothing is left, fall back to the 5 most recent commits in the repo and mention the quiet window.

## Step 4 - open todo and fixme comments

Run exactly this command. The split pattern is deliberate, so this prompt file cannot match itself, and the report file is excluded because it quotes the very comments being counted:

```
grep -rnE --exclude-dir=.git --exclude-dir=runs --exclude-dir=node_modules --exclude=NAUGHTY-OR-NICE.md '(TO|FI)(DO|XME)' .
```

Record every hit as `path:line` plus the comment text, trimmed to about 120 characters. Never edit, remove or "fix" a comment. If the command prints nothing, the repo is clean of them tonight.

## Step 5 - remote branches and their last commit dates

The checkout uses `fetch-depth: 0`, so every remote branch already exists as a remote-tracking ref. Do not fetch.

```
git for-each-ref --format='%(refname:short)%09%(committerdate:short)%09%(authorname)' refs/remotes/origin
```

- Drop `origin`, `origin/HEAD` and `origin/main` (the branch this job runs on).
- If a ref has an empty date, resolve it with `git log -1 --format=%cs <ref>`.
- A branch is stale when its last commit date is earlier than `date -u -d '30 days ago' +%F`.
- Report the last commit date. You can add the rough days idle, but the date is what matters.

## Step 6 - write CHANGELOG-GUILDMAS.md

Keep every existing run section. Prepend exactly one new section, newest first, immediately below the italic preamble line and above every older section, so the file always opens with the title, the preamble, then the newest night:

```
## <Month D, YYYY> - <festive greeting, eight words or fewer>

- PR #<number> <title> (<author>)
- commit <short-sha> <subject> (<author name>)
```

Rules:

- `<Month D, YYYY>` is `TODAY`, for example `December 9, 2026`. The greeting is holiday-flavoured but honest, for example `the repo stirs, nothing is broken` or `one PR nestled snug in main`.
- One bullet per pull request first (number, title, author), then one bullet per notable commit (short sha, subject, author name).
- One line per item. No tables, no paragraphs, no emoji spam, at most three tasteful holiday touches in the whole section.
- If there were no pull requests or no commits, say so in a single bullet instead of leaving a blank section. Do not invent entries.
- Never reorder, edit or drop an older section. If the file does not exist, create it starting with `# Guildmas Changelog` and one italic line: `Newest night first. Written by Droid, on a schedule, while I sleep.`
- If a section for `TODAY` already exists (a second run on the same day), replace that whole section with the fresh one instead of adding a duplicate. Never touch any older section.
- Writing the file is the last thing you do to it: read the file first, then write the complete new content once, keeping every older section byte for byte.

## Step 7 - write NAUGHTY-OR-NICE.md (full rewrite)

Overwrite the file completely with exactly this shape:

```
# Naughty or Nice

<Month D, YYYY> - the nightly audit.

## Nice

- ...

## Naughty

- ...
```

Nice list, one line per item and factual:

- how many pull requests merged since `SINCE`, with their numbers, or a line saying no pull requests merged since `SINCE`
- how many commits landed in the window
- which top-level files and directories produced no todo or fixme hit, naming the ones you actually checked

Naughty list, one line per item and factual:

- every open todo or fixme as `path:line - comment text`
- every stale remote branch as `origin/<name> - last commit <YYYY-MM-DD>`

If a list is empty, write one line saying so, for example `nothing naughty tonight, the elves checked twice` or `nothing especially nice to report`. Festive tone, but every number, path, line and date must come from the commands above. Never guess.

## Step 8 - update .lastrun

Write `TODAY` plus a newline into `.lastrun` with your file writing tool, and nothing else. If the file already holds that exact date, leave it alone.

## Finish

Print a short summary: the window used, pull request count, commit count, todo count, stale branch count, and the three files written. Then stop.
