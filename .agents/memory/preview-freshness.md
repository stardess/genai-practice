---
name: Stale development previews
description: Diagnose outdated preview content separately from server health.
---

A healthy workflow and HTTP 200 response do not prove the user's preview is showing the latest HTML.

**Why:** The user continued seeing an older empty form after refreshes; a fresh URL with a query parameter showed the updated report, and the user confirmed it worked.

**How to apply:** When the visible preview disagrees with the current source, compare distinctive text in the served HTML with a fresh screenshot. Try a cache-busting query parameter before repeatedly restarting or changing the app. Treat this as a diagnostic, not proof that every preview problem is caching.
