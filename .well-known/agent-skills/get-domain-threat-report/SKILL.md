---
name: get-domain-threat-report
description: Retrieve a timestamped PhishDestroy evidence record for a domain and distinguish stored observations from current live state.
---

# Get a domain report

Use these resources:

- Human report: `https://phishdestroy.io/domain/{domain}/`
- Machine-readable report: `https://phishdestroy.io/domain/{domain}/llm.txt`
- List lookup: `https://api.destroy.tools/v1/check?domain={domain}`

Report source timestamps with every detection. A zero-detection snapshot or missing list entry is not proof of safety. Use the live probe separately when current availability matters.
