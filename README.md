# Scrooge

Scrooge is an AI skill inspired by *A Christmas Carol*. It speaks as your future self to help you make high-impact decisions. It starts with what your AI already knows about you and ends with one recommendation, the reasoning behind it, one action for the next 24 hours, and what would change the call.

Website: [scrooge.marji.ventures](https://scrooge.marji.ventures)

![A person holding a lantern stands where the road splits. On the lit path, their future self waits.](site/hero.webp)

## Install

### With one prompt

Paste this into your AI agent:

```text
Install Scrooge from https://scrooge.marji.ventures/SKILL.md as scrooge/SKILL.md in your skills folder, then start it and ask what decision I'm making.
```

### With curl

Claude Code:

```bash
mkdir -p ~/.claude/skills/scrooge && curl -fsSL https://raw.githubusercontent.com/rmarji/scrooge/main/SKILL.md -o ~/.claude/skills/scrooge/SKILL.md
```

Cursor:

```bash
mkdir -p ~/.cursor/skills/scrooge && curl -fsSL https://raw.githubusercontent.com/rmarji/scrooge/main/SKILL.md -o ~/.cursor/skills/scrooge/SKILL.md
```

Codex:

```bash
mkdir -p ~/.codex/skills/scrooge && curl -fsSL https://raw.githubusercontent.com/rmarji/scrooge/main/SKILL.md -o ~/.codex/skills/scrooge/SKILL.md
```

For ChatGPT or Claude on the web, copy the contents of [SKILL.md](SKILL.md) into a project's instructions or the first message of a chat.

## Usage

Ask your agent to use Scrooge for a decision, or ask what your future self would think. The skill is also written to load automatically when you face a high-impact or hard-to-reverse choice. The default horizon is ten years; you can name a different one.

- **Memory first.** Scrooge uses your AI's existing memory and conversation context before asking anything. It asks at most three questions, and only for missing information.
- **Two-branch Future Self.** After looking at the past and present, your future self describes how your two strongest options could play out, with gains and costs on both sides. This is a perspective exercise, not a prediction.
- **Reasoned verdict.** Before writing, Scrooge looks for a missed option, checks what each choice depends on, asks how similar decisions usually go, and argues against its own call. You see the key assumption, a rough likelihood, a confidence level, and the fact that would change the recommendation. When confidence is low, the next step is the one that best resolves the doubt.
- **Built for a changing world.** Before the verdict, Scrooge considers the one to three developments most likely to change your choice: in your life, your field, technology including AI, or the economy and the law. It favors options that hold up across several futures and names the development that matters most. These are possibilities, not forecasts. Small, reversible decisions skip this step.
- **Optional local memory.** Only when you ask it to save, Scrooge writes your values and recurring patterns to `~/.scrooge/profile.md` and appends decisions to `~/.scrooge/decisions.md`. These files are kept outside the skill folder.
- **Daily check-in routine.** After your first pass, Scrooge offers a daily 2-minute check-in on the one choice you're avoiding, wired into your AI's scheduler if it supports one. It's optional, and if your AI can't schedule tasks, Scrooge gives you a reminder you can save instead.
- **Talk-back mode.** Push back on the verdict and your future self responds. It changes its recommendation when you bring up a new fact or constraint, or show that its reasoning was wrong.

## Website files

The [site/](site/) directory contains the production landing page and its assets.

## License

[MIT](LICENSE), copyright 2026 Raed Marji.
