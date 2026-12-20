---
name: lead411-lookalike
description: "Find lookalike companies similar to one or more example accounts in Lead411. Use when the user wants to expand a target account list based on best customers or seed companies."
user-invocable: true
argument-hint: seed company name, domain, or company ID
---

# Lead411 Lookalike

Find companies similar to the seed company or companies provided in the user's request.

## Examples

- Lead411 lookalike companies similar to Stripe
- Lead411 lookalike find accounts like HubSpot and Datadog

## Behavior

**Step 1 — Resolve the seed company:**
- If company_id is already in conversation context, use it directly.
- Otherwise, look up the seed company with get_company_info or get_company if needed to confirm the right account.

**Step 2 — Find similar companies:**
- Call get_similar_companies with the resolved seed company identifier.

## Output format

Present lookalike accounts as a table:
Company | Industry | Employees | Revenue | HQ | Why Similar

After output, offer next steps:
- Lead411 get-company for a deep profile on any lookalike
- Lead411 search to find decision-makers at these companies
- Lead411 push-to-crm to sync selected accounts to CRM

## Constraints
- Never fabricate company IDs, similarity scores, or firmographics
- If no seed company is provided, ask the user which company to match against before calling the tool
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
