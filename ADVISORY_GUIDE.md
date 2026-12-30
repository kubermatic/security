# How we structure a security advisory

These rules are for the Kubermatic security team. They apply to every advisory in this repository, no matter where the report comes from. If you want to report a vulnerability, please read [SECURITY.md](SECURITY.md).

## Where a report starts

| Source | Status at the start | Who brings it into this structure |
|---|---|---|
| GitHub report from outside | Triage | The product lead, before the report is accepted |
| Email to security@kubermatic.com | Draft | The person who answers the email |
| Found by us | Draft | The person who found it |

## Rule: no report leaves Triage without the full structure

Accept a report only when all points are done:

- [ ] The title follows `<Product>: <what an attacker can do>`
- [ ] No answer still says "Please choose". GitHub cannot block this, so ask the reporter
- [ ] "Affected products" has one row for each package and release line
- [ ] The description starts with the table below
- [ ] The severity is set, or the table says who will rate it
- [ ] The table names an owner
- [ ] It is not a duplicate. If it is, name the new reporter in the table of the existing advisory, close the new report and tell the reporter why

## Affected products

- One row for each release line: `>= 2.31.0, <= 2.31.5`, then `>= 2.30.0, <= 2.30.11`
- Use the [package names](SECURITY.md#package-names) from SECURITY.md
- Leave "Patched versions" empty until the fix is released
- If a new patch release comes out without the fix, raise the upper number

## Table at the start of the description

```markdown
> **Internal draft. Rewrite this text before publishing.**

| Field | Value |
|---|---|
| Product | |
| Component | |
| Edition | |
| Affected releases | |
| How checked | |
| Fixed in | |
| Severity | |
| Source | |
| Reporter | |
| Proposed owner | |
| Status | |
| Open questions | |
| To do | |
| Related | |
```

A report from the GitHub form already has the first five answers. Move them into the table.

**Who can read it:** a person who reports through GitHub can read the description and the comments of that advisory. Write only facts there, and discuss internal questions somewhere else. Do not add a reporter to an advisory that has internal notes.

## Before publishing

- [ ] The fix is released, and "Patched versions" is filled in for each release line
- [ ] The table and all internal notes, email addresses and links to private issues are removed
- [ ] The reporter knows the release date and has agreed to the credit
