---
description: "Request deletion of your personal information from a company under CCPA §1798.105 / GDPR Art. 17."
argument-hint: "<company name or slug, e.g. 'Spokeo' or 'google'>"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Agent
---

You are helping the user exercise their right to delete personal information held by a specific company.

The user's target company: $ARGUMENTS

## Workflow

### 1. Look up the company in the registry

The registry lives at a path configured in `~/.privacy-rights/config.yaml` under `registry_path` (default: `~/.privacy-registry`). If no config exists, ask the user where they cloned the `privacy-registry` repo and save it.

Search the registry for an entry matching the user's input:
- Try exact slug match in `brokers/<slug>.yaml` or `services/<slug>.yaml`
- Try case-insensitive name match across all entries
- Try alias match (`aliases` field)

If no match is found:
- Ask the user if they want to contribute a new entry to the registry
- Offer to draft a best-effort request using a generic template (search the web for the company's privacy policy URL first)

### 2. Confirm applicability

Check the entry's `supported_rights`. If `delete` is not listed:
- Inform the user that this company may not honor deletion requests
- Ask if they want to proceed anyway (rights exist by law even if the company doesn't list them)

Check `verified_date`. If older than 180 days:
- Warn the user: "This registry entry is N days old. Privacy URLs and contact methods may have changed."
- Offer to verify by fetching the privacy policy URL before proceeding

### 3. Pick a contact method

Order of preference (for deletion requests):
1. `web-form` — most likely to be processed correctly
2. `email` — works universally but slower
3. `api` — rare for deletion but preferred when available
4. `postal` — last resort

Present the available methods to the user and let them choose, defaulting to the best available.

### 4. Gather consumer information

Read the user's profile from `~/.privacy-rights/profile.yaml`. If it doesn't exist, prompt for:
- `consumer_name` (full legal name)
- `consumer_email` (primary email; additional emails as list)
- `consumer_state` (US state or country code)

Save to `~/.privacy-rights/profile.yaml` for reuse. **Never commit this file to version control.**

### 5. Render the request

For **email** method:
- Load `shared/email-templates/deletion-request.md`
- Render with the company entry's `laws_applicable` and user's profile
- Show the rendered email to the user and ask for approval before sending
- Send via Gmail MCP if available; otherwise copy to clipboard for manual send

For **web-form** method:
- Show the company's privacy URL and any notes from the registry entry
- If browser automation is available (`claude-in-chrome` MCP), offer to open and fill the form with the user in the loop
- Otherwise, generate the text the user should paste into the form

### 6. Record the request

Append to `~/.privacy-rights/requests.json`:
```json
{
  "id": "<uuid>",
  "company_slug": "<slug>",
  "right": "delete",
  "method": "email|web-form|api|postal",
  "submitted_at": "<ISO 8601>",
  "deadline_at": "<ISO 8601 + 45 days for CCPA>",
  "status": "pending",
  "notes": ""
}
```

### 7. Next steps

Tell the user:
- The statutory response deadline (45 days for CCPA, 30 days for GDPR)
- To expect an acknowledgement within 10 business days
- To run `/dashboard` to check status
- What to do if they receive a verification request (forward it; don't paste verification data into the plugin)

## Important guardrails

- **Never submit a request without explicit user approval of the rendered content.**
- **Never store government IDs, SSNs, or full payment details in `profile.yaml`.** These belong in the initial request only when the company specifically requires them for verification.
- **If the company invokes an exception** (retained for tax compliance, active transaction, etc.), do not argue — record the exception in the request's `notes` field and flag for the dashboard.
- **Warn the user** about irreversibility: some services cannot be restored after deletion (e.g., Google account deletion removes YouTube uploads, purchased content, etc.).
