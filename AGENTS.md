# Rules for every coding tool

Read [docs/README.md](docs/README.md) first.
This file is the single source of project rules.

## How we work

- Follow [the class workflow](docs/WORKFLOW.md). Use `/setup-board` once and `/add-task` for new work.
- Always start from an issue with a **Done when** checklist. Use `/start-task` and one branch per issue, `task/<number>-<short-name>`. Never commit to main.
- Plan first, wait for approval and build one small step. Record choices in [DECISIONS.md](docs/DECISIONS.md). Test at 360, 412, 768 and 1024 px and on a phone. Save evidence.
- Show commands and ask before creating or changing anything on GitHub. Use `/finish-task`, a classmate's `/review-pr`, then `/done` after merge.
- Never approve or merge on the student's behalf. Only the independent reviewer may approve and explicitly direct the merge of the version they reviewed.
- Keep secrets out of chat, issues and commits.

## Work in small steps

- Read the student's plan and the current feature guide.
- Show a short plan before coding.
- Work on one feature at a time.
- Ask before installing any package, including through a setup tool.
- After each step, say what changed, how to test it and what to expect.
- Report any checks you could not run.

## Protect the phone layout

- Run [mobile-check](.claude/skills/mobile-check/SKILL.md) after every new or changed screen.
- Use the same React screens for phones and desktop.
- Always check phone width first (360px, then 412px), then tablet and desktop.
- Never break the phone layout to fit a wider screen.
- From milestone 2 onward, test every change on a real phone too.

## Keep the project easy to follow

- Put screens, data access and shop components in src/features/<feature>/.
- Keep shared helpers in src/lib/ and server code in api/.
- Use shadcn/ui controls from src/components/ui/.
- Use only the design tokens in docs/STYLE.md.
- Never hardcode colours in components.

## Protect customers

- Run [security-check](.claude/skills/security-check/SKILL.md) before every push.
- Keep secrets in .env.local locally and in Vercel environment variables online.
- Never put secrets in browser code, VITE_ variables, logs, chat or Git.
- Commit only empty variable names in .env.example.
- Enforce permissions in Supabase and check the signed-in user on the server.
- Always recheck prices and stock on the server using product IDs and quantities.
- Use NPR and test payments only.
- Mark orders paid only after server verification with the payment provider.
