# Advisory template

Use this for the description of a report submitted through [private vulnerability reporting](https://github.com/beyondessential/security/security/advisories/new), and for the advisories we write ourselves.
The headings are GitHub's own, so the text is ready to publish once we have fixed the issue.

Before you paste it in:

- Replace every `<…>` placeholder and delete the instructions in comments.
- Name the product and repository in the **title** too, for example `Tamanu: Central server accepts forged tokens when no auth secret is configured`.
- Keep the published sections short and factual. A reader should understand the problem, whether they are affected, and what to do, in under a minute.
- Put everything else (the full write-up, proof of concept, request and response samples, file and line references) in the final section, which we remove before publication.
- If an AI tool helped prepare the report, reproduce the issue yourself first and report only what you confirmed. State what you tested against, and say so where something was not tested.

Do not include real patient data, credentials or secrets, and do not test against systems you do not own or have permission to test.

---

## Template

```markdown
<!-- Title (set in the GitHub form, not here): "<Product>: <what goes wrong, in one line>" -->

### Impact

<!-- Who can do what, to what, under which conditions. Say what an attacker needs first
(unauthenticated, any logged-in user, a specific role, network position). Say how a
deployment can tell whether it is affected, and which configurations are not. Do not
include exploit steps. -->

### Patches

<!-- What the fix changes, in a sentence or two. Leave the version out: it is set in the
"Patched versions" field. If you have not got a fix, write "No fix yet." -->

### Workarounds

<!-- Configuration or operational steps that reduce or remove the risk until the fix is
installed, and what they cost. Write "None." if there are none. -->

### References

<!-- Optional: the change that introduced the issue and the first version containing it,
and links to related advisories or documentation. Do not link to the proof of concept. -->

---

<!-- EVERYTHING BELOW THIS LINE IS REMOVED BEFORE PUBLICATION -->

### Report details

- Product and repository: <e.g. Tamanu, beyondessential/tamanu>
- Versions or commit tested: <release tag or commit hash>
- Component and files: <paths, routes, functions>
- Weakness: <CWE identifier, if known>
- Severity: <your CVSS vector or a plain-language rating, and why>

### Reproduction

1. <Smallest set of steps that shows the problem, with any setup it needs.>

### Suggested fix

<!-- Optional. A patch or a description of one. -->

### Disclosure

- Embargo or disclosure date you want, if any: <date>
- Name to credit, and a GitHub username if you have one: <name>
```

## Fields to set in the GitHub form

| Field | What to enter |
| :---- | :------------ |
| Ecosystem | `other` unless the affected component is a published package |
| Package name | The component affected, for example `@tamanu/central-server` |
| Affected versions | A range such as `>= 2.45.0, < 2.69.0`. Leave the upper bound open if no fix exists |
| Patched versions | Leave empty until a fixed release exists |
| Severity | CVSS or a severity level; we confirm it when triaging |
| Weaknesses | One or more CWE identifiers |
