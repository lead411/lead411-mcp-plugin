# Lead411 Claude Plugin

Use Lead411's B2B contact and company intelligence directly inside Claude. Search for leads, enrich company accounts, unlock contact details, and push records to your CRM — all without leaving your conversation.

---

## Requirements

- Claude Code, Claude Desktop, or Claude in the browser
- A Lead411 account (free trial or paid plan)

The plugin connects to the Lead411 MCP server and signs you in with your Lead411 account on Lead411's own sign-in page (OAuth). There is nothing to copy or paste into Claude.

## Getting started

1. Add the Lead411 plugin from the Claude plugin directory.
2. When Claude asks you to connect Lead411, sign in on the Lead411 page that opens. Claude never sees your Lead411 sign-in details.
3. Try a search, for example `/lead411:search VP of Sales in Austin`.

Your Lead411 session is refreshed automatically. If it expires, reconnect the Lead411 connector from your Claude connector list and sign in again.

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

**Find VP-level contacts in SaaS companies using Salesforce**

Ask `/lead411:search VP of Sales, SaaS, uses Salesforce, 50-200 employees, California`. Claude returns a shortlist of matching contacts with title, company, location, and contact availability, and suggests refinements such as Directors only or a narrower sub-industry.

**Research a target account before outreach**

Ask `/lead411:get-company Acme Corp` for the full company profile, then follow up with "Also show me their tech stack and recent news" or "Now show me VPs and above at that company".

**Unlock and push a high-intent lead**

Search with `/lead411:search Head of Engineering, Series B startups, New York`, then ask "Unlock Jane Smith at Acme Corp" and "Push Jane to HubSpot". Claude shows the credit cost before an unlock and a preview before a CRM push.

**Enrich a company list from a spreadsheet**

Paste a list of company domains or share a CSV, then run `/lead411:enrich`. Claude returns enriched firmographics for each company, and you can push matching accounts to your CRM in one step.

**Set up CRM integration**

Run `/lead411:configure-crm` to see supported CRMs and your current connection status. If no CRM is connected, Claude explains how to connect one from your Lead411 account.

---

## Credit usage

Unlock actions (`/lead411:unlock`) consume 1 Lead411 credit per record. The plugin always shows a confirmation with the credit cost before proceeding. CRM pushes and searches do not consume credits.

---

## Supported CRMs

Lead411 supports direct CRM sync with platforms including Salesforce, HubSpot, Pipedrive, and others. Run `/lead411:configure-crm` to see the full list of supported integrations.

---

## Troubleshooting

**A skill reports an expired session or a sign-in error**
Reconnect the Lead411 connector from your Claude connector list and sign in again on the Lead411 page. Never share your Lead411 sign-in details in the chat.

**Claude says Lead411 is set up as not requiring sign-in (status 401)**
The connector was added without sign-in, and that choice can't be edited. Remove the Lead411 connector, add it again with the option that requires sign-in, and connect.

**The plugin still behaves like an older version**
Update the Lead411 plugin from the Claude plugin directory, then reload plugins or restart Claude.

**"No CRM configured" when pushing**
Run `/lead411:configure-crm` and connect your CRM from your Lead411 account.

**Searches return no results**
Check that your Lead411 account has an active plan, then try a broader search.

---

## Data Sources, Legal Basis & Opt-Out

Lead411 provides B2B company and business contact intelligence through this plugin:

- **Data sources:** Business contact and company profiles are compiled from publicly available business information (such as company pages, press releases, and public business filings), user-submitted information, and licensed third-party data providers and service partners.
- **Legal basis:** Lead411 processes business contact data on the basis of **legitimate interests** (including EU/UK GDPR Article 6(1)(f), where those interests are not overridden by the individual's rights), contractual necessity, and compliance with applicable data protection laws (including GDPR and U.S. state privacy laws such as CCPA/CPRA).
- **Opt-out & removal:** Any listed individual may opt out, object to processing, or request deletion of their business contact details at any time using the Your Privacy Choices request form on Lead411's site, or by contacting Lead411 support by email.

For full details, see the Lead411 Privacy Policy on Lead411's site.

---

## Support

For help with your Lead411 account, plan, or CRM integration, contact Lead411 support.

## License

MIT
