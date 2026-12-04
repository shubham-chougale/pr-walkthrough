# Demo: pr-walkthrough on a real pull request

Tested on a public PR (7 files, +64 -8): `https://github.com/ShubhamChougale01/pr-walkthrough/pull/1`.
Prompt used: `Walk me through https://github.com/ShubhamChougale01/pr-walkthrough/pull/1`

Result: checks passed (125 words, about 55 s estimated), audio 50.6 s, the player ran all 4 beats with **0 warnings**, and the read-only guard blocked 69 non-GET requests (GitHub telemetry).

| # | Beat | Screenshot |
|---|---|---|
| 1 | Title card: "I've analyzed PR #1. Let me walk you through it." | ![title card](demo/01-title-card.png) |
| 2 | Description page: the section is highlighted; the PR gives no reason, so the narration says so | ![description](demo/02-description-highlight.png) |
| 3 | Files page: cursor moves to `.github/workflows/ci.yml`, the added lines are boxed, captions at the bottom | ![file highlight](demo/03-file-highlight-cursor.png) |
| 4 | Next file: the version ranges in `requirements.txt` are boxed while the narrator names the risk | ![requirements](demo/04-requirements-highlight.png) |
| 5 | Summary card: "Look first at ci.yml, then requirements.txt" | ![summary](demo/05-summary-card.png) |

## The flow, step by step
1. `prepare.py <PR link>` fetches the PR and scans the changed lines (2 s) and prints the fact sheet.
2. Claude writes `pr_script.md`, `plan.json` and `pr_claims.md` from the fact sheet. Every finding has a file and line behind it.
3. `finish.py <draft> --check` validates claims, topics, word count and seconds.
4. The user approves once.
5. `finish.py <draft> --approved` makes the audio, writes `walkthrough/v1/` and plays it in the browser.
