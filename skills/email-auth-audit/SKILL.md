---
name: email-auth-audit
description: Audit a domain's email authentication DNS records (MX, SPF, DKIM, DMARC, MTA-STS, TLS-RPT, BIMI) via The Cloud Brief and return prioritized Google Workspace remediation steps.
---

# Email Auth Audit

Use this skill when a user asks to inspect email deliverability, spoofing protection, or Google Workspace DNS authentication for a domain.

## Workflow

1. **Confirm the domain.** Ask for the bare domain (for example `example.com`) and, if known, the DKIM selector (Google Workspace normally uses `google`). Never pass full email addresses or URLs.
2. **Run the live check.** Call `check_email_auth` with:
   - `domain`: the bare domain name
   - `dkim_selector`: optional selector if the user specified one
   - `include_raw`: `true` only when the user wants exact DNS TXT/MX record values to copy or troubleshoot
3. **Prioritise fixes for Google Workspace.** Group findings by urgency:
   - **High priority (fix first):** missing or broken MX, SPF (hard errors, >10 lookups, multiple records), missing DKIM key, or missing DMARC (`v=DMARC1`).
   - **Medium priority (strengthen):** DMARC stuck at `p=none` without reporting (`rua`), or missing MTA-STS / TLS-RPT.
   - **Optional hardening:** BIMI record and VMC once DMARC is at enforcement (`p=quarantine` or `p=reject`).
4. **Present a concise action plan.** Include the overall status, detected MX provider, each check's status and recommended fix from the tool output, and the Google/reference source link. Point users to the interactive page returned in `page` if they want to re-test after DNS changes.

## Grounding Rules

- Do not claim a DNS record exists or is valid unless `check_email_auth` returned it.
- Clearly note DNS propagation delays when suggesting record edits.
- If the tool returns a rate-limit or invalid-domain message, explain it plainly and do not retry in a tight loop.
