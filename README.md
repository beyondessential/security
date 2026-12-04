We appreciate your efforts to responsibly disclose your findings, and will make every effort to acknowledge your contributions.

# Bug bounties

BES does not operate a bug bounty program.

## Beg bounties

[Beg bounties](https://www.troyhunt.com/beg-bounties/) will not be accepted either.

By all means, if you find an *actual* security vulnerability then contact us and tell us what it is.
If you find something awesome then we'd love to send you some stickers.
But if you've just run some automated tooling, found something trivial then reached out with the expectation of cashing in, you're going to be disappointed.

# Reporting

For any BES software, including Tamanu and Tupaia, [use this repository's private vulnerability reporting page](https://github.com/beyondessential/security/security/advisories/new).
Name the affected product and repository in the title or description, and write the description using the [advisory template](ADVISORY_TEMPLATE.md).

If you can't use GitHub, or you're not sure, email [security@bes.au](mailto:security@bes.au).

Please don't open a public issue or pull request describing a vulnerability, and don't use the security advisory pages of our other repositories: they are switched off.

You may also wish to consult [our security.txt file](https://bes.au/.well-known/security.txt).

The BES security team will send a response indicating the next steps in handling your report.
After the initial reply to your report, the security team will keep you informed of the progress towards a fix, and may ask for additional information or guidance.

# Scope

BES runs a number of test sites. These are out of scope for data breaches and credential compromise.

BES is frequently found when researching systems that we interact with but do not develop.
You may be looking for:
- [mSupply Foundation](https://msupply.foundation/)
- [SENAITE](https://www.senaite.com/)

Report security bugs in third-party modules to the person or team maintaining the module.
For Node.js projects, you can also report a vulnerability through the [npm contact form](https://www.npmjs.com/support) by selecting "I'm reporting a security vulnerability".

# Published advisories

Our published advisories are listed on [this repository's advisories page](https://github.com/beyondessential/security/security/advisories).
Each states which product it concerns, and the identifier it was previously published under where it first appeared on another repository.

# Acknowledgments

Reporters of published advisories are credited on the advisory itself.

- (2025-02-10) Omri — A DNS configuration issue
