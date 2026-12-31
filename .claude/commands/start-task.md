# Start one issue

Follow docs/WORKFLOW.md. Show commands first and ask before creating or changing anything on GitHub. Never approve or merge on the student's behalf.

1. Require one positive issue number N from $ARGUMENTS. Run `gh issue view N -R OWNER/REPO --json number,title,body,state,assignees,url`. Confirm it is open, belongs to the student and has a **Done when** checklist. Show it.
2. Check `git status --short --branch`. Stop for unsaved changes or an unexpected remote. Choose a short lowercase name with hyphens from the title. Check local and remote branches for task/N-*. Resume the existing one if confirmed. Otherwise run `git switch main`, `git pull --ff-only origin main`, then `git switch -c task/N-short-name` with real values. Never overwrite work.
3. With permission move the card to In Progress using the WORKFLOW.md commands. Read AGENTS.md, docs/CONTEXT.md, docs/MILESTONES.md and the matching guide (STUDENT_SETUP.md for planning). Post the WORKFLOW.md in-progress issue report with branch, checks so far and remaining tests after permission.
4. Show the first small step only, the files involved and how to test it. Wait for approval before editing or installing anything.
