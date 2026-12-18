---
name: lead411-configure-crm
description: "Set up or review Lead411 CRM integration. Use when the user wants to see which CRMs are supported, check what CRM is currently connected, or troubleshoot CRM sync issues before pushing records."
user-invocable: true
argument-hint: [CRM name e.g. HubSpot or Salesforce, or "check current" / "what's connected"]
---

# Lead411 Configure CRM

The CRM action or query is provided via "$ARGUMENTS". Help the user understand, set up, or review their Lead411 CRM integration.

## Examples

- `/lead411:configure-crm`
- `/lead411:configure-crm what CRMs are supported`
- `/lead411:configure-crm check current`
- `/lead411:configure-crm HubSpot`

## Behavior

**Intent routing:**

| User intent | Tool to call |
|---|---|
| "Which CRMs are supported?" / "What CRMs work with Lead411?" | `get_all_supported_crms` |
| "What CRM is connected?" / "What's my default CRM?" | `get_configured_crm` |
| "Set up CRM" / "Connect my CRM" | Call both — show supported list, then current config status |
| Troubleshooting a push failure | Call `get_configured_crm` to verify connection status |

**Setup guidance:**
Lead411 CRM connections are configured inside the Lead411 platform (not through this plugin). After calling `get_all_supported_crms`, guide the user:
1. Show the list of supported CRMs
2. Explain they connect via Lead411 Settings → Integrations → CRM
3. Once connected, they can push records with `/lead411:push-to-crm`

**Persist CRM context:**
After calling `get_configured_crm`, store the result in conversation context so `/lead411:push-to-crm` can reuse it without calling again.

## Output format

**Supported CRMs:**
Present as a clean bulleted list grouped by category if categories are returned.

**Current configuration:**
```
Connected CRM:   [CRM name or "None"]
Default CRM:     [CRM name or "Not set"]
Status:          [Active / Not configured]
```

If no CRM is connected:
> "No CRM is currently connected. To connect one: log into Lead411 → Settings → Integrations → CRM, select your CRM, and authorize the connection. Then come back here and I can push contacts directly."

If a CRM is connected, suggest the next action:
> "Your [CRM name] is connected. You can now push contacts or companies with `/lead411:push-to-crm`."

## Constraints
- This skill reads CRM config — it does not create or modify CRM connections (that happens in Lead411 settings)
- Do not fabricate CRM names or connection status
- Reuse `get_configured_crm` results within the same conversation — do not call repeatedly
- If a Lead411 tool returns an authentication error (401, "Authentication required", or an invalid/expired token), stop and ask the user to reconnect Lead411: in Claude Code run `/mcp` → `lead411` → Authenticate (or `claude mcp login lead411`); in Claude Desktop or claude.ai open Settings → Connectors → Lead411 → Connect. Never call login tools or ask for a password or API key in chat
