# skills

Claude skills by [Dr. Ax Ali](https://draxali.substack.com).

A skill is a small, self-contained markdown file that teaches Claude how to do something specific. Drop one into a Claude project, Claude Code session, or any Claude Agent SDK surface that loads skills, and Claude will use it whenever the trigger conditions match.

## What's here

| Skill | What it does |
|---|---|
| [design-twice](skills/design-twice/) | Interviews you through every consequential design decision before you build. One question at a time, with a confident recommendation each. Produces a locked spec, an evaluation plan, and a problems log. The idea: design twice — once for product, once for engineering — so the build agent has a real brief, not a vibe. |

More to come.

## How to use a skill

**Claude Code or Claude Agent SDK.** Copy the skill folder into `~/.claude/skills/`:

```bash
cp -R skills/design-twice ~/.claude/skills/
```

Then start any Claude Code session and use a triggering verb (e.g. "design my X", "build a Y"). The skill auto-loads.

**Cowork or any project-scoped Claude surface.** Drop the skill folder into your project's `.claude/skills/` directory, or attach the `SKILL.md` to a project as a file the model can read.

**Web Claude.** Paste the contents of `SKILL.md` into a project's custom instructions or as a system message at the top of a conversation.

## Lineage

This repo follows the convention introduced by [Matt Pocock's skills repo](https://github.com/mattpocock/skills) — one skill per folder under `skills/`, with a single `SKILL.md` containing the frontmatter and the body. The `design-twice` skill in particular was inspired by Pocock's `grill-me`, then remixed with a five-phase design methodology rooted in human-computer interaction research (Wobbrock's ability-based design, Friedman & Hendry's value-sensitive design) and Ax's own Chef's Kitchen prioritization framework.

## License

MIT. See [LICENSE](LICENSE).

## Found something off?

Open an issue, or — better — open a PR. The point of putting these in the open is that they get sharper through use.
