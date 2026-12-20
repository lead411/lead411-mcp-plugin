---
name: lead411-unlock
description: "Reveal gated contact details (direct phone, work email) for a specific Lead411 contact. Use when the user explicitly wants to unlock a contact record, reveal locked information, or access direct contact details for a high-intent prospect. Consumes 1 credit per record."
user-invocable: true
argument-hint: employee name or employee ID from prior search
---

# Lead411 Unlock

The contact to unlock is provided in the user's request. Reveal gated contact details (direct phone, work email) for a specific contact. Consumes 1 unlock credit per record.

## Examples

- `Lead411 unlock Jane Smith at Acme Corp`
- `Lead411 unlock top 3 results`
- `Lead411 unlock employee_id 987654`

## Behavior

**Requirement:** `employee_id` is required. Resolve it from:
1. A prior `search_employee_or_company_data` result in the current conversation
2. A prior `get_employee_information` result
3. Contact rows visible in Lead411 MCP UI context
4. Explicit input from the user

Do **not** run a new search just to obtain an `employee_id` that is already present in context.

**Name-based unlock:** Match the name (and company if needed) to the correct row in context and call `unlock_employee_record` with that `employee_id`. If two contacts share the same name, list the candidates and ask the user to pick one before unlocking.

**Credit confirmation (mandatory):**
Before calling `unlock_employee_record`, always confirm:
> "Unlocking [Name] at [Company] will consume 1 credit. Confirm?"

Wait for explicit user confirmation before each paid unlock call. For multiple contacts, list them with the total credit cost and confirm before calling `unlock_employee_record` once per record.

## Output Format

```text
Unlocked: [Full Name]
Title:    [Job title]
Company:  [Employer]
Email:    [Direct work email]
Phone:    [Direct dial number]
Status:   Unlocked ✓  |  Credits used: 1
```

If unlock is partial:
```text
Status:   Partial — [field] not available
Credits used: 1
```

After unlock:
1. Suggest `lead411-push-to-crm` to sync the contact to CRM
2. For batch unlocks, summarize: `X succeeded, Y partial, Z failed`

## Constraints
- Never fabricate `employee_id` — if not resolvable from context, ask the user
- Never call `unlock_employee_record` without a separate explicit confirmation from the user for each paid unlock call (credit consumption)
- Use `get_employee_information` (not this tool) when the user only wants profile details without unlocking
- Only call tools that appear in the available tool list
- If a Lead411 tool returns an authentication error (`401`, `Authentication required`, or an invalid/expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
