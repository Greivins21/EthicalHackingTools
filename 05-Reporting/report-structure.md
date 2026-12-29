# Report Structure

A penetration testing report should provide an organized presentation of the assessment, its findings, and the recommended actions.

## Main Sections

### 1. Cover

The cover should be visually clear and contain the necessary identification and marketing elements, such as:

- Company logo.
- Company name.
- Report title.

### 2. Control Sheet

The control sheet identifies the document and records its history.

Include:

- Report name.
- Version.
- Date.
- Author.
- Serial number.
- Client.
- Document properties, including author, reviewers, and penetration testers.
- Document change history.

### 3. Report Content Index

Provide an index of the report's contents, including:

- Main sections.
- Illustrations.
- Tables.
- Glossary.

### 4. Executive Summary

Provide a brief review of the audit results. This section should be adapted to its audience and use concise, jargon-free language.

Use graphical information where it helps communicate the results.

Recommended sections:

- **Introduction:** Briefly introduce the assessment.
- **Scope:** Identify the systems, IP addresses, or services analyzed. A diagram showing the network perspective from the penetration tester's viewpoint can help clarify which parts were assessed.
- **Timeline:** Summarize the assessment timeline.
- **Summary of results and impact:** Present the weaknesses identified and their impact, prioritizing them by criticality.
- **Summary of recommendations:** Highlight the main actions recommended to address the findings.

### 5. Vulnerability Write-ups

Provide detailed and reproducible information for system and network administrators. There is no extension limit for this section.

Each exploited vulnerability should have its own write-up containing:

| Field | Description |
| --- | --- |
| Title | Name or concise description of the vulnerability. |
| Risk rating | Severity assessment. The CVSS scoring system is recommended. |
| Classification | CWE classification of the vulnerability. |
| Summary | Brief explanation of the finding. |
| Background | Context of the vulnerability and why it matters. |
| Technical details and evidence | Reproducible technical information, including screenshots and commands. |
| Impact | What an attacker could realistically achieve by exploiting the vulnerability. |
| Recommendations | Actionable steps to resolve the issue. |
| References | Sources relevant to the vulnerability. |

### 6. Conclusions

Summarize the overall results of the assessment and the main conclusions.

### 7. References

List the references used in the report.

### 8. Appendices

Include supplementary information that supports the report without interrupting its main content.
