---
name: lead411-onboarding
description: "First-run Lead411 check: verify account status, remaining unlock credits, connected CRM, and optionally run a sample read-only search. Use when the user is getting started with Lead411 in Claude."
user-invocable: true
argument-hint: optional sample search topic or target role
---

# Lead411 Onboarding

Help the user verify their Lead411 connection and get started quickly based on the user's request.

## Examples

- Lead411 onboarding
- Lead411 onboarding check my account and run a sample search

## Behavior

**Step 1 — Check account and credits:**
Call get_customer_details and get_customer_unlock_overview to confirm the connection works and show the user's plan and remaining unlock credits.

**Step 2 — Check CRM connection:**
Call get_configured_crm to see whether a CRM is connected and store the result in conversation context. If none is connected, note that they can connect one from the Integrations → CRM area of their Lead411 account.

**Step 3 — Optional sample search:**
If the user included a sample search topic (or wants to try one), run a single read-only search_employee_or_company_data call. Do not unlock any contacts or push to CRM during onboarding unless the user explicitly asks and confirms.

## Output format

Present a short readiness checklist:
Account:          [Connected / Plan name]
Unlock Credits:   [Remaining credits]
CRM Connection:   [Connected CRM name or "Not connected"]

Then suggest 3 things they can try next:
- Lead411 prospect to build a targeted shortlist
- Lead411 account-research to brief a target company
- Lead411 enrich to batch enrich a list of companies

## Constraints
- Keep onboarding read-only — never unlock contacts or push to CRM without a separate explicit confirmation from the user
- Never fabricate account status, credit counts, or CRM status
- Only call tools that appear in the available tool list
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
