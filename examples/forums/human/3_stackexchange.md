## Source: Stack Overflow (2024-2026)
**Context:** Human-written answer to a technical question

> This happens because the API changed in version 3.2, but the documentation wasn't updated until the patch release. The fix is straightforward — you need to pass an additional parameter when calling the endpoint. Here's what worked for me: set `timeout=30` and add `"retry": true`. I've been running this in production for about six months without issues.

**Why this is human SO-style:** Gets straight to the point ("This happens because..."), gives a specific version number, provides concrete fix with code, shares personal experience ("I've been running this"), and ends with reassurance rather than a summary.