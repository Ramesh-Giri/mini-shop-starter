# Close the loop

Follow docs/WORKFLOW.md. Show commands first and ask before creating or changing anything on GitHub. Never approve or merge on the student's behalf.

1. Identify N from the task branch or ask for the issue and PR numbers. Confirm the repository and run `gh pr view PR -R OWNER/REPO --json state,mergeCommit,closingIssuesReferences,baseRefName,url`. Require MERGED into main with the right issue. Check `gh issue view N -R OWNER/REPO --comments` for earlier reports and avoid duplicate DONE comments.
2. Require a clean `git status --short`. Run `git switch main`, `git pull --ff-only origin main` and `git rev-parse HEAD`. Match the full ID to mergeCommit.oid. If main advanced, verify `git merge-base --is-ancestor MERGE_ID HEAD` succeeds and use the PR's full merge ID. Stop if unverified.
3. Show the final issue comment starting with `DONE: <full commit id>` followed by the WORKFLOW.md report with STATUS: done, names, blank line, changes, PR link, test evidence and remaining checks. After permission post with `gh issue comment N -R OWNER/REPO --body-file -`. Verify the issue closed, move its card to Done if needed using WORKFLOW.md and report the verified links. Flag any mismatch.
