# Add one task

Read docs/WORKFLOW.md. Show commands first and wait for permission before creating or changing anything on GitHub. Never approve or merge on the student's behalf.

Use $ARGUMENTS as the task description. Ask if empty. Confirm the repo and board, check `gh auth status` and search `gh issue list -R OWNER/REPO --state all --search "KEYWORDS"` for duplicates. Read docs/CONTEXT.md and the matching guide. Show one short title, the buyer's goal and a **Done when** list of testable `- [ ]` items using the shop's details. Ask for missing choices.

After approval run `gh issue create -R OWNER/REPO --title "TITLE" --assignee @me --body-file -` with the agreed body on standard input. Use the returned URL with the WORKFLOW.md item-add and item-edit commands for Todo. Check the card and show the link and actual issue number.
