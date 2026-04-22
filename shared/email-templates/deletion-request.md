---
name: deletion-request
description: Template for CCPA §1798.105 / GDPR Art. 17 deletion requests
variables:
  - name: company_name
    description: The company's name (from registry `name` field)
    required: true
  - name: consumer_name
    description: Full legal name of the requester
    required: true
  - name: consumer_email
    description: Email address(es) associated with the consumer's account(s)
    required: true
  - name: consumer_state
    description: US state of residence (for CCPA jurisdiction) or country (for GDPR)
    required: true
  - name: additional_identifiers
    description: >
      Optional additional data points (phone, address, account ID) to help the
      company identify the consumer's records. Only include what's necessary.
    required: false
  - name: laws_applicable
    description: List of applicable privacy laws from the registry (e.g., ["ccpa", "gdpr"])
    required: true
---

Subject: Request to Delete Personal Information — {{consumer_name}}

To Whom It May Concern at {{company_name}},

I am writing to exercise my right to request deletion of my personal information under the following privacy laws applicable to your organization:

{% if "ccpa" in laws_applicable %}
- The **California Consumer Privacy Act (CCPA)**, as amended by the California Privacy Rights Act (CPRA), Cal. Civ. Code § 1798.105.
{% endif %}
{% if "gdpr" in laws_applicable %}
- The **General Data Protection Regulation (GDPR)**, Article 17 ("Right to Erasure").
{% endif %}
{% if "lgpd" in laws_applicable %}
- The **Brazilian General Data Protection Law (LGPD)**, Article 18(VI).
{% endif %}
{% if "pipeda" in laws_applicable %}
- The **Personal Information Protection and Electronic Documents Act (PIPEDA)**, Principle 4.5.3.
{% endif %}

## Identification

- **Name**: {{consumer_name}}
- **Residence**: {{consumer_state}}
- **Email address(es) associated with my account(s)**: {{consumer_email}}
{% if additional_identifiers %}
- **Additional identifiers**: {{additional_identifiers}}
{% endif %}

## Request

I request that {{company_name}}:

1. **Delete** all personal information you have collected about me, including (but not limited to) personal information you have:
   - Collected directly from me
   - Received from third parties or service providers
   - Inferred from my activity
2. **Direct your service providers and contractors** to delete my personal information from their records.
3. **Notify any third parties** to whom you have sold or shared my personal information to delete it.
4. **Provide written confirmation** of the deletion, including the categories of personal information deleted and the date of deletion.

## Exceptions

I acknowledge that certain categories of personal information may be exempt from deletion under applicable law (e.g., records required for tax compliance, active transactions, or legal obligations). If you invoke any such exception, please specify:

- The specific category of personal information retained
- The statutory basis for the exception (e.g., Cal. Civ. Code § 1798.105(d)(7))
- The expected retention period

## Response timeline

{% if "ccpa" in laws_applicable %}
Please acknowledge receipt of this request within **10 business days** and respond substantively within **45 calendar days** as required by Cal. Civ. Code § 1798.130(a)(2).
{% elif "gdpr" in laws_applicable %}
Please respond to this request within **one month** as required by GDPR Art. 12(3).
{% else %}
Please respond to this request within the timeframe required by applicable law.
{% endif %}

## Verification

If you require additional information to verify my identity, please specify what is required. I will provide only the minimum information necessary for verification, consistent with the data minimization principle.

## Contact

Please respond to this request at: {{consumer_email}}

I reserve all rights available to me under applicable privacy laws.

Sincerely,

{{consumer_name}}
