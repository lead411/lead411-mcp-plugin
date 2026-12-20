---
name: lead411-suppression
description: "Manage Lead411 email and company suppression lists (do-not-contact lists). Use when the user wants to list suppressed emails, add an email or company to suppression, or remove an email or company from suppression."
user-invocable: true
argument-hint: list, add, or remove email or company from suppression
---

# Lead411 Suppression

Manage the user's Lead411 email and company suppression lists based on the user's request.

## Examples

- Lead411 suppression list suppressed emails
- Lead411 suppression add Acme Corp to company suppression
- Lead411 suppression remove an email from suppression

## Behavior

**Tool selection:**
- List suppressed emails → get_emails_from_suppression
- Add email to suppression → add_email_to_suppression_list
- Remove email from suppression → delete_email_from_suppression
- Add company to suppression → add_company_to_suppression
- Remove company from suppression → delete_company_from_suppression

**Confirmation before any write (mandatory):**
- Listing suppressed emails is read-only and needs no confirmation.
- Before calling add_email_to_suppression_list, delete_email_from_suppression, add_company_to_suppression, or delete_company_from_suppression, always show the exact email or company to be added or removed and ask for explicit confirmation.
- Do not call any add or delete suppression tool until the user confirms.

## Output format

For reads, present a clean list or table of suppressed emails.
For writes, summarize:
Action:  [Added / Removed]
Target:  [Email or company]
Status:  [Confirmed result]

## Constraints
- Never add or remove suppression entries without a separate explicit confirmation from the user for each write action
- Never fabricate emails, company names, or suppression status
- If the target email or company is missing, ask the user before calling the tool
- Only call tools that appear in the available tool list
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
