---
name: lead411-push-to-crm
description: "Push selected contacts or companies from Lead411 into the user's connected CRM. Use when the user wants to sync qualified leads or accounts to their CRM after a search, unlock, or enrichment workflow."
user-invocable: true
argument-hint: [contact or company names, IDs, or "all results" from prior search]
---

# Lead411 Push to CRM

The records to push are specified via "$ARGUMENTS". Sync selected contacts or companies into the user's configured CRM.

## Examples

- `/lead411:push-to-crm all results`
- `/lead411:push-to-crm Jane Smith and John Doe`
- `/lead411:push-to-crm top 5 contacts to Salesforce`
- `/lead411:push-to-crm acme.com to HubSpot`

## Behavior

**Step 1 — Check CRM configuration:**
If CRM context is not already known in this conversation, call `get_configured_crm` first to confirm:
- Which CRM is connected
- Whether a default CRM is set
- CRM availability status

If no CRM is configured, stop and inform the user:
> "No CRM is connected yet. You can configure one via `/lead411:configure-crm`."

Reuse CRM context from earlier in the conversation — do not call `get_configured_crm` again if it was already fetched this session.

**Step 2 — Identify records to push:**
Resolve IDs from conversation context (prior search, unlock, or get-employee results):
- Single contact: `employee_id`
- Multiple contacts: `employee_ids` (comma-separated)
- Single company: `company_id`
- Multiple companies: `company_ids` (comma-separated)

Never fabricate IDs. If IDs are missing, ask the user to run a search first.

**Step 3 — Confirm before pushing:**
Always show a push preview and ask for explicit confirmation:
> "Ready to push [N] contact(s) to [CRM name]. This may create or update records. Confirm?"

Do not call `push_to_crm` until the user confirms.

**Step 4 — Execute push:**
Call `push_to_crm` with resolved IDs and `crm_value` (from `get_configured_crm` response).

## Output format

**Push summary after completion:**
```
CRM:      [CRM name]
Pushed:   [N] records

Results:
✓ Created:  [N]
~ Updated:  [N]
- Skipped:  [N] (duplicates)
✗ Failed:   [N]
```

For any failures, list the affected records and likely reason.

**After a successful push:**
- Confirm the records are now in CRM
- Offer to push additional records if the user has more results in context

## Constraints
- Never push without explicit user confirmation
- Never fabricate employee_id, company_id, or crm_value
- Call `get_configured_crm` at most once per conversation unless user asks to refresh CRM status
- If CRM is not configured, direct user to `/lead411:configure-crm`
- If a Lead411 tool returns an authentication error (401, "Authentication required", or an invalid/expired token), stop and ask the user to reconnect Lead411: in Claude Code run `/mcp` → `lead411` → Authenticate (or `claude mcp login lead411`); in Claude Desktop or claude.ai open Settings → Connectors → Lead411 → Connect. Never call login tools or ask for a password or API key in chat
