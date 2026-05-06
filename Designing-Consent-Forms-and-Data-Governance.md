> **Target audience**: Researchers and Educators, Product Teams and Platform Developers, Project Managers and Coordinators

---

## Table of Contents

- [Introduction](https://github.com/XR2Learn/.github/wiki/_new#1-introduction)
- [Why Consent and Data Governance Matter](https://github.com/XR2Learn/.github/wiki/_new#2-why-consent-and-data-governance-matter)
- [Before Writing a Consent Form](https://github.com/XR2Learn/.github/wiki/_new#3-before-writing-a-consent-form)
- [Recommended Consent Form Structure](https://github.com/XR2Learn/.github/wiki/_new#4-recommended-consent-form-structure)
- [Research vs Business Purposes](https://github.com/XR2Learn/.github/wiki/_new#5-research-vs-business-purposes)
- [Practical Design Considerations](https://github.com/XR2Learn/.github/wiki/_new#6-practical-design-considerations)
- [Suggested Governance Workflow](https://github.com/XR2Learn/.github/wiki/_new#7-suggested-governance-workflow)
- [EU Regulations and Useful Resources](https://github.com/XR2Learn/.github/wiki/_new#8-eu-regulations-and-useful-resources)
- [Minimal Starter Template](https://github.com/XR2Learn/.github/wiki/_new#9-minimal-starter-template)
- [Realistic Example](https://github.com/XR2Learn/.github/wiki/_new#10-realistic-example)
- [Final Notes](https://github.com/XR2Learn/.github/wiki/_new#11-final-notes)

---

## Introduction

This page provides a practical starting point for designing participant consent workflows and data-governance processes for research studies, educational pilots, XR environments, and digital products.

The structure is intentionally general-purpose so that institutions, researchers, educators, and developers can reuse it across different contexts while aligning with European data protection expectations such as the General Data Protection Regulation (GDPR).

> [!WARNING]
> This page does not constitute legal advice. Always consult your institutional Data Protection Officer (DPO) or legal team when preparing official documents.*

---

## Why Consent and Data Governance Matter

Activities involving human participants may include the collection of:

- personal identifiers
- behavioural or interaction data
- survey responses
- video or audio recordings
- biometric or motion-related information

Clear governance improves transparency, supports ethical practice, and helps align with GDPR principles.

> ℹ  GDPR Article 5 establishes principles such as lawfulness, fairness, transparency, and data minimisation, which form the foundation of responsible consent design.

---

## Before Writing a Consent Form

Clarify these elements before drafting any document.

> ℹ  defining scope early supports accountability and purpose limitation requirements (Articles 5 and 24 GDPR).

### Data Types

Define precisely what will be collected:

- personal data (name, email, demographics)
- interaction or telemetry data
- media recordings
- anonymous or pseudonymised metrics

> ℹ  being explicit about data categories supports transparency obligations under Articles 12–14 GDPR.

### Purpose of Processing

State clearly:

- research objectives
- evaluation goals
- operational or product-related uses

> ℹ  GDPR requires purposes to be specified and explicit (Article 5(1)(b)), which is why separating contexts is important.

### Roles and Responsibilities

Identify:

- data controller
- data processors
- collaborators or partners

> ℹ  clarifying roles supports accountability and record-keeping obligations (Article 30 GDPR).

### Retention Strategy

Decide in advance:

- storage duration
- anonymisation or deletion timeline

> ℹ  defined retention aligns with the storage limitation principle (Article 5(1)(e)).

---

## Recommended Consent Form Structure

### Study Overview

Include:

- study title
- plain-language description
- expected duration
- contact information

> ℹ  clear and accessible wording supports transparency requirements (Articles 12–14 GDPR).

### Data Collected

List concrete categories such as:

- profile information
- interaction logs
- questionnaires
- recordings when applicable

> ℹ  participants must understand what data is processed and why (Articles 13–14 GDPR).

### Storage and Security

Describe safeguards clearly:

- storage location
- access restrictions
- encryption or pseudonymisation

A common best practice is to store consent records separately from research datasets.

> ℹ  these practices reflect data protection by design and security obligations (Articles 25 and 32 GDPR).

### Data Sharing and Publication

Clarify whether data will be shared with partners, used in publications, or released in anonymised form.

> ℹ  transparency about recipients and transfers is required under Articles 13–14 GDPR.

### Participant Rights

Participants should be informed that they may:

- request access to their data
- correct inaccuracies
- request deletion
- withdraw consent

> ℹ  these rights correspond to GDPR Articles 15–22.

### Explicit Consent Statements

Use modular checkboxes rather than a single approval line.

> ℹ  granular consent helps meet conditions for valid consent under Article 7 GDPR.

Examples:

- I agree to participate in this study
- I allow anonymised data to be used in research outputs
- I agree to audio or video recording when applicable

---

## Research vs Business Purposes

Consent forms should clearly distinguish between research activities and business or operational data use.

> ℹ  GDPR’s purpose-limitation principle (Article 5(1)(b)) requires that different processing contexts are clearly defined.

### Research Purposes

Typical characteristics:

- academic or educational research
- pilot studies or evaluations
- aggregated or anonymised publications
- possible ethics review processes

Considerations:

- prioritise anonymisation or pseudonymisation
- clearly communicate scientific or educational intent

> ℹ  research activities may apply safeguards described in Article 89 GDPR.

### Business or Operational Purposes

Examples include:

- product improvement
- analytics supporting platform operations
- internal reporting or commercial development

Considerations:

- avoid framing operational analytics as research
- be transparent about commercial context

If both purposes apply, describe them separately and explain how data flows between contexts.

---

## Practical Design Considerations

- Keep forms readable and avoid excessive legal jargon while remaining transparent.
- Provide a short summary at the top to support informed consent.
- Minimise identifiable data when possible.
- Plan withdrawal workflows before data collection starts.
- Maintain consistent terminology across documents.

> ℹ  these practices reflect transparency (Articles 12–14), data minimisation (Article 5), and consent withdrawal requirements (Article 7 GDPR).

---

## Suggested Governance Workflow

1. Draft consent template
2. Validate with ethics or legal review
3. Pilot test internally
4. Store consent separately from datasets
5. Document retention timelines

> ℹ  separating consent and operational data supports privacy-by-design principles (Article 25 GDPR).

---

## EU Regulations and Useful Resources

- GDPR Overview: [https://gdpr.eu/](https://gdpr.eu/)
- European Commission Data Protection Portal: [https://commission.europa.eu/law/law-topic/data-protection\_en](https://commission.europa.eu/law/law-topic/data-protection_en)
- European Data Protection Board Guidelines: [https://edpb.europa.eu/](https://edpb.europa.eu/)

Relevant GDPR references when designing consent and governance processes include:

- Article 5 – Principles of processing
- Article 6 – Lawfulness of processing
- Article 7 – Conditions for consent
- Articles 12–14 – Transparency and information
- Article 25 – Data protection by design and by default
- Article 32 – Security of processing
- Article 35 – Data Protection Impact Assessments
- Article 89 – Safeguards for research purposes

---

## Minimal Starter Template

```
# Participant Consent Form

## Study Description
[Short explanation]

## Data Collected
[List]

## Purpose
[Research / evaluation / operational use]

## Legal Basis
Explicit informed consent (GDPR Art. 6(1)(a))

## Storage and Retention
[Where + duration]

## Participant Rights
Access, correction, deletion, withdrawal

## Consent
[Checkbox statements]
```

---

## Realistic Example

Below is a simplified example illustrating how a short consent section could look in practice.

> ## Participant Consent – Interactive XR Session
>
> ### Study Description
>
> You are invited to take part in a 20-minute interactive session designed to evaluate user experience in an immersive learning environment.
>
> ### Data Collected
>
> - anonymised interaction logs
> - optional questionnaire responses
> - video recording of the session (optional)
>
> ### Purpose
>
> Data will be used for educational research and to improve the platform’s usability.
>
> ### Storage and Retention
>
> Data is stored on EU-based institutional servers and retained for 24 months before anonymisation.
>
> ### Participant Rights
>
> You may request access, correction, or deletion of your data at any time by contacting the research team.
>
> ### Consent
>
> ☐ I agree to participate<br>
> ☐ I allow anonymised data to be used in research publications<br>
> ☐ I agree to optional video recording

---

## Final Notes

This template is intended as a starting framework rather than a final legal document. Adapt wording and structure according to institutional policies, national legislation, and ethics committee requirements.

A consistent governance structure helps make research safer, clearer, and more respectful for everyone involved.

---

## Related content

### Wiki articles

- [Scientific Validity](https://github.com/XR2Learn/.github/wiki/Scientific-Validity)
- [The Educational Framework](https://github.com/XR2Learn/.github/wiki/The-XR2Learn-Educational-Framework)

### XR2Learn resources

- [Community Forum](https://forum.xr2learn-marketplace.eu/)
- [XR2Learn Platform](https://xr2learn.eu/)

