# app-identity-smoke

Smoke-test fixture for the `tcovert-c137[bot]` GitHub App identity
workflow. **This repo is not application code** — it exists solely as
a permanent target for validating that the bot push + human approval
loop works end-to-end on a real GitHub repo with realistic branch
protection.

## What the smoke proves

The repo has branch protection on `main`:

- `required_approving_review_count: 1`
- `enforce_admins: true` (admin override is *not* available, even for
  the repo owner)
- `dismiss_stale_reviews: true`

This means that to land a commit on `main`, the workflow must:

1. Open a PR from a branch
2. Have a *non-author* reviewer approve it
3. Click merge

Since `enforce_admins` is on, owner privileges don't bypass the rule.
If commits were pushed/PR'd by `sahuagin`, no approver would be
eligible (the author can't approve their own PR), and the merge would
be impossible without disabling protection. The point of the App
identity is to make the **PR-author** a distinct bot (`tcovert-c137
[bot]`), so the human (`sahuagin`) can legitimately approve and
merge.

## How a smoke iteration runs

Driven by the wrappers at `~/.local/bin/` on the development host:

```sh
export BOT_IDENTITY=tcovert-c137

bot-jj new -m "smoke: <what-this-iteration-tests>"
# ... edit something ...
bot-jj describe -m "smoke: <final-message>"

jj bookmark create smoke-<topic>-<date> -r @
bot-jj git push --bookmark smoke-<topic>-<date> --allow-new

bot-gh pr create --base main --head smoke-<topic>-<date> \
    --title "..." --body "..."
```

The push goes via an HTTPS credential helper that mints a fresh
1-hour installation token for the App; the PR is opened by the App's
bot identity; `sahuagin` reviews and approves; merge succeeds without
admin override.

## What lives in this repo's commit history

Just smoke markers from individual validation iterations. Don't read
them as application content — the commit message is the testable
content. Bot-authored commits prove the App-identity push path is
exercised; merges land only after `sahuagin`'s approval is recorded
on the PR.

## Related context

- Memory `c4876500` — full setup state: App ID, install ID, bot user
  ID, secrets path, mint script path
- Memory `d8a29eb3` — wired-repos catalog with the per-repo
  configuration recipe (HTTPS pushurl + credential helper, in both
  `.git/config` for git repos and colocated jj checkouts)
- `~/src/claude-personal/scripts/bot-jj` / `bot-gh` — the wrapper
  scripts that enforce identity application (or fail-fast when
  `BOT_IDENTITY` isn't set)

## What this repo is NOT

Not a place to commit anything you care about persisting. Branches
get created and deleted continuously as iterations run. The only
durable artifact is `main`, and `main`'s primary purpose is to be the
branch the smoke iterations PR into.
