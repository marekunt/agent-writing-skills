# Agent Writing Skills

Two small agent skills for making AI-assisted work sound less inflated and more useful.

- **Anti-Slop** catches prose that is over-polished, corporate, generic, or held together by rhythm instead of judgment.
- **Anti-Eager Intern** cuts feedback that mainly signals diligence, caution, or helpfulness, and keeps the points that actually change the work.

These are personal, unofficial skills. They are not affiliated with OpenAI, Anthropic, GitHub, or any other agent platform.

## Compatibility

These are plain `SKILL.md` files. They are written for Codex/Claude-style local skill systems, but the instructions are simple enough to adapt to other AI tools.

## Repository Layout

```text
skills/
  anti-slop/
    SKILL.md
  anti-eager-intern/
    SKILL.md
```

## Skills

### Anti-Slop

Use when a draft sounds too AI-written, too corporate, too symmetrical, or too confident without enough substance.

Good triggers:

- `/anti-slop`
- `/human-writing`
- "make this sound less AI"
- "remove the corporate language"
- "does this prose actually say anything?"

File: [`skills/anti-slop/SKILL.md`](skills/anti-slop/SKILL.md)

### Anti-Eager Intern

Use when feedback, review notes, meeting prep, or Slack drafts are too long, too eager, too careful, or too consultant-coded.

Good triggers:

- `anti-eager-intern`
- "make this feedback sound more senior"
- "trim this review note"
- "is this useful feedback or just me proving I read it?"

File: [`skills/anti-eager-intern/SKILL.md`](skills/anti-eager-intern/SKILL.md)

## Install

Copy the relevant `SKILL.md` file into your agent's skills directory.

For Codex-style local skills, install both with:

```sh
mkdir -p ~/.codex/skills/anti-slop ~/.codex/skills/anti-eager-intern
cp skills/anti-slop/SKILL.md ~/.codex/skills/anti-slop/SKILL.md
cp skills/anti-eager-intern/SKILL.md ~/.codex/skills/anti-eager-intern/SKILL.md
```

Or install one skill:

```sh
mkdir -p ~/.codex/skills/anti-slop
cp skills/anti-slop/SKILL.md ~/.codex/skills/anti-slop/SKILL.md
```

```sh
mkdir -p ~/.codex/skills/anti-eager-intern
cp skills/anti-eager-intern/SKILL.md ~/.codex/skills/anti-eager-intern/SKILL.md
```

Adjust the destination for your tool's skill/plugin format.

## License

MIT. Use, adapt, and improve.
