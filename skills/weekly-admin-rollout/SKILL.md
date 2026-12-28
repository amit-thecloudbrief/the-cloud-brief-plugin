---
name: weekly-admin-rollout
description: Prepare an internal Google Workspace IT admin rollout note and a plain-English employee email using the latest weekly issue of The Cloud Brief, default-on changes, and plan availability.
---

# Weekly Admin Rollout

Use this skill when an IT admin asks to prepare a weekly Google Workspace briefing, change-advisory note, or employee communication from The Cloud Brief.

## Workflow

1. **Find the latest issue.** Call `list_issues` with `audience: "all"` and `limit: 5`. Pick the newest issue date (or the date requested by the admin).
2. **Fetch both digests.**
   - Call `get_issue_html` with `date`, `audience: "admin"`, and `include_html: false` (set `include_html: true` only when the user wants ready-to-send HTML, and pass `org_name` / `helpdesk_email` if provided).
   - If the issue also lists `end_user` in its audiences, call `get_issue_html` with `audience: "end_user"` to pull the employee-facing summary and download link.
3. **Cross-check default-on risk.** Call `get_changes_on_by_default` with `status: "coming"` and again with `status: "rolling"` (limit 15 each) so urgent Admin console actions are not missed.
4. **Verify edition eligibility when asked.** If the admin names a Workspace plan (for example `business-standard` or `enterprise-plus`), call `get_plan_features` for any key feature mentioned in the issue so the note clearly states what applies to their edition.
5. **Produce two clear outputs:**
   - **Internal Admin Rollout Note:** date, top changes, default-on alerts, exact Admin console setting paths (only when named by the tool output), affected plans, rollout dates (or "Google gave no date"), and source links.
   - **Employee Email Draft:** short, friendly summary with zero Admin console jargon, what changes for end users, what they need to do, and the helpdesk contact if provided.

## Grounding Rules

- Do not invent rollout dates, settings, or pricing. If a field is `null` or `"not listed"`, state that plainly.
- Always keep the official Google source links and the data-checked date.
- Include download links only when returned by `get_issue_html`.
- If the user is not authenticated yet, explain that weekly issue downloads require signing in with an active The Cloud Brief subscription (https://thecloudbrief.com/#subscribe).
