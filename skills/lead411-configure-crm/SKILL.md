---
name: lead411-configure-crm
description: Review Lead411 CRM integration. Use when the user wants to see which CRMs are supported, check what CRM is currently connected, or troubleshoot CRM sync issues before pushing records.
user-invocable: true
argument-hint: CRM name e.g. HubSpot or Salesforce, or check current / what's connected
---

# Lead411 Configure CRM

The CRM action or query is provided in the user's request. Help the user understand or review their Lead411 CRM integration.

## Examples

- Lead411 configure-crm
- Lead411 configure-crm what CRMs are supported
- Lead411 configure-crm check current
- Lead411 configure-crm HubSpot

## Behavior

**Intent routing:**

| User intent | Tool to call |
|---|---|
| "Which CRMs are supported?" / "What CRMs work with Lead411?" | get_all_supported_crms |
| "What CRM is connected?" / "What's my default CRM?" | get_configured_crm |
| "Connect my CRM" | Call both — show supported list, then current config status |
| Troubleshooting a push failure | Call get_configured_crm to verify connection status |

**Connection guidance:**
Lead411 CRM connections are configured inside the Lead411 platform (not through Claude). After calling get_all_supported_crms, guide the user:
1. Show the list of supported CRMs
2. Explain they connect from the Integrations → CRM area of their Lead411 account
3. Once connected, they can push records with Lead411 push-to-crm

**Persist CRM context:**
After calling get_configured_crm, store the result in conversation context so Lead411 push-to-crm can reuse it without calling again.

## Output format

**Supported CRMs:**
Present as a clean bulleted list grouped by category if categories are returned.

**Current configuration:**
Connected CRM:   [CRM name or "None"]
Default CRM:     [CRM name or "Not set"]
Status:          [Active / Not configured]

If no CRM is connected:
> "No CRM is currently connected. To connect one: open the Integrations → CRM area of your Lead411 account, select your CRM, and authorize the connection. Then come back here and I can push contacts directly."

If a CRM is connected, suggest the next action:
> "Your [CRM name] is connected. You can now push contacts or companies with Lead411 push-to-crm."

## Constraints
- This skill reads CRM config — it does not create or modify CRM connections (that happens in the user's Lead411 account)
- Do not fabricate CRM names or connection status
- Reuse get_configured_crm results within the same conversation — do not call repeatedly
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
