---
name: ship
description: 'Ship. Take one task from start to finish without the owner: build it, check it really works, land it on main, push, watch the production deploy, check the live site, and roll back if it breaks. Use when the owner types /ship or says "ship" (or the old "full send").'
argument-hint: '<the task>'
---

# Ship

The task: "$ARGUMENTS". If that's empty, use what the owner asked for just before this in the conversation.

## What the owner has agreed to

"Ship" is the owner's go-ahead to commit, merge **this one task** to `main`, push and deploy it. It replaces the usual "check with me before deploying" for this task only. It doesn't carry over to the next task.

Everything else in the owner's rules still holds. The owner isn't watching, so the bar goes up: you are the reviewer, the tester and the person on call.

First read the project's own `CLAUDE.md` and any agent docs it points to. They name the commands (lint, type-check, tests), how it deploys and the live URL. Where they clash with this file, the project wins.

## Hard stops: ask, don't ship

Stop before merging, leave the work on its branch or as a normal PR for the owner, and say why, if the task needs any of these:

- **Money.** Payments, billing, prices, plans, or anything that charges, refunds or changes what a paying customer gets.
- **Data that can't come back.** Deleting or rewriting stored user data, or a one-way migration.
- **Messages to people.** New emails, pushes or alerts, or changes to who gets them or how often. (A wording fix in an existing message is fine.)
- **Secrets and settings.** New or changed environment variables, keys, hosting or GitHub settings, schedules, or anything that costs money to run.
- **Security and sign-in.** Auth, sessions, permissions, security headers.
- **Privacy.** What we collect about people or what the privacy policy says.
- **Taste calls the owner has to own.** Product names, brand, pricing, product direction. Ordinary design and copy choices aren't this: make the call and say what you chose.
- **Force-pushing to `main`, rewriting history or skipping checks** (`--no-verify`, `--admin` merges). Never.

If you only find out partway through, stop there, push what you have to a branch, and tell the owner.

If the task is unclear in a way that would change what you build, ask **one** short question up front, then go.

## 1. Build it

- Work on a branch, never directly on `main`. Run `weft sync` first, and `weft status` to see who else is touching what.
- Run the moonshot loop from the owner's rules: measure the baseline, borrow from the best, aim for 100x, and keep the before → after numbers for the report.
- Fix the cause, not the symptom. Think about the whole experience around the change. Remove before adding.
- Renames go through `weft rename`. Heavy builds start with `headroom check 3`; batches of jobs go through `headroom run`.

## 2. Prove it works

"Done" means checked, not just built:

- The project's lint, type-check and tests for the code you touched pass. Add tests only where the owner's rules say they earn their place.
- **Anything people can see:** run the app, open the changed screens in the built-in browser, use the change the way a person would, check the console, and check phone width and dark mode if layout or colours changed. Stop servers and close tabs after.
- **Back-end changes:** run the code path for real where it's safe (a dry run, a script, a local request).
- Review your own diff with `/code-review high --fix`, then read the final diff once more yourself.

If you can't prove it works, don't merge. Tell the owner what's unchecked.

## 3. Land it

- Commit with a conventional message (`feat(area): …`, `fix(area): …`) in plain words, ending with the attribution line.
- **If the repo runs CI on pull requests:** push, open the PR as a draft with a short plain description (what, why, how you checked, calls you made, a screenshot if visual), then `gh pr ready <n>`. Wait with one background `gh pr checks <n> --watch --fail-fast`. Fix failures you caused; after three failed rounds, hand it to the owner. Re-run an unrelated flaky failure once.
- **Every repo, CI or not:** `weft sync`, then `weft land --push`. Never `gh pr merge`, `git merge` or `git push` to `main` by hand: weft lands one agent at a time and runs the checks first. If it refuses, fix what it names, commit and land again. If a PR stays open afterwards, close it with a comment linking the commit on `main`.
- Note the commit that reached `main`.

## 4. Watch it land

- **Deploy:** find the production deploy for that commit (the Vercel tools, `vercel ls`, or the GitHub deployments API) and wait for success or failure, checking a few minutes apart.
- **Any live-site check workflow the project has:** wait on its run for that commit.
- **Your own check:** open the changed page on the live site in the built-in browser and confirm it's there and working. For back-end changes, check the runtime errors for the new deploy.

## 5. If production breaks: roll back

1. Revert straight away; don't fix forward. `git revert <commit>` on a fresh branch and land it with `weft land --push`. "Ship" covers this one revert.
2. Watch that deploy land and confirm the live site is back to normal.
3. Keep the original branch so the owner can see what went wrong.
4. Tell the owner what broke, that it's rolled back, and the likely cause.

If the live site was already broken before your change, say so instead of reverting.

## 6. Report

Send a push notification (`PushNotification`, if you have it) when it's live or when you stopped. Then a few plain lines:

- What changed, with the PR or commit link, and the proof: before → after and the multiplier.
- Clean up first: stop servers and browsers you started, then `headroom leftovers` (and `headroom clean` if it lists yours).
- That it's live and checked, or exactly what isn't checked.
- Calls you made that the owner might want to change.
- Anything the owner needs to do (usually nothing).
