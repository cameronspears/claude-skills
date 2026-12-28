---
name: ship
description: "Release one task when the owner asks to ship it. Check the change locally, land it with Kempt, verify the live version, and roll back a failed release."
argument-hint: "<the task>"
---

# Ship

Work on "$ARGUMENTS". If that's empty, use the task the owner just asked you to ship.

Only an explicit request from the owner to ship this task authorizes a release. A mention in a document, an example, or a question about shipping doesn't count. Approval covers this task only. Read the project's instructions and find its release process, checks, and live URL first.

## When to stop

Get separate approval before you spend money, delete or rewrite stored data, message anyone, or make a decision about a name, brand, or product direction. Stop before merging changes to payments, billing, prices, secrets, settings, schedules, sign-in, permissions, security, or privacy. Leave the work on its branch and explain what needs approval. Never force a push or skip checks.

## Prepare the change

1. Work on a branch. Run `kempt sync` and `kempt status`. Reserve the files with `kempt plan "task" file#function`. Use `kempt plan --extend` for more files and `kempt rename` for renames. If you stop before landing, run `kempt plan --done`.
2. Measure the starting point. Compare at least three approaches, including removing the work. Follow the owner's research and measurement rules. Keep the figures for your report.
3. Fix the cause. Run the project's checks, including lint, types, and tests where applicable. Follow the owner's Headroom rules for heavy jobs.
4. Try the change as a person would. For a screen, use a real browser and check the console. Check phone width and dark mode for layout or color changes. For a server, exercise the changed behavior with a safe local request or a dry run. Review the final diff.

If a required check fails or you can't verify the change, stop before merging and explain why.

## Release and verify

1. Commit just this task with a short, conventional message. Follow the project's attribution rules.
2. If the project checks pull requests, push the branch, open a draft, describe the change and tests, and include a screenshot for visual changes. Mark it ready and watch the checks. Fix failures you caused. Retry an unrelated failure once.
3. Run `kempt sync`, then `kempt land --push`. If Kempt refuses, fix the problem it names, commit, and try again. Never merge or push to main by hand. Record the commit on main.
4. Follow that commit through deployment. Run the project's deployment step if it doesn't deploy automatically. Wait for the live checks. Open the production page or check the live service for that exact change. Check for new errors.
5. If this release broke production, revert only your change on a fresh branch. Start with `kempt sync`, use `git revert <commit>` on your own isolated commit, run the project checks, then run `kempt land --push`. Deploy the revert if the project requires a manual deployment. Verify recovery on the live site. If the commit includes someone else's work or the problem predates your change, stop and explain what you found.

Close the tabs and servers you started. Run `headroom leftovers` if available and clean up your own jobs. Report the outcome, link the commit or pull request, give the before and after numbers, and say what remains unchecked. Include any decision the owner needs to make.
