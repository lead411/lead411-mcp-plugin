---
name: lead411-get-employee
description: "Get an enriched profile for a specific person or list employees at a company. Use when the user wants to deep-dive on a contact before outreach, look up someone by name, email, or employee ID, see all contacts at a known company, or enrich one person without a Lead411 account."
user-invocable: true
argument-hint: employee name, employee ID, or company ID
---

# Lead411 Get Employee

The person or company to look up is provided in the user's request. Retrieve an enriched employee profile or list contacts at a company.

## Examples

- Lead411 get-employee Jane Smith at Acme Corp
- Lead411 get-employee employees at Salesforce
- Lead411 enrich the person with email jane@acme.example (no Lead411 account)

## Behavior

**Tool selection:**
- User provides a name, email, or employee ID for a full profile → call get_employee_information
- User wants all employees/contacts at a company and has a company_id → call get_company_employees
- Both can be combined: get employee list first, then profile a specific person

**Parameter mapping:**
| User provides | Parameter |
|---|---|
| Employee name | name |
| Email address | email |
| Employee ID (from prior search) | employee_id |
| Company ID (from prior search or get_company_info) | use get_company_employees with company_id |

**ID resolution:**
- If employee_id or company_id is visible in prior search results or conversation context, use it directly — do NOT re-run a search just to obtain an ID that is already available.
- If no identifier is available, ask the user for the name, email, or company before calling.

**Pagination for company employees:**
- Default to page 1; increment page for subsequent requests.

**Guest enrichment (no Lead411 account):**
- If the user is signed in to Lead411 (for example, a Lead411 subscriber tool already worked in this conversation), always use get_employee_information. Never use get_employee for a signed-in user.
- Use get_employee only when all of these are true: the user asks to enrich or for enrichment of ONE person, the user is not signed in to Lead411, and the user gave the person's email or the person's public profile URL. Pass exactly one of them, never both.
- If it is unclear whether the user has a Lead411 account, try get_employee_information first. If Lead411 asks the user to sign in, let them Connect. Use get_employee only if they say they have no Lead411 account.
- If the user gives only a name, get_employee cannot be used. Use Lead411 search or get_employee_information instead.
- If get_employee returns signed_in set to true with use_tool, follow it: ask the user, then call the named subscriber tool with the given arguments.
- For lists of people or companies, do not loop get_employee. Use Lead411 search or Lead411 enrich instead.

**When guest enrichment returns a locked quote:**
If the response has payment_required set to true, the record exists but is locked. Do not call it a failed lookup and do not say no record was found.
- Share the summary, prices, available_fields, and expires_at from the response.
- Explain the two ways to get the record:
  1. A Lead411 subscriber can Connect or add a Lead411 API key to the Lead411 connector, then use get_employee_information.
  2. A paying client that already holds a signed payment value can call get_employee again with the same identifier and that value in the payment argument, before expires_at.
- Only retry with payment if a real signed payment value is actually available, and confirm with the user before that paid call. Never invent, guess, or build a payment value. A chat user without a payment client should use option 1.
- Each payment value works once. If the response has payment_rejected set to true, call get_employee again without payment to get a fresh quote.
- If the response has found set to false, tell the user no matching record was found.

## Output format

**Single employee profile — present as a structured card:**
Name:        [Full name]
Title:       [Job title]
Seniority:   [Level]
Department:  [Function]
Company:     [Employer]
Location:    [City, State, Country]
Email:       [Work email — if available, else note "locked — use Lead411 unlock"]
Phone:       [Direct dial — if available, else note "locked — use Lead411 unlock"]

**Company employee list — present as a table:**
Name | Title | Seniority | Department | Email Available | Phone Available

After output:
1. If contact details are locked, suggest Lead411 unlock to reveal them (note: consumes 1 credit)
2. Suggest Lead411 push-to-crm if the user looks ready to act on this contact
3. Offer to fetch the company profile via Lead411 get-company if company context would help

## Constraints
- Never fabricate employee_id, company_id, email, or phone
- Do not call get_employee_information when the user's intent is to unlock gated details — use Lead411 unlock for that
- If required input is missing, ask before calling the tool
- Only call tools that appear in the available tool list
- Get a separate explicit confirmation from the user before any paid action (such as unlocking a contact) or write action (such as pushing to CRM or changing suppression lists)
- If a Lead411 tool returns an authentication error (401, Authentication required, or an invalid or expired session), stop and ask the user to reconnect the Lead411 connector from their AI client's connector list. Do not try to sign in through the chat, and do not ask the user for account details in the chat
