# Lead411 Claude Plugin

Use Lead411's B2B contact and company intelligence directly inside Claude. Search for leads, enrich company accounts, unlock contact details, and push records to your CRM — all without leaving your conversation.

---

## Requirements

- Claude Desktop, claude.ai, or [Claude Code](https://claude.ai/code) (CLI or IDE extension)
- A [Lead411 account](https://www.lead411.com) (free trial or paid plan)

The plugin connects to the Lead411 MCP server at `https://mcp.lead411.com/mcp` and signs you in with your **Lead411 email and password (OAuth)**. No API keys to copy.

**Quick start**

1. Install the plugin (Claude Code) or add the connector (Claude Desktop / claude.ai), as described below.
2. Sign in to Lead411 once. Your password is entered only on Lead411's login page; the plugin never sees it.
3. Run `/lead411:search VP of Sales in Austin`.

---

## Installation

### Claude Code

1. Add the Lead411 marketplace and install the plugin (inside Claude Code):

   ```
   /plugin marketplace add lead411/lead411-mcp-plugin
   /plugin install lead411@lead411-plugin-marketplace
   ```

2. Sign in to Lead411:

   ```
   /mcp
   ```

   Select **lead411** → **Authenticate**. Your browser opens the Lead411 login page; sign in and you are sent back to Claude Code. You can also sign in from your terminal with `claude mcp login lead411`.

3. Try a skill, for example `/lead411:search VP of Sales in Austin`.

Your session is stored securely and refreshed automatically. To sign out, use **Clear authentication** in `/mcp` or run `claude mcp logout lead411`.

### Verify the connection

- In `/mcp`, **lead411** should show as connected (not "Needs authentication").
- Run `/lead411:configure-crm`. It only reads your CRM settings, so it's a safe first check.
- Then try a search: `/lead411:search VP of Sales in Austin`. Searches and CRM checks don't use credits.

### Updating the plugin

- Claude Code: `/plugin marketplace update lead411-plugin-marketplace`, then run `/reload-plugins` (or restart Claude Code).
- Check the installed version in `/plugin`. It should be `1.1.2` or newer.

### Claude Desktop and claude.ai

1. Install the plugin from the Lead411 marketplace, or add the connector yourself: **Settings → Connectors → Add custom connector** with URL `https://mcp.lead411.com/mcp`, and choose the option that **requires sign-in (OAuth)**. Leave client ID and client secret empty.
2. Click **Connect**. The Lead411 login page opens; sign in with your Lead411 email and password.
3. After a successful sign-in you are redirected back to Claude and the connector shows as connected.

If you see *"Lead411 MCP is set up as not requiring sign-in, but the server asked for sign-in (status 401)"*, see [Troubleshooting](#troubleshooting).

---

## Skills

| Skill | What it does |
|---|---|
| `/lead411:search` | Find contacts or companies by title, industry, location, tech stack, or hiring signals |
| `/lead411:get-employee` | Get an enriched profile for a specific person |
| `/lead411:get-company` | Get a full company profile: firmographics, tech stack, news, and jobs |
| `/lead411:unlock` | Reveal gated contact details (email, direct dial) — consumes 1 credit |
| `/lead411:push-to-crm` | Sync contacts or companies to your connected CRM |
| `/lead411:configure-crm` | Check or set up your Lead411 CRM integration |
| `/lead411:enrich` | Batch enrich a CSV or list of company domains with Lead411 data |

---

## Example workflows

### Find VP-level contacts in SaaS companies using Salesforce

```
/lead411:search VP of Sales, SaaS, uses Salesforce, 50-200 employees, California
```

Returns a shortlist of matching contacts with title, company, location, and contact availability. Suggests refinements like filtering to Directors only or narrowing by sub-industry.

---

### Research a target account before outreach

```
/lead411:get-company acme.com
```

Returns the full company profile. Follow up with:
```
Also show me their tech stack and recent news
```
```
Now show me VPs and above at that company
```

---

### Unlock and push a high-intent lead

```
/lead411:search Head of Engineering, Series B startups, New York
```
```
Unlock Jane Smith at Acme Corp
```
```
Push Jane to HubSpot
```

Credit confirmation is shown before unlock. CRM push preview is shown before sync.

---

### Enrich a company list from a spreadsheet

Paste a list of domains or upload a CSV, then:
```
/lead411:enrich
acme.com, globex.com, initech.com, umbrella.com
```

Returns enriched firmographics for each company. Push matching accounts to CRM in one step.

---

### Set up CRM integration

```
/lead411:configure-crm
```

Shows supported CRMs and your current connection status. Guides you to Lead411 Settings to authorize a new CRM if none is connected.

---

## Credit usage

Unlock actions (`/lead411:unlock`) consume 1 Lead411 credit per record. The plugin always shows a confirmation prompt with the credit cost before proceeding. CRM pushes and searches do not consume credits.

---

## Supported CRMs

Lead411 supports direct CRM sync with platforms including Salesforce, HubSpot, Pipedrive, and others. Run `/lead411:configure-crm` to see the full list of supported integrations.

---

## Local development & testing

Test the plugin locally from a clone of this repository, without installing it from the marketplace. Replace the path with the folder where you cloned it:

```bash
claude --plugin-dir /path/to/lead411_claude_plugin
```

Then try any skill:
```
/lead411:search VP of Sales in Austin
/lead411:get-company stripe.com
```

Run `/reload-plugins` inside Claude Code to pick up changes without restarting.

To test multiple plugins at once:
```bash
claude --plugin-dir /path/to/lead411_claude_plugin --plugin-dir /path/to/other-plugin
```

---

## Troubleshooting

**Skill runs but the Lead411 connector shows an old version or old behaviour**
Run `/plugin marketplace update lead411-plugin-marketplace`, then `/reload-plugins`. If it still shows the old version, reinstall with `/plugin uninstall lead411` and `/plugin install lead411@lead411-plugin-marketplace`, then sign in again with `/mcp`.

**"Lead411 MCP is set up as not requiring sign-in, but the server asked for sign-in (status 401)"**
The connector was registered without sign-in, and that choice can't be edited. Remove the Lead411 connector (or uninstall the plugin), then add it again with URL `https://mcp.lead411.com/mcp` and the **sign-in (OAuth)** option, and click **Connect**.

**Claude Code shows lead411 as "needs authentication"**
Run `/mcp`, select **lead411**, and choose **Authenticate** (or run `claude mcp login lead411`). If the browser redirect fails after you sign in, paste the full callback URL from the browser address bar into the prompt Claude Code shows.

**A skill reports an authentication error or expired session**
Reconnect Lead411: `/mcp` → **lead411** → **Authenticate** in Claude Code, or **Settings → Connectors → Lead411 → Connect** in Claude Desktop / claude.ai. Never paste your password into the chat.

**Sign-in page shows an error**
Check your Lead411 email and password and that your Lead411 account is active, then try **Connect** again.

**"No CRM configured" error on push**
Run `/lead411:configure-crm` and follow the setup instructions to connect your CRM in Lead411 Settings.

**Tool calls return no results**
Check that your Lead411 account has an active plan and that the MCP server is reachable: `curl -i -X POST https://mcp.lead411.com/mcp` should return `401` with a `WWW-Authenticate` header (that means the server is up and asking for sign-in).

---

## Data Sources, Legal Basis & Opt-Out

Lead411 provides B2B company and business contact intelligence through this plugin:

- **Data sources:** Business contact and company profiles are compiled from publicly available business information (such as corporate websites, press releases, and public business filings), user-submitted information, and licensed third-party data providers and service partners.
- **Legal basis:** Lead411 processes business contact data on the basis of **legitimate interests** (including EU/UK GDPR Article 6(1)(f), where those interests are not overridden by the individual's rights), contractual necessity, and compliance with applicable data protection laws (including GDPR and U.S. state privacy laws such as CCPA/CPRA).
- **Opt-out & removal:** Any listed individual may opt out, object to processing, or request deletion of their business contact details at any time using the Lead411 privacy request form at [https://www.lead411.com/your-privacy-choices](https://www.lead411.com/your-privacy-choices) or by emailing **support@lead411.io**.

For full details, see the [Lead411 Privacy Policy](https://www.lead411.com/privacy-policy/).

---

## Resources

- [Lead411 website](https://www.lead411.com)
- [Lead411 API docs](https://www.lead411.com/api)
- [Claude Code docs](https://docs.anthropic.com/claude-code)
- [Claude Plugin docs](https://code.claude.com/docs/en/plugins)
