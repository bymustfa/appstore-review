# App Store review procedure

## 0. Optional inputs

**Compliance playbook (optional).** The scan in step 2 is much stronger with the third-party
[app-store-compliance](https://github.com/mjmirza/app-store-compliance) playbook and its guard script. This skill
does not ship them; the user installs them separately under that project's own license. Look for the playbook
folder (call it `$PB`) in this order and use the first that exists:

1. `$APP_STORE_COMPLIANCE_DIR`
2. `~/.claude/skills/app-store-compliance`
3. `~/.agents/skills/app-store-compliance`

Look for the guard script at `$PB/agent-os/hooks/app-store-compliance-guard.sh`, then
`~/.claude/hooks/app-store-compliance-guard.sh`. If a file a step names is missing, skip that command and say so
in the report. If there is no playbook at all, do the manual scan in step 2b and tell the user once that the
playbook would add automated checks.

**Project overlay (optional).** If the project root has an `APPSTORE-REVIEW.md`, read it before step 2. It holds
project rules (legal URLs, wording rules, accepted exceptions, known false positives). Where it differs from this
file, it wins for that project.

## 1. Find the target

- Use the path in the arguments; otherwise the current working directory.
- Pick the iOS folder: `<project>/ios` if present, else the project itself if it holds an `.xcodeproj`,
  `.xcworkspace` or `Package.swift` app target. Flutter, React Native, Expo and Capacitor apps count; scan their
  `ios/` folder and their shared sources.
- Never scan from a root that also holds build output (`build/`, `.build/`, `DerivedData`, `Pods/`) or other
  checkouts (for example `.claude/worktrees/`): they produce findings for code that does not ship.
- If no iOS project is found, say so and stop.
- Note the git branch and whether the working tree is dirty.

## 2. Run the checks

### 2a. With the playbook

These commands only read the project. The guard writes scratch files to the system temp folder; if a sandbox
blocks that ("cannot create temp file"), ask the user to allow it or run it themselves.

```bash
bash "<guard script>" "<ios folder>"
python3 "$PB/scripts/accessibility-audit.py" "<ios folder>"
python3 "$PB/scripts/deadline-checker.py" --brief
```

For every `PrivacyInfo.xcprivacy` outside build folders:
`python3 "$PB/scripts/validate-privacy-manifest.py" <file>`

If the project has a pulled store listing (`metadata/` or `fastlane/metadata`):
`python3 "$PB/scripts/metadata-audit.py" <dir>`

Do not run scripts that write report files into the project (for example `release-audit.py`).

### 2b. Without the playbook

Search the sources yourself for each item in [checklist.md](checklist.md) marked **(scan)**. Record a finding with
the rule, the file and line, and a severity: critical (certain rejection), high (likely rejection), medium (risk
or review delay).

## 3. Verify every critical and high finding

Pattern scans are noisy. For each critical or high finding, open the cited file and line (or search the sources
when no line is given) and classify it:

- **Real**: the code really breaks the rule.
- **False alarm**: say in one line why.
- **Manual**: only App Store Connect or a person can confirm it.

Common false-alarm shapes (check them anyway; they are not automatic passes):
- Missing privacy policy: the scan looks for a literal like `privacyPolicy`. Search for `/privacy` URLs and
  localized string keys, and confirm a screen opens them.
- Subscription "hard to cancel": matches words like "call ... cancel" in networking or concurrency code.
- Insecure storage: fires when `UserDefaults` and the word "token" appear anywhere. Check what is actually stored.
- Dynamic Type: a fixed font size on an icon inside a fixed frame is fine; body text must scale.
- Custom URL scheme: not a rejection cause on its own; Universal Links are a recommendation.
- Debug fixtures and mock purchases: fine behind `#if DEBUG`; a copy that reaches Release is real.
- Anything whose path sits in build output, `Pods/` or another checkout.

Medium findings: list them briefly and verify only those that look like real review risk.

With the playbook, also read `$PB/docs/APPLE.md` and the matching
`$PB/references/guidelines/by-app-type/<type>.md` for the kind of app.

## 4. Manual checks

If `<ios folder>/.app-review-readiness.json` exists (the playbook's readiness file), every item that is not
`pass` or `n/a`, or whose `checked_on` date is stale, goes into the manual list.

Always add the items in [checklist.md](checklist.md) marked **(console)** that apply to this app: a code scan
cannot see them.

## 5. Report

1. **Verdict** on one line: `READY`, `BLOCKED` (a real critical exists) or `READY, manual checks open`.
2. **To fix**: a table of real findings only, by severity: rule, App Review Guideline number, `file:line`, the
   concrete fix.
3. **False alarms**: one line each, with the reason.
4. **For you to check**: the App Store Connect and device checks no scan can cover.
5. **Upcoming deadlines**: only Apple requirements within 60 days that apply to this app (from the playbook's
   deadline checker when present).

End by asking whether to fix the real findings. Fix nothing before the user says yes. When fixing: work on the
current branch, commit nothing unless asked, re-run the checks afterwards and report the new verdict.
