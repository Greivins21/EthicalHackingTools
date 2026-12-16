# Logging and Evidence

## Overview

Logging provides a record of security-relevant events, while evidence handling preserves the accuracy and integrity of assessment observations. Both are essential for incident response, auditability, and reproducible findings.

## Good practice

- Obtain evidence only within the approved scope and minimize sensitive content.
- Preserve timestamps, source context, and collection methods.
- Store evidence in access-controlled locations and redact secrets in reports.
- Follow retention, chain-of-custody, and disposal requirements set by the system owner.
- Never modify or remove production logs as part of an assessment.

## What to document

Describe the control examined, evidence source, collection time, integrity precautions, limitations, and any redactions. Screenshots should exclude credentials, tokens, and personal data.

## Images

Store sanitized examples of log views or evidence workflows in [`images/`](./images/).
