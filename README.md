# session-teacher

A Claude skill that turns Claude into a rigorous tutor. Instead of explaining a chunk of work once and moving on, it teaches incrementally, makes you restate your understanding, quizzes you, and refuses to wrap up until you've actually demonstrated that you get it.

Good for: understanding a bug fix, a feature, a refactor, an unfamiliar codebase, or a design decision you only half-followed.

Based on a teacher prompt going around from the Anthropic team, repackaged as a portable skill.

## What it does

- Teaches one stage at a time, confirming mastery before moving on
- Asks you to restate your current understanding first, then fills the gaps
- Keeps a running checklist covering the problem, the solution, and the broader impact
- Drills into the *why*, not just the *what* and *how*
- Quizzes you with open-ended and multiple-choice questions, answer hidden until you commit
- Supports `eli5` / `eli14` / `elii` (explain like I'm five / fourteen / an intern)
- Won't end the session until every checklist item is demonstrably understood

## Install

### Claude Code

Clone it into your skills directory:

```bash
git clone https://github.com/apxxrv/session-teacher.git ~/.claude/skills/session-teacher
```

Or for a single project only:

```bash
git clone https://github.com/apxxrv/session-teacher.git .claude/skills/session-teacher
```

The skill itself lives in `session-teacher/SKILL.md`. If you cloned the whole repo, point your skills dir at that subfolder, or just copy it:

```bash
cp -r session-teacher ~/.claude/skills/
```

### Claude.ai

Upload the `session-teacher` folder under Settings to Capabilities to Skills (paid plans).

## Use it

Say something like:

> teach me what we just built and quiz me until I actually get it

> walk me through this PR and don't let me off the hook

> I don't really understand why this works, explain it properly

## License

MIT. See [LICENSE](LICENSE).
