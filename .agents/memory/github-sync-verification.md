---
name: GitHub sync verification
description: Distinguish reported source-control connection status from successful authenticated writes.
---

Do not treat a healthy GitHub connection, repository OAuth scope, or successful public fetch as proof that authenticated pushes work.

**Why:** Source-control status and attachment checks reported healthy access while git rejected the push credential. Reconnect dialogs then disagreed about the connection's existence, so repeated setup attempts did not repair the problem.

**How to apply:** Check the actual push outcome and compare local and remote commits before claiming synchronization. After a bounded authorization-recovery attempt, report the blocker and leave the remote untouched rather than repeatedly presenting failing connection dialogs or asking for raw credentials.
