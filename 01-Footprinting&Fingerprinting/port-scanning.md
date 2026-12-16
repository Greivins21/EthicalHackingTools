# Port Scanning

## Overview

Port scanning checks which network ports appear reachable on in-scope hosts. Results can help identify exposed services and compare an observed attack surface with the intended configuration.

## Assessment considerations

Scanning may create noticeable traffic and can trigger monitoring or affect fragile services. Obtain explicit authorization for the hosts, scan intensity, and testing window. Interpret results in context: filtering, transient network conditions, and intermediary devices can produce incomplete or ambiguous observations.

## What to document

Capture the approved target scope, scan profile at a high level, timestamp, vantage point, observed ports, and any validation performed with the system owner. Do not scan unrelated public addresses.

## Images

Place sanitized scan summaries from an authorized lab in [`images/`](./images/).
