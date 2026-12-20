---
name: lead411-account-research
description: "Build a one-shot Lead411 account brief combining company profile, recent news, tech stack, open job postings, and key decision-makers. Use when the user wants a complete pre-call or pre-outreach research brief on a target company."
user-invocable: true
argument-hint: company name, domain, or company ID
---

# Lead411 Account Research

Build a complete account research brief for the company provided in the user's request.

## Examples

- Lead411 account-research Stripe
- Lead411 account-research Acme Corp before my discovery call

## Behavior

**Step 1 — Core company profile:**
Call get_company_info (using company_id from context or the company name/domain).

**Step 2 — Signals and contacts:**
Using the resolved company_id, pull the supporting datasets:
- get_company_news for recent news and trigger events
- get_company_technology_stack for tools and infrastructure used
- get_company_jobs for active hiring signals
- get_company_employees for key decision-makers

If any supporting tool returns no data, note that clearly instead of guessing.

## Output format

Present a structured account brief:
1. **Company Overview:** name, industry, headcount, revenue, HQ, and 1 to 2 sentence summary
2. **Recent News & Triggers:** top 3 to 5 recent items with dates
3. **Tech Stack Highlights:** key categories (CRM, Marketing, Analytics, Infrastructure)
4. **Hiring Signals:** notable open roles and departments hiring
5. **Key Contacts:** table of top decision-makers (Name | Title | Department | Email Available | Phone Available)
6. **Suggested Outreach Angles:** 2 to 3 concise angles grounded strictly in the retrieved data

Offer next steps: Lead411 unlock for any contact, Lead411 push-to-crm, or Lead411 lookalike to find similar accounts.

## Constraints
- Single-company brief only — do not loop across a list of companies
- Never fabricate firmographics, news, tech stack items, job postings, or contacts
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
