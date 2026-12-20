---
name: lead411-exports
description: "List Lead411 export jobs and check the status of a specific export. Use when the user wants to see recent exports, check whether an export is ready, or inspect export progress."
user-invocable: true
argument-hint: list exports or export job ID
---

# Lead411 Exports

List recent Lead411 export jobs or check the status of a specific export job based on the user's request.

## Examples

- Lead411 exports list my recent exports
- Lead411 exports check status of export 12345

## Behavior

**Tool selection:**
- User wants to see recent or all export jobs → list_export_jobs
- User wants the status of a specific export job → check_export_status

**ID resolution:**
- If an export job ID is already visible in prior conversation context, reuse it directly.
- If the user asks to check a specific export without an ID, call list_export_jobs first so they can pick the right job.

## Output format

For a list of exports, present a table:
Job ID | Name / Type | Status | Created Date | Record Count

For a single export status check, present:
Job ID:   [ID]
Status:   [Pending / Running / Completed / Failed]
Records:  [Count if available]
Details:  [Any status message returned by the tool]

## Constraints
- Never fabricate export job IDs, counts, or statuses
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
