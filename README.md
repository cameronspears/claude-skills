# claude-skills

[Claude Code](https://claude.com/claude-code) skills I build and use. Each one takes a job I care about, sets a high bar for it, and checks the result against that bar instead of trusting the first draft.

| Skill | What it does |
| --- | --- |
| [**ship**](ship) | Takes one task from idea to live site on its own: builds it, proves it works, lands it with weft, watches the deploy, checks the live page, and rolls back if it breaks. |

## Install

```bash
git clone https://github.com/cameronspears/claude-skills ~/claude-skills
mkdir -p ~/.claude/skills && ln -s ~/claude-skills/ship ~/.claude/skills/ship
```

Run `git pull` in `~/claude-skills` to update. The skill's README has its requirements and how to use it.

## License

MIT. See [`LICENSE`](LICENSE).
