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
