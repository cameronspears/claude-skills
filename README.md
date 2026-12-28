# Claude skills

**The standalone project is retired.** Its only skill, [Ship](https://github.com/cameronspears/claude-md/tree/main/ship), now lives with the instructions it uses in [claude-md](https://github.com/cameronspears/claude-md).

## Keep your own instructions

If you already have `~/.claude/skills/ship`, move that folder or link outside the skills folder first. Keep it as a backup. Install [Kempt](https://github.com/cameronspears/kempt#try-it), then run the following commands.

```sh
git clone https://github.com/cameronspears/claude-md.git
cd claude-md
./install.sh --ship-only
```

Start a new Claude Code session. The installer leaves your `CLAUDE.md` alone. Keep the new checkout in place because the skill links to it.

Existing links to [the last standalone copy](ship/SKILL.md) still work. Future updates go to claude-md.

[MIT license](LICENSE)
