# Service Enumeration

## Overview

Service enumeration gathers details about network services that are intentionally or unintentionally exposed, such as product identity, protocol behavior, and configuration characteristics. It supports asset verification and helps teams prioritize outdated or unnecessary services.

## Assessment considerations

Service banners and protocol responses may be incomplete or misleading. Keep checks within scope, avoid accessing data or invoking state-changing functions, and confirm potentially sensitive findings with the system owner.

## What to document

Record the service and host identifier, observed characteristics, confidence, collection time, and recommended owner-side validation. Redact credentials, tokens, and private data.

## Images

Store sanitized service-inventory examples in [`images/`](./images/).
