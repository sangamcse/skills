# skills

Two skills for AI coding agents, in the plain [Agent Skills](https://agentskills.io) format
(a folder with a `SKILL.md`).

| Skill | What it does |
| --- | --- |
| [`coding`](skills/coding/SKILL.md) | A style for writing, refactoring and reviewing code: low complexity and easy to read, not fewer lines. |
| [`peer-review`](skills/peer-review/SKILL.md) | A way of reviewing a pull request or branch: check the problem, trace beyond the diff, verify every finding, post only when asked. |

## Install

With the [`skills`](https://github.com/vercel-labs/skills) CLI, which supports many agents:

```sh
npx skills add sangamcse/skills
```

Or by hand: copy the folders under `skills/` into the directory your agent reads skills from
(for example `~/.claude/skills/` or `~/.agents/skills/`).

If your agent has no skill support, point it at the `SKILL.md` file from its instructions file
(such as `AGENTS.md`).

`peer-review` works on its own, and uses `coding` when both are installed.

## License

[MIT](LICENSE)
