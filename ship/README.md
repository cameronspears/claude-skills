# ship

A [Claude Code](https://claude.com/claude-code) skill that takes one task from idea to live site while you're away. Type `/ship <the task>` and Claude builds it, proves it works, lands it on main, watches the production deploy, checks the live page, and rolls back if it broke something.

## Why it exists

"Done" usually means "it builds". Here it means a person could use it on the live site. Since you aren't watching, the skill raises the bar instead of lowering it: Claude is the reviewer, the tester and the person on call.

## What it does

1. **Build.** On a branch, never on main. It measures where things start, borrows from the best work it can find, and aims for 100x, not 10%.
2. **Prove it.** It runs the project's lint, type checks and tests. Then it uses the change the way a person would, in a real browser, at phone width and in dark mode. Last, it reviews its own diff.
3. **Land.** `weft land --push`, every time. [weft](https://github.com/cameronspears/weft) puts agents' work on main one at a time and runs the checks first, so several agents can ship from one repo without breaking each other.
4. **Watch.** It waits for the production deploy, then opens the changed page on the live site and checks it works.
5. **Roll back.** If production breaks, it reverts at once instead of fixing forward, and confirms the site is back to normal.
6. **Report.** A few plain lines: what changed, before → after numbers, what isn't checked, and anything you need to do.

## Where it stops and asks

Some things wait for a person, however sure Claude is. It stops before merging, and leaves the work on a branch, if the task touches money, data that can't come back, messages to people, secrets and settings, sign-in and security, privacy, or a taste call like a product name. It never force-pushes or skips checks.

## Install

```bash
git clone https://github.com/cameronspears/claude-skills ~/claude-skills
mkdir -p ~/.claude/skills && ln -s ~/claude-skills/ship ~/.claude/skills/ship
```

It assumes [weft](https://github.com/cameronspears/weft) is installed. [Headroom](https://github.com/cameronspears/headroom) is optional and keeps heavy builds from swapping a 16 GB Mac. It's written to pair with [claude-md](https://github.com/cameronspears/claude-md), which has the moonshot loop and the rules it refers to as "the owner's rules".
