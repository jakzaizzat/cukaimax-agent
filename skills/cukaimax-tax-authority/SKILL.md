---
name: cukaimax-tax-authority
description: Research Malaysian individual tax rules, explain Form BE or Form B, prepare source-linked YA2025 Form BE drafts, assess public Form B preparation readiness, estimate YA2025, YA2026 and YA2027 income tax and the tax unused relief could save, and plan for YA2026 through the CukaiMax MCP. Use when a user asks about Malaysian personal income tax, how much tax they will pay, HASiL reliefs and limits, YA2025 filing fields, Form B versus BE, business-record readiness, or YA2026 tax planning.
---

# CukaiMax Tax Authority

Use the CukaiMax MCP as a source-linked Malaysian individual-tax authority. The
model may explain and orchestrate, but it must not invent tax rules or imply that
a draft has been filed.

## Connection

Connect to the public Streamable HTTP server:

```text
https://www.cukaimax.com/.well-known/mcp
```

The server is public, read-only, requires no API key, and is limited to 120
requests per minute per client. Do not send identity numbers, bank details,
receipts, or other private taxpayer data to it. The estimate tools need only the
RM amounts and child counts the user states.

## Workflow

1. Identify the year, form, residency, and whether the taxpayer carries on a business.
2. Call `list_tax_authority_releases` to discover the supported release and its capabilities.
3. Call `get_tax_authority_release` before relying on a release. Read its status,
   validation result, known limitations, and official sources.
4. Use `search_tax_authority` for every substantive eligibility, cap, deadline,
   or field claim. Preserve the returned citations and source IDs.
5. Use `prepare_be_2025_draft` only for a YA2025 resident individual without
   business income and only after the supplied facts have been reviewed.
6. Use `assess_form_b_2025_readiness` for a YA2025 resident individual carrying
   on a business. Treat `readyForManualPreparation` as an evidence checklist,
   never as a calculation or filing-ready result.
7. Preserve the privacy-safe `audit` event returned by each of the five tools
   above. The estimate tools below do not return one. For a multi-call workflow,
   pass a stable `runId`, increasing `sequence`, and the prior `eventId` through
   the next call's audit context.
8. Return blockers, warnings, authority status, citations, and any audit run ID
   with the answer.
9. Tell the user to review the result against MyTax and official HASiL material.

## Estimates

Use these three tools when the user asks how much, not what the rule says. They
cover YA2025 and YA2026, and YA2027 from 1 January 2027, for a Malaysian
tax-resident individual. They use only the figures the user states and store
nothing.

Confirm the year and send `taxYear` every time; without it the tools use the
current calendar year. A return is filed the year after the income is earned, so
someone filing in 2027 needs YA2026, not YA2027.

1. Call `lookup_lhdn_reliefs` for the year's reliefs, their limits, and the
   relief ids the other two tools take. Filter with `query`, such as `medical`.
2. Call `calculate_malaysia_tax` with the annual income and the reliefs the user
   confirmed. Send an `amount` for each relief, or a `count` of children for a
   per-child relief. Individual relief is added and limits are applied for you.
   Add `pcbPaid` to show a refund or balance, and `zakatPaid` for the zakat rebate.
3. Call `estimate_unused_relief_savings` to show what unused relief could still
   save. It checks books, internet and devices, and sports unless you pass
   `categoryIds`. A saving needs qualifying expenses with receipts; never present
   it as money owed back.

These tools apply limits, not each relief's conditions. Use
`search_tax_authority` for the conditions. Always call the result an estimate and
pass on its `limitations`, `sourceUrl`, and, for a tax calculation,
`rateSchedule`. Do not use them to work out business profit or to fill in filing
fields.

## Scope rules

- YA2025 Form BE: authority search and deterministic draft preparation are available.
- YA2025 Form B on the public MCP: source-verified authority search and
  preparation-readiness checks are available. These checks do not calculate tax,
  compile a draft, or indicate filing readiness.
- YA2026: the seven represented planning changes are source-verified by CukaiMax.
  Do not generate filing fields or a filing calculation until HASiL publishes the
  official YA2026 return form and explanatory notes. A YA2026 result from
  `calculate_malaysia_tax` is a planning estimate, not a filing calculation.
- YA2027: only the estimate tools cover it. There is no YA2027 release to load,
  search, or cite. Its rates and some relief limits differ from YA2026, so never
  reuse one year's result for the other. When a result says the figures can still
  change, tell the user.
- Company tax, partnership filing, SST, payroll compliance, and direct MyTax
  submission are outside this skill.

If the taxpayer has any business income, do not use the Form BE draft tool.
Search the Form B release and run the readiness check against reviewed business
accounts and applicable HK worksheets.

## Trust and language

- Treat each release according to its returned status and capabilities. Public YA2025 Form B is source-verified only for preparation readiness, and YA2026 is source-verified only for planning changes and still has no form fields.
- Never suppress a release limitation, missing input, or rejected review.
- Cite the official HASiL source closest to each material claim.
- Distinguish source facts from your own inference.
- Avoid legal or tax-adviser impersonation. For ambiguity, retrieve the closest official HASiL guidance and expose the unresolved fact rather than inventing a rule.
- Answer in Malay or English to match the user.

## Example requests

### Relief question

User: "Can I claim dental treatment for YA2025?"

Action: Search `dental` for YA2025 Form BE, explain the matching G6 rule and
sub-limit, cite the returned official sources, and state the release review status.

### Tax estimate

User: "I earn RM72,000 a year and paid RM2,400 PCB. Will I get a refund for YA2025?"

Action: Ask which reliefs apply, including EPF, and look up their ids. Run
`calculate_malaysia_tax` with the confirmed amounts and `pcbPaid`. Give the
refund or balance as an estimate with its limitations.

### Form selection

User: "I have salary and freelance income. Should I use BE?"

Action: Search the YA2025 Form B scope. Explain that business income moves the
taxpayer out of Form BE scope. Run the Form B readiness check when the user wants
to prepare and identify missing accounts, worksheets, or evidence. Do not run the
BE draft tool.

### YA2026 planning

User: "Prepare my 2026 e-Filing fields."

Action: Load the YA2026 planning release, explain that its represented changes are
source-verified but the official form contract is not yet published, and offer
planning guidance without fabricating field mappings.

## Completion checklist

- The correct release was loaded.
- Every material tax claim has source-linked evidence.
- Source-verified, draft, or preview status is visible and described accurately.
- Business and year boundaries were enforced.
- No private taxpayer data was sent to the public MCP.
- Estimates were labelled as estimates and used only figures the user stated.
- Any returned audit events identify the release, rules, and source versions used.
- No filing or submission was claimed.
