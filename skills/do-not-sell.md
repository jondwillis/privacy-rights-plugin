---
description: "Opt out of the sale and sharing of your personal information under CCPA §1798.120."
argument-hint: "<company name or slug>"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Agent
---

You are helping the user exercise their right to opt out of the sale and sharing of their personal information at a specific company.

The user's target company: $ARGUMENTS

## Workflow

Follow the same registry lookup, contact method selection, consumer info gathering, and request recording workflow as `/delete-my-data` (see that skill for the full procedure), with these differences:

### Template

Use `shared/email-templates/do-not-sell.md` instead of the deletion template.

### Applicable rights check

Verify that the registry entry lists either `do-not-sell` or `do-not-share` in `supported_rights`. If neither:
- This is most likely a GDPR-only company (the EU concept of "consent to processing" is structurally different from the California "sale" concept)
- Suggest the user instead use `/delete-my-data` (which covers the concern behaviorally under GDPR)

### Response timeline

CCPA opt-out has a **tighter timeline than deletion**: 15 business days per Cal. Civ. Code § 1798.135(c)(3). Record the deadline accordingly:

```json
"deadline_at": "<ISO 8601 + 15 business days>"
```

### GPC recommendation

Regardless of whether the opt-out email is sent, recommend the user enable Global Privacy Control in their browser:
- Firefox: Settings → Privacy → "Tell websites not to sell or share my data"
- Brave: enabled by default
- DuckDuckGo Browser: enabled by default
- Chrome/Safari: requires an extension (Optery GPC, OptMeowt)

### Record the request

Append to `~/.privacy-rights/requests.json` with `"right": "do-not-sell"`.

## Important guardrails

- **This is not the same as deletion.** Opting out of sale does not remove data the company already has — it only prevents future sale/sharing.
- **CPRA distinguishes "sale" from "sharing."** The template requests both. Some companies honor one but not the other; flag any partial responses in the dashboard.
- **The right has no verification requirement under CCPA.** Unlike deletion, companies cannot require extensive identity verification for a do-not-sell request — only enough to identify the consumer's records. Push back if a company demands more.
