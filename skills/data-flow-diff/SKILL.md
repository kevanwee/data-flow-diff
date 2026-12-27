---
name: data-flow-diff
description: Compare two records of how a system processes personal data and flag privacy-relevant changes such as new countries, recipients, sensitive data or longer retention, checked against the organisation's own policy. Use for "what changed in our data processing", a new vendor or release that needs a privacy review, or updating a record of processing.
---

# data-flow-diff

Show what changed in how a system handles personal data, and which changes break the organisation's policy.

## Before you start

- Run the `data-flow-diff` command; do not redo its work by hand. If the command is not found, ask the user before
  installing it from GitHub:
  `python -m pip install "data-flow-diff @ git+https://github.com/kevanwee/data-flow-diff.git"`.
  If it cannot be installed, say that the check was not run.
- Work only from files the user supplied or named. Never use an example from this skill's own folder
  as if it were the user's document.
- You need three JSON files: the processing before, the processing after, and the policy. Run
  `data-flow-diff schema manifest` and `data-flow-diff schema policy` for the formats.

## Prepare the files

If the user has a spreadsheet or description instead of JSON:

1. Write one flow for each movement of data, with a short stable `id`. The same flow must have the same
   `id` in both files, or it appears as one removal and one addition.
2. Use the same words for the same thing in all three files, such as `health` in both the flow and the
   policy. Values are compared exactly. Countries are two-letter codes such as `SG`.
3. Use `null` for unknown retention, encryption or lawful basis. Never fill in a likely value.
4. Take the policy limits from the organisation's own policy. If there is none, ask. Do not invent one or
   present it as the law.
5. Show the user the files and have them confirm the facts before comparing.

## Compare

```bash
data-flow-diff compare before.json after.json --policy policy.json --out <new folder>
```

Read `report.md`. Then run `data-flow-diff verify <folder>` and give the user `review.html`, which opens in a browser and
works offline. The person responsible confirms, corrects or dismisses each finding there and downloads
`review-decisions.json`. Finish with:

```bash
data-flow-diff finalize <folder> --decisions review-decisions.json --out <new folder>
```

Never write or fill in the decisions file yourself. It records a person's judgement.

## Rules

- Policy checks run on every flow in the new version, so a finding may be an old problem. Say which.
- Exit code 0 means the comparison ran. It does not mean the processing is lawful.
- The tool reads what was declared. It does not inspect systems or network traffic.
- A policy finding is not a finding that the PDPA or any other law was breached.

**Report:** each change and its effect, policy findings by severity, facts still unknown, and what the
privacy lead must decide.
