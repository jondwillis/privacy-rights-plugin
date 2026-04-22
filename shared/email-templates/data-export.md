---
name: data-export
description: Template for CCPA §1798.100(d) / GDPR Art. 20 data portability requests
variables:
  - name: company_name
    required: true
  - name: consumer_name
    required: true
  - name: consumer_email
    required: true
  - name: consumer_state
    required: true
  - name: additional_identifiers
    required: false
  - name: laws_applicable
    required: true
  - name: preferred_format
    description: Desired export format (default "machine-readable and commonly-used")
    required: false
---

Subject: Request to Access and Export My Personal Information — {{consumer_name}}

To Whom It May Concern at {{company_name}},

I am writing to exercise my right to access and receive a copy of my personal information under the following privacy laws applicable to your organization:

{% if "ccpa" in laws_applicable %}
- The **California Consumer Privacy Act (CCPA)**, Cal. Civ. Code § 1798.100(d) (right to data portability) and § 1798.110 (right to know).
{% endif %}
{% if "gdpr" in laws_applicable %}
- The **General Data Protection Regulation (GDPR)**, Article 15 (right of access) and Article 20 (right to data portability).
{% endif %}
{% if "lgpd" in laws_applicable %}
- The **Brazilian General Data Protection Law (LGPD)**, Article 18(V).
{% endif %}

## Identification

- **Name**: {{consumer_name}}
- **Residence**: {{consumer_state}}
- **Email address(es) associated with my account(s)**: {{consumer_email}}
{% if additional_identifiers %}
- **Additional identifiers**: {{additional_identifiers}}
{% endif %}

## Request

I request that {{company_name}} provide me with a complete copy of my personal information, including:

1. **All personal information you have collected** about me, in all categories, including:
   - Information I provided directly
   - Information collected automatically (device data, usage logs, location, etc.)
   - Information received from third parties
   - Information **inferred or derived** from my activity (profiles, scores, segments, predictions)
2. **The sources** from which you collected each category of personal information.
3. **The business or commercial purposes** for which each category was collected.
4. **The categories of third parties** to whom you have disclosed, sold, or shared each category.
5. **Specific third-party recipients** of my personal information in the preceding 12 months, where available.

## Format

Please provide the export in a **{{preferred_format | default: "structured, commonly-used, and machine-readable format (e.g., JSON or CSV)"}}**, consistent with the portability rights referenced above.

If a secure download link is used, please ensure it:
- Requires authentication tied to my verified identity
- Remains accessible for at least 14 days
- Is delivered over HTTPS

## Response timeline

{% if "ccpa" in laws_applicable %}
Please acknowledge receipt of this request within **10 business days** and respond substantively within **45 calendar days** as required by Cal. Civ. Code § 1798.130(a)(2).
{% elif "gdpr" in laws_applicable %}
Please respond to this request within **one month** as required by GDPR Art. 12(3).
{% endif %}

## Contact

Please respond to this request at: {{consumer_email}}

I reserve all rights available to me under applicable privacy laws.

Sincerely,

{{consumer_name}}
