# Example requests for autonomous development

Use these examples as patterns. Adapt the wording to the user's language. The times, limits, and permissions in each example apply only to that request.

## Start with one command

> $autshift

This direct command asks the coordinator to find the agreed project plan, create worker chats, and assign tasks. The coordinator chooses the number of chats, model, and reasoning level for each task. If there is no plan, it offers to draft one. If several plans fit, it asks which one to run. Once the plan is agreed, it offers a report time and begins work while the user decides.

## Get an update at a specific time

> $autshift Report at 06:00 UTC+3.

If work is still in progress at 06:00, the coordinator sends a short summary and continues the plan. If work finishes early, it sends one final report at 06:00. To skip interim reports, say “Only report when you're done.”

## Agree on a plan first

> $autshift I want to prevent duplicate orders when someone submits a form twice. Propose a plan first and wait for my approval.

## Run an overnight shift

> $autshift Complete the required items in the iteration plan. Start with data loss during import. Use up to three worker chats at once. You may commit locally on the `next` branch. Do not push or access the production database. Send a summary and a link to the build at 06:00 UTC+3. Keep the workers running after the update. Stop by 08:00 UTC+3.

## Diagnose without making changes

> $autshift Follow the agreed build diagnosis plan in this chat only. Read existing logs without running new builds or making changes. Separate measured delays from hypotheses.

## Resume after a pause

> $autshift Resume yesterday's import work in this project. Check the branches and running jobs first so you don't duplicate work. Today you may change only the validator and its tests. Prepare the result for local verification without publishing.

## Prepare a brief only

> $autshift Draft an overnight assignment for the Export section of the plan. Identify work that can run in parallel, how to verify the result, and any permissions we may need. Do not start anything yet.
