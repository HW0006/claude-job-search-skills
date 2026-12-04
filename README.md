# Claude Job Search Skills

Five [Claude skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) I built and use every day for my own job search. Together they cover the whole loop: **learn the role → find my files → apply → track the reply**.

They were written by talking with Claude: I describe what went wrong or what I want, and we turn it into rules. I removed my personal details for this public version. Fields like `<EMAIL>` are placeholders.

| Skill | What it does | Built because… |
|---|---|---|
| [greenhouse-apply-autofill](skills/greenhouse-apply-autofill/SKILL.md) | You send a job link. It writes a tailored resume and a warm cover letter, then fills in the Greenhouse application in the browser and **stops before Submit**. | Filling the same form 20 times is slow, and I still want the final click to be mine. |
| [job-email-watch](skills/job-email-watch/SKILL.md) | Reads job emails **literally**, answers "did I already apply?", and runs two alerts: yeses right away, rejections only at set times. | A template rejection that said "thank you for interviewing" once made me think I'd had an interview. |
| [job-board-compare](skills/job-board-compare/SKILL.md) | Pulls every application from MyGreenhouse, checks real status in Gmail, reads salary ranges off the job board, and lists the best-paying roles I haven't applied to. | I needed one honest view of where I stand, plus a check so I don't apply twice. |
| [learn-with-pictures](skills/learn-with-pictures/SKILL.md) | Teaches any topic as bilingual (English / 繁體中文) cards: a plain definition, an everyday metaphor, a picture, a practice task and a "not this" boundary. | I learn best when I can see an idea and do something with it. |
| [find-my-document](skills/find-my-document/SKILL.md) | Searches Drive, Gmail, Slack, Claude artifacts and local folders at the same time and returns the best match with a link. | "Where's that PDF?" shouldn't mean opening five apps. |

## Design rules that run through all of them

- **Never overclaim.** Resumes reword real experience; they never invent it.
- **Read-only by default.** No sending, replying, deleting or submitting. The human makes every final click.
- **Literal reading.** Report what an email says, not what we hope it means.
- **One concrete next step** at the end, not a menu.

## How to use

1. Copy a skill folder (with its `SKILL.md`) into your Claude skills, e.g. upload it at claude.ai → Settings → Capabilities → Skills, or put it in `~/.claude/skills/` for Claude Code.
2. Fill in the `<PLACEHOLDERS>` with your own details.
3. Connect what the skill needs: Gmail and Google Drive for most of them, plus the Claude desktop app's built-in browser for the Greenhouse ones.

## License

MIT, free to use and adapt.
