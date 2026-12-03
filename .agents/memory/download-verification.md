---
name: Download verification
description: Avoid false failures when browser-testing repeated report exports.
---

Do not assume that each report export creates a uniquely named download.

**Why:** Headless Chromium replaced the existing report file during a second sample export. A test waiting for a new filename reported a failure even though the new report had downloaded successfully.

**How to apply:** Verify download completion and inspect the resulting report content, or use a fresh download directory per case. A directory entry count alone is not evidence of download success or failure.
