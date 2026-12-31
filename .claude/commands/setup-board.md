# Set up Mini Shop

Follow docs/WORKFLOW.md, including its exact card commands. Show the student the commands first. Ask and wait before creating or changing anything on GitHub. Never approve or merge on the student's behalf.

1. Run `gh auth status` without showing tokens. If signed out, stop for the student to run `gh auth login`. If project scope is missing, tell them to run `gh auth refresh -s project` themselves. Wait and recheck. Confirm the account and repository. Check existing projects and issues, including closed ones (`gh issue list -R OWNER/REPO --state all --limit 1000`). Reuse matching work on retries. Never reset an existing card to Todo.
2. Show the proposed board changes and get permission. If needed run `gh project create --owner @me --title "Mini Shop" --format json`. Save its number P and node ID. If not already linked, link it with `gh project link P --owner @me --repo OWNER/REPO`. Check the project's repositories and views using `gh api graphql` with `node(id:...){... on ProjectV2 { repositories(first:100){nodes{nameWithOwner}} views(first:100){nodes{name layout number}} }}`. If no BOARD view exists, get the numeric user ID with `gh api user --jq .id` and run `gh api --method POST users/USER_ID/projectsV2/P/views -f name='Mini Shop' -f layout=board`. Show the board URL.
3. Inspect Status with `gh project field-list P --owner @me --format json`. Ensure Todo, In Progress, Review and Done in that order. For missing options or spelling changes, query the field node via `gh api graphql` for `... on ProjectV2SingleSelectField { options { id name color description } }`. Show the full proposed list. Preserve existing IDs, colours, descriptions and extra options. Add Review with PURPLE and description "Waiting for a classmate" if absent. After confirmation use `gh api graphql --input -` with JSON containing this query and variables.input holding fieldId and the full singleSelectOptions list. Omit IDs only for new options. Recheck the field and refresh IDs. Stop if existing values cannot be preserved.

   ```graphql
   mutation($input: UpdateProjectV2FieldInput!) {
     updateProjectV2Field(input: $input) { projectV2Field { ... on ProjectV2SingleSelectField { id } } }
   }
   ```

4. Read docs/CONTEXT.md, docs/MILESTONES.md and the guides below. Ask about missing shop details and the signature feature. Ignore the example shop. Draft these five issues in order. Use a short goal and a **Done when** heading with separate `- [ ]` tests in each. Include the student's real products, prices and buyer where relevant.
   - Plan my shop — use STUDENT_SETUP.md. Check the three plan files, products and prices, buyer, pages, limits, colours, fonts, signature feature, removal of the example and docs/DECISIONS.md.
   - Milestone 1 — use docs/features/catalog.md for the local grid, details, prices and empty state. Save database and network checks for step 4.
   - Milestone 2 — use only step 2 of docs/features/mobile.md, including tapping a card, returning and seeing the last card on the phone.
   - Milestone 3 — include every check in docs/features/cart.md with an example NPR total.
   - Signature feature — use the closest guide and the student's own example. Ask what buyers do, what they see and what happens if they change their mind. Confirm the tests with the student.
5. Show all titles, checklists, assignment and board destination together. Wait for a clear yes. In order run `gh issue create -R OWNER/REPO --title "TITLE" --body-file - --assignee @me` with each approved body on standard input. Use each returned URL to add the card in Todo as described in WORKFLOW.md. Verify and show the actual numbers, links and first start command.
