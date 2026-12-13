---
name: appstore-review
description: Pre-submission App Store review for an iOS app. Scans the Xcode project for common App Review rejection causes, verifies every finding against the code so false alarms are dropped, and returns a short report of real blockers, false alarms and the manual App Store Connect checks still open. Use when the user types /appstore-review, says an iOS app is ready for the App Store or TestFlight, asks whether an app will pass App Review, or wants a fix plan after a rejection.
license: MIT
argument-hint: "[project path]"
---

# /appstore-review

Review an iOS app before it goes to Apple App Review. Read-only until the user agrees to fixes.

Target: $ARGUMENTS (empty means the current working directory).

Follow [references/procedure.md](references/procedure.md) step by step. It uses
[references/checklist.md](references/checklist.md) for the rules a scan cannot prove.

Key rules:
- Report only findings you have checked in the code. A pattern match alone is not a finding.
- Never say the app is ready while a real critical finding stands.
- Change nothing in the project, and run nothing that writes into it, before the user says yes.
- Reply in the user's language.
