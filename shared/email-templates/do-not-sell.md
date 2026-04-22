---
name: do-not-sell
description: Template for CCPA §1798.120 / CPRA opt-out of sale and sharing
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
---

Subject: Request to Opt Out of Sale and Sharing of Personal Information — {{consumer_name}}

To Whom It May Concern at {{company_name}},

I am writing to exercise my right to opt out of the **sale** and **sharing** of my personal information under the California Consumer Privacy Act (CCPA), Cal. Civ. Code § 1798.120, as amended by the California Privacy Rights Act (CPRA).

## Identification

- **Name**: {{consumer_name}}
- **Residence**: {{consumer_state}}
- **Email address(es) associated with my account(s)**: {{consumer_email}}
{% if additional_identifiers %}
- **Additional identifiers**: {{additional_identifiers}}
{% endif %}

## Request

I direct {{company_name}} to:

1. **Cease the sale** of my personal information to any third party.
2. **Cease the sharing** of my personal information for cross-context behavioral advertising, as defined by Cal. Civ. Code § 1798.140(ah).
3. **Notify any third parties** to whom you have previously sold or shared my personal information to also cease further sale or sharing.
4. **Honor the Global Privacy Control (GPC) signal** sent by my browser, consistent with CPRA regulations (11 CCR § 7025).
5. **Confirm in writing** that these instructions have been implemented, including:
   - The date the opt-out was processed
   - The categories of personal information that were being sold or shared prior to this request
   - The third parties to whom my personal information was sold or shared in the preceding 12 months

## Response timeline

Please acknowledge this request promptly and implement the opt-out within **15 business days** as required by Cal. Civ. Code § 1798.135(c)(3).

## Contact

Please respond to this request at: {{consumer_email}}

I reserve all rights available to me under applicable privacy laws.

Sincerely,

{{consumer_name}}
