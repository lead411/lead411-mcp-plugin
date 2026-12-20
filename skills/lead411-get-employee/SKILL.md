---
name: lead411-get-employee
description: "Get an enriched profile for a specific person or list employees at a company. Use when the user wants to deep-dive on a contact before outreach, look up someone by name, email, or employee ID, or see all contacts at a known company."
user-invocable: true
argument-hint: employee name, employee ID, or company ID
---

# Lead411 Get Employee

The person or company to look up is provided in the user's request. Retrieve an enriched employee profile or list contacts at a company.

## Examples

- Lead411 get-employee Jane Smith at Acme Corp
- Lead411 get-employee employees at Salesforce

## Behavior

**Tool selection:**
- User provides a name, email, or employee ID for a full profile → call get_employee_information
- User wants a quick person enrichment lookup → call get_employee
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
