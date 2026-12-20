---
name: lead411-get-company
description: "Get a full company profile including firmographics, tech stack, recent news, and job postings. Use when the user wants to understand account fit, look up a company by name or domain, or research a target account before outreach."
user-invocable: true
argument-hint: company name or company ID
---

# Lead411 Get Company

The company to look up is provided in the user's request. Retrieve an enriched company profile with optional deep-dive datasets.

## Examples

- Lead411 get-company Salesforce
- Lead411 get-company Acme Corp
- Lead411 get-company Stripe tech stack and recent news

## Behavior

**Primary call:**
Start with get_company_info for a full company profile, or use get_company for a quick company enrichment lookup. It accepts:
- company_id (from prior search)
- the company domain

Provide at least one identifier. If none is available, ask the user.

**Optional datasets** — include in include_data_request only when the user asks or the context clearly calls for it:
| Dataset | When to include |
|---|---|
| news_data | User asks about recent news, triggers, or events |
| company_outside_tech_data | User asks about tech stack or tools used |
| indeed_data | User asks about hiring activity or open roles |
| similar_companies | User asks for lookalike accounts |
| company_graph_data | User asks about relationships, subsidiaries, or org structure |
| hiring_zip_code | User asks about geographic hiring patterns |

**Supplemental tools** — call separately when the user specifically requests these after the core profile:
- get_company_technology_stack — detailed tech stack breakdown by category
- get_company_news — full news article list
- get_company_jobs — current job postings

**ID resolution:**
- If company_id is available from prior search or conversation context, use it directly.
- Never call get_company_info in a loop for multiple companies — direct the user to Lead411 enrich for batch enrichment.

## Output format

**Core company profile — present as a structured card:**
Company:     [Name]
Domain:      [Domain]
Industry:    [Sector]
Employees:   [Headcount range]
Revenue:     [Range]
HQ:          [City, State, Country]
Founded:     [Year]
Description: [1-2 sentence summary]

**Tech stack** — grouped by category (CRM, Marketing, Analytics, Infrastructure, etc.)

**News** — bullet list: date + headline + brief summary

**Jobs** — table: Title | Department | Location | Posted Date

After the core profile, proactively offer:
> "I can also pull tech stack signals, recent news, hiring activity, or similar companies for this account — just ask."

Suggest next steps:
- Lead411 get-employee to find decision-makers at this company
- Lead411 unlock to reveal contact details for key contacts
- Lead411 push-to-crm to sync the account to your CRM

## Constraints
- Single-company tool only — never loop for batch lookups
- Do not fabricate company_id, revenue, or headcount
- If identifier is missing, ask the user before calling
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
