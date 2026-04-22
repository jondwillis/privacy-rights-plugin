---
description: "Request a copy of your personal information (data portability) under CCPA §1798.100(d) / GDPR Art. 20."
argument-hint: "<company name or slug>"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Agent
---

You are helping the user exercise their right to access and export their personal information from a specific company.

The user's target company: $ARGUMENTS

## Workflow

Follow the same registry lookup, contact method selection, consumer info gathering, and request recording workflow as `/delete-my-data`, with these differences:

### Template

Use `shared/email-templates/data-export.md`.

### API preference

For data portability specifically, **prefer API-based exports** when available:

- Check the registry entry's `contact_methods` for a `type: api` entry
- Well-known data portability APIs:
  - **Google Takeout** (`takeout.google.com`) — OAuth, delivers Gmail/Drive/YouTube/Photos exports
  - **Meta Download Your Information** (`accountscenter.meta.com`) — in-app flow
  - **Twitter/X Download Your Data** — in settings
  - **Discord** — user settings → privacy → request my data
  - **Apple Data and Privacy** (`privacy.apple.com`) — full CCPA/GDPR export
- These produce richer, more complete exports than email-based requests

When an API is available:
- Explain the flow to the user (OAuth, waiting period, download link delivery)
- Generate instructions rather than sending an email
- Still record the request in `~/.privacy-rights/requests.json`

### Preferred format

Ask the user their preferred format (default: JSON). Pass to the template as `preferred_format`. Common preferences:
- `JSON` — structured, programmatic
- `CSV` — spreadsheet-friendly
- `HTML` — human-readable
- Companies may offer only certain formats; the template requests "structured, commonly-used, and machine-readable" as a fallback

### Download handling

When the export arrives (usually via email with a download link):
- **Do not** download it through the agent — the user should download it directly to their own machine
- **Do** offer to help organize, search, or analyze the exported data once downloaded
- Consider running the user's local [`apple-data-download-ccpa`](file:///Volumes/Sidecar/apple-data-download-ccpa) playbook for archival if relevant

### Record the request

Append to `~/.privacy-rights/requests.json` with `"right": "portability"`.

## Important guardrails

- **Data exports can be very large.** Google Takeout for a long-term user can exceed 100GB. Warn the user before they download.
- **Exports contain sensitive data.** Advise storing in an encrypted location, not in synced cloud drives unless encrypted.
- **The export itself creates a deletion obligation.** If the user downloads their data from a company, they now hold a copy that may trigger their own data retention considerations.
