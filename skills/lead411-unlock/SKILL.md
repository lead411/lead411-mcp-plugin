---
name: lead411-unlock
description: "Reveal gated contact details (direct phone, work email) for a specific Lead411 contact. Use when the user explicitly wants to unlock a contact record, reveal locked information, or access direct contact details for a high-intent prospect. Consumes 1 credit per record."
user-invocable: true
argument-hint: [employee name or employee ID from prior search]
---

# Lead411 Unlock

The contact to unlock is provided via "$ARGUMENTS". Reveal gated contact details (direct phone, work email) for a specific contact. Consumes 1 unlock credit per record.

## Examples

- `/lead411:unlock Jane Smith at Acme Corp`
- `/lead411:unlock top 3 results`
- `/lead411:unlock employee_id 987654`

## Behavior

**Requirement:** `employee_id` is required. Resolve it from:
1. A prior `search_employee_or_company_data` result in the current conversation
2. A prior `get_employee_information` result
3. Contact rows visible in Lead411 MCP UI context
4. Explicit input from the user

**Do NOT** run a new search just to obtain an `employee_id` that is already present in context.

**Name-based unlock:** If the user says "unlock [Name]" and prior search results are in context, match the name (and company if needed) to the correct row and call `unlock_employee_record` with that `employee_id`.

**Multiple matches:** If two contacts share the same name in context, list the candidates and ask the user to confirm which one before unlocking.

**Credit warning:** Always surface a clear confirmation before calling the tool:
> "Unlocking [Name] at [Company] will consume 1 credit. Confirm?"

Wait for user confirmation before proceeding — unless the user has already said "yes, unlock" or equivalent in the same message.

**Batch unlocks:** For multiple contacts, list them with a total credit cost and ask for a single confirmation before calling the tool once per record.

## Output format

After a successful unlock:
```
Unlocked: [Full Name]
Title:     [Job title]
Company:   [Employer]
Email:     [Direct work email]
Phone:     [Direct dial number]
LinkedIn:  [URL]
Status:    Unlocked ✓  |  Credits used: 1
```

If unlock fails or data is partial:
```
Status:    Partial — [field] not available
Credits used: 1
```

After unlock:
1. Suggest `/lead411:push-to-crm` to sync this contact to your CRM
2. If the user unlocked multiple contacts, summarize: X succeeded, Y partial, Z failed

## Constraints
- Never fabricate employee_id — if not resolvable from context, ask the user
- Never call this tool without user confirmation (credit consumption)
- Use `get_employee_information` (not this tool) when the user only wants profile details without unlocking
- If a Lead411 tool returns an authentication error (401, "Authentication required", or an invalid/expired token), stop and ask the user to reconnect Lead411: in Claude Code run `/mcp` → `lead411` → Authenticate (or `claude mcp login lead411`); in Claude Desktop or claude.ai open Settings → Connectors → Lead411 → Connect. Never call login tools or ask for a password or API key in chat
