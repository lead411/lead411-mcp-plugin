---
name: lead411-account
description: "Check Lead411 account details, plan information, remaining unlock credits, and unlock usage overview. Use when the user wants to see their Lead411 subscription, quota, or credit balance."
user-invocable: true
argument-hint: account details, credits left, or unlock usage
---

# Lead411 Account

Check the user's Lead411 account details, plan, and unlock credit usage based on the user's request.

## Examples

- Lead411 account
- Lead411 account how many unlock credits do I have left
- Lead411 account show my plan and usage

## Behavior

**Tool selection:**
- Call get_customer_details for account and subscription details.
- Call get_customer_unlock_overview for remaining unlock credits and usage overview.
- If the user asks for a full account summary, call both tools.

## Output format

Present a concise summary:
Account:          [Account or customer name]
Plan:             [Plan or tier name]
Credits Remaining:[Remaining unlock credits]
Credits Used:     [Used unlock credits]

After output:
1. If credits are low, note that unlocking contacts consumes 1 credit per record.
2. Offer next actions: Lead411 search, Lead411 unlock, or Lead411 configure-crm.

## Constraints
- Never fabricate account details, plan names, or credit counts
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
