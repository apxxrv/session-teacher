# session-teacher

A Claude skill that turns Claude into a rigorous tutor. Instead of explaining a chunk of work once and moving on, it teaches incrementally, makes you restate your understanding, quizzes you, and refuses to wrap up until you've actually demonstrated that you get it.

Good for: understanding a bug fix, a feature, a refactor, an unfamiliar codebase, or a design decision you only half-followed.

## Origin

Based on [this prompt](https://x.com/trq212/status/1929601938046013586) shared by Thariq (@trq212) from Anthropic — originally from Suzanne, who uses it to stay in the loop with Claude and fully understand the work being done. Repackaged here as a portable, installable Claude skill.

## What it does

- **Incremental teaching** — one stage at a time, confirming mastery before moving on
- **Starts where you are** — asks you to restate your current understanding first, then fills the gaps
- **Running checklist** — tracks everything you need to understand: the problem, the solution, and the broader impact
- **Drills into the why** — not just the *what* and *how*, but the *why* beneath the why
- **Quizzes you** — open-ended and multiple-choice questions, answer hidden until you commit
- **Adjustable depth** — supports `eli5` / `eli14` / `elii` (explain like I'm five / fourteen / an intern)
- **Won't let you off the hook** — session doesn't end until every checklist item is demonstrably understood

## Install

### Claude Code

From a terminal, clone the repo and copy **only** the `teach` directory. For a global install:

```bash
git clone --depth 1 https://github.com/apxxrv/session-teacher.git
mkdir -p ~/.claude/skills/teach
cp -n session-teacher/teach/SKILL.md ~/.claude/skills/teach/SKILL.md
```

For a project-only install, run this from the project root instead:

```bash
mkdir -p .claude/skills/teach
curl -fsSL https://raw.githubusercontent.com/apxxrv/session-teacher/main/teach/SKILL.md -o .claude/skills/teach/SKILL.md
```

The final path should end in `skills/teach/SKILL.md`, with just one `teach` directory. Start a new Claude Code session and type `/teach` to check that it appears.

### Claude.ai

Upload the `teach` folder under **Settings → Capabilities → Skills** (paid plans).

## Usage

Say something like:

> teach me what we just did and quiz me until I actually get it

> walk me through this PR and don't let me off the hook

> I don't really understand why this works, explain it properly

> make sure I understand this codebase change

Or use the slash command directly: `/teach`

The skill also triggers automatically when you imply you want to learn deeply — you don't need to say "teach" explicitly.

## How it works

1. **Assesses** — asks you to restate what you currently understand
2. **Teaches** — fills gaps one stage at a time (problem → solution → broader context)
3. **Quizzes** — checks understanding with real questions, doesn't reveal answers until you commit
4. **Loops** — wrong answer = go back, find the gap, re-explain, re-quiz
5. **Exits** — only when every item on the checklist is demonstrably understood

## Credits

- Original prompt by **Suzanne** at Anthropic
- Shared publicly by [Thariq](https://x.com/trq212) (Jun 1, 2026)
- Packaged as a skill by [@apxxrv](https://github.com/apxxrv)

## License

MIT. See [LICENSE](LICENSE).
