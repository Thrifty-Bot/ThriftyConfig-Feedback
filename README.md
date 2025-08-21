# ThriftyConfig Issue Tracker

Public tracker for bugs, feature requests, and user feedback for the ThriftyConfig desktop application.

---

## What to File

Report:
- Bugs, crashes, unexpected behavior
- Regressions (worked before, broken now)
- Performance issues
- Usability problems
- Feature/enhancement requests
- Missing or unclear end‑user documentation

Not here:
- Security vulnerabilities (see Security Reporting)
- General hardware questions unrelated to the app
- Commercial / priority support requests

---

## Before Opening an Issue

1. Search existing issues (open & closed).
2. Update to the latest release.
3. Restart the application.
4. Minimize external variables (disconnect nonessential devices).
5. Confirm the problem reproduces consistently (note if intermittent).

---

## Bug Report Guidance

Provide (succinct bullets preferred):

- Version (from About or release tag)
- OS and version
- Steps to reproduce (numbered)
- Expected result
- Actual result (include exact error text if any)
- Frequency (always / intermittent)
- Relevant hardware / configuration
- Attachments: screenshots if UI related
- Log file (see below)

### Log File

Attach the current log file:

Paths:
- Windows: `%APPDATA%/ThriftyConfig/logs/log.tclog`
- macOS: `~/Library/Application Support/ThriftyConfig/logs/log.tclog`
- Linux: `~/.config/ThriftyConfig/logs/log.tclog`

You can use the in‑app feedback dialog to open the log folder.

---

## Feature Requests

Include:
- Problem / workflow pain point
- Desired outcome (what “done” looks like)
- Why it matters / impact
- Current workaround (if any)
- Priority (nice to have / important / blocking)

Requests without problem context may be closed pending clarification.

---

## Labels (Typical)

`bug`, `crash`, `regression`, `performance`, `enhancement`, `ux`, `documentation`, `needs-info`, `duplicate`, `wontfix`, `backlog`, `high-priority`.

Applied at maintainer discretion.

---

## Issue Lifecycle

1. Triage (label / request info)
2. Clarification (`needs-info` if incomplete)
3. Categorization (accepted / duplicate / wontfix)
4. (Optional) Milestone assignment
5. Implementation (linked PR)
6. Closure with resolution note

Issues lacking requested info may be closed after a waiting period.

---

## Security Reporting

Do not open a public issue for security concerns.

Report via email: support@thethriftybot.com

Include:
- Summary
- Impact / potential risk
- Steps or proof of concept

---

## Privacy

Do not include:
- Secrets, tokens, keys
- Personal identifying information
- Proprietary third‑party data

Redact sensitive content in screenshots or logs.

---

## Contributing / Source

All code, contribution guidelines, and license are in the main repository:
https://github.com/Thrifty-Bot/ThriftyConfig

Refer to that repository’s CONTRIBUTING and LICENSE
