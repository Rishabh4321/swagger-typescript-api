---
"swagger-typescript-api": patch
---

Skip component sections that have no value, such as `headers:` with nothing under it, instead of failing with "Cannot convert undefined or null to object".
