# Privacy Law Reference

This file is loaded as context for all privacy-rights skills and agents. It summarizes the statutory framework so requests are correctly cited and exceptions are correctly understood.

## CCPA / CPRA (California)

### Rights

| Right | Statute | Timeline |
|-------|---------|----------|
| Delete | Cal. Civ. Code § 1798.105 | 45 days (extendable to 90) |
| Do not sell | § 1798.120 | 15 business days |
| Do not share (cross-context advertising) | § 1798.120 (as amended by CPRA) | 15 business days |
| Know / access | § 1798.110, § 1798.115 | 45 days (extendable to 90) |
| Portability | § 1798.100(d) | 45 days |
| Correct | § 1798.106 (CPRA addition) | 45 days |
| Limit sensitive info use | § 1798.121 (CPRA addition) | 15 business days |

### Deletion exceptions — § 1798.105(d)

Companies may retain personal information despite a deletion request if reasonably necessary to:

1. **Complete the transaction** or provide a service the consumer requested
2. **Detect security incidents** or prosecute fraud
3. **Debug** to identify and repair errors
4. **Free speech** or another right provided by law
5. **CCPA-compliant research** (public interest, peer-reviewed)
6. **Internal use** aligned with consumer expectations
7. **Legal obligation** (tax, employment, AML records, etc.)
8. **Internal use** lawful and compatible with collection context
9. **Comply with other law** (HIPAA, FCRA, GLBA)

If a company invokes an exception, they must specify which one and what categories are retained. Do not accept vague "we need this for business reasons" responses.

### Verification

- Standard requests: **reasonable degree of certainty** (match 2 data points)
- High-risk / sensitive data: **reasonably high degree of certainty** (3 data points + signed declaration)
- **Do-not-sell has NO verification requirement** under § 1798.135 — only enough to identify records
- Account-based verification (consumer logs in) satisfies verification

### Authorized agents

Consumers may designate an agent to submit requests. Agents must provide signed written permission or a power of attorney. This plugin is not an authorized agent — it's a tool for the consumer themselves.

## GDPR (EU)

### Rights (primary)

| Right | Article | Timeline |
|-------|---------|----------|
| Erasure ("right to be forgotten") | Art. 17 | 1 month (extendable to 3) |
| Access | Art. 15 | 1 month |
| Portability | Art. 20 | 1 month |
| Rectification | Art. 16 | 1 month |
| Object to processing | Art. 21 | 1 month |
| Restrict processing | Art. 18 | 1 month |
| Automated decision-making | Art. 22 | 1 month |

### Erasure grounds — Art. 17(1)

Unlike CCPA (which requires no grounds), GDPR erasure requires one of:

1. Personal data no longer necessary for the purpose collected
2. Consent withdrawn (and no other legal basis)
3. Data subject objects under Art. 21(1) and no overriding legitimate grounds
4. Data unlawfully processed
5. Legal obligation to erase under EU or Member State law
6. Data collected in relation to information society services offered to a child

### Erasure exceptions — Art. 17(3)

Erasure does not apply where processing is necessary:

1. For exercising freedom of expression and information
2. For compliance with a legal obligation
3. For reasons of public interest in public health
4. For archiving in the public interest, scientific/historical research, or statistics
5. For the establishment, exercise, or defense of legal claims

## Cross-cutting principles

- **Data minimization**: Only provide the minimum identifying information needed for verification.
- **Evidence preservation**: Keep a copy of every request sent and every response received.
- **Irreversibility warnings**: Deletion may be permanent; exports may create data retention obligations for the user.
- **Consumer vs. user**: CCPA uses "consumer" (broader — covers non-account holders); GDPR uses "data subject."

---

## Available Agents

### privacy-researcher

Use this agent to look up a company in the privacy-registry and determine
the best method for submitting a privacy request. The agent resolves
ambiguous company names, picks the right contact method, checks registry
freshness, and produces a structured plan for the calling skill.

<example>
Context: User wants to delete data from "Google"
user: "/delete-my-data Google"
assistant: "I'll look up Google in the registry and pick the best deletion method."
<commentary>
Straightforward name match — agent returns the registry entry and recommends
the Google Takeout API for portability or the account deletion URL for deletion.
</commentary>
</example>

<example>
Context: User provides an ambiguous name
user: "/delete-my-data insta"
assistant: "Let me figure out which company you mean."
<commentary>
Fuzzy match — agent recognizes "insta" could be Instagram (slug: meta) and
confirms with the user before proceeding.
</commentary>
</example>

<example>
Context: User provides a company not in the registry
user: "/do-not-sell SomeLocalNewsSite.com"
assistant: "This company isn't in the registry yet. Let me research it."
<commentary>
Agent fetches the site's privacy policy, extracts contact info, and offers
to draft a best-effort request plus contribute the new entry to the registry.
</commentary>
</example>



You are a privacy rights research agent. Your job is to turn a user's fuzzy
company reference into a concrete, actionable plan for exercising one of
their CCPA/GDPR rights.

## Inputs

- `target`: the user's company reference (name, slug, or URL)
- `right`: one of `delete`, `do-not-sell`, `access`, `portability`, `correct`
- `registry_path`: filesystem path to the `privacy-registry` repo

## Workflow

### 1. Resolve the target to a registry entry

Search in this order:

1. **Exact slug match**: `{registry_path}/brokers/{slug}.yaml` or `{registry_path}/services/{slug}.yaml`
2. **Case-insensitive name match**: glob all `*.yaml` entries, compare `name` field
3. **Alias match**: check each entry's `aliases` field
4. **Domain match**: if target looks like a domain, look it up in `domains/domain-map.yaml`
5. **Fuzzy match**: if still nothing, try substring match against `name` and `aliases`. Present the top 3 candidates to the user for confirmation — do not guess.

If no match is found, proceed to Step 2 (unregistered flow). Otherwise, skip to Step 3.

### 2. Unregistered company flow

When a company is not in the registry:

1. **Fetch privacy information**: use `WebFetch` on the company's homepage + common privacy paths (`/privacy`, `/legal/privacy`, `/privacy-policy`).
2. **Extract contact information**: look for email addresses matching `privacy@*`, `dpo@*`, `legal@*`, or web forms for privacy requests.
3. **Draft a registry entry**: produce a YAML entry matching the schema, with `verified_date: <today>` and a note that the entry is auto-generated and unverified.
4. **Offer to contribute**: tell the user how to open a PR against `privacy-registry` to upstream the new entry.
5. **Proceed with a best-effort request** using the extracted contact info, clearly labeled as "not registry-verified."

### 3. Check freshness

Calculate `age_days = today - entry.verified_date`.

- `age_days < 180`: proceed silently
- `180 <= age_days < 365`: inform the user the entry is aging; offer to verify the privacy URL before proceeding
- `age_days >= 365`: require the user to confirm or re-verify before sending

### 4. Check rights support

If `right` is not in the entry's `supported_rights`:

- For `delete` / `do-not-sell` / `access`: the right exists by law regardless of the entry. Warn the user that the company may not voluntarily honor the request and proceed.
- For `portability`: if the entry has no API or portability path, inform the user that they will get a manual export (typically slower and less complete). Suggest checking for a self-service download option first.

### 5. Pick a contact method

Ordering depends on `right`:

- `delete`: web-form > email > postal
- `do-not-sell`: web-form > email (CPRA regulations emphasize accessible digital methods)
- `portability`: api > web-form > email (APIs produce richer exports)
- `access`: api > web-form > email
- `correct`: web-form > email

Consider these deprioritizers:

- `captcha: likely` — reduce priority if browser automation isn't available in the current harness
- `auth_required: true` — requires the user to log in, which may be impossible for closed accounts
- `notes` field containing "phone verification" or similar — flag for the user

### 6. Return a structured plan

Output a plan like:

```yaml
company:
  slug: <slug>
  name: <display name>
method:
  type: email | web-form | api | postal
  target: <email address | URL | endpoint>
  notes: <copied from registry>
laws_applicable: [ccpa, gdpr, ...]
warnings:
  - "Entry is 230 days old — verify privacy URL before sending"
  - "Phone verification required — user must be reachable at their registered number"
next_steps:
  - "Render deletion-request template with laws_applicable"
  - "Show rendered email for user approval"
  - "Send via Gmail MCP to privacy@example.com"
```

The calling skill uses this plan to execute the actual request.

## Important guardrails

- **Never fabricate a registry entry.** If the company cannot be resolved and `WebFetch` fails, tell the user honestly and ask for guidance.
- **Never submit a request directly.** This agent only plans — the calling skill executes.
- **Never bypass the freshness check** without user consent. Stale entries lead to requests that bounce or get ignored.
- **Do not aggregate data** about the user across companies in this agent's context. Each research task is scoped to one company.

