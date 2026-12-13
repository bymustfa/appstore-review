# appstore-review

**English** | [Türkçe](README.tr.md)

[![skills.sh](https://skills.sh/b/bymustfa/appstore-review)](https://skills.sh/bymustfa/appstore-review) [![installs](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbymustfa%2Fappstore-review%2Fbadges%2Finstalls.json)](https://skills.sh/bymustfa/appstore-review/appstore-review)

An agent skill that reviews an iOS app before you send it to Apple App Review. It scans the Xcode project for
common rejection causes, checks every finding against the code so false alarms are dropped, and gives you a short
report:

- a one-line verdict: `READY`, `BLOCKED` or `READY, manual checks open`;
- the real findings, with the App Review Guideline, `file:line` and the fix;
- the false alarms, with the reason each one is not a problem;
- the App Store Connect checks no scan can see (privacy labels, age rating, demo account, screenshots).

It reads your project and changes nothing until you say yes to the fixes.

## Install

```bash
npx skills add bymustfa/appstore-review
```

Then, in your agent (Claude Code, Codex, Cursor and others that support skills):

```text
/appstore-review            # the current folder
/appstore-review path/to/app
```

Or just say "is this app ready for the App Store?".

## Optional: the compliance playbook

On its own the skill reviews the project against its [built-in checklist](references/checklist.md). For a deeper,
automated scan, install the third-party
[app-store-compliance](https://github.com/mjmirza/app-store-compliance) playbook and its guard script by following
that project's README. This repo does not include or redistribute it; it is under its own license.

The skill finds the playbook at `$APP_STORE_COMPLIANCE_DIR`, `~/.claude/skills/app-store-compliance` or
`~/.agents/skills/app-store-compliance`.

## Optional: project rules

Put an `APPSTORE-REVIEW.md` in your app's root to add project rules: your legal URLs, wording rules, accepted
exceptions, known false positives. The skill reads it first, and it wins over the defaults for that project.

## What is in the repo

```text
SKILL.md                    entry point the agent loads
references/procedure.md     the review steps
references/checklist.md     iOS App Review rules, by guideline
```

No scripts, no network calls, no hooks.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems privately as described in
[SECURITY.md](SECURITY.md). Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE)
