# Security Policy

## Reporting a vulnerability

Report vulnerabilities privately through GitHub's private vulnerability
reporting:

https://github.com/continuable-intelligence/RNT-LIGHT/security/advisories/new

Please do not open a public issue or pull request for an undisclosed
vulnerability. Include the affected file or workflow, the commit you tested,
reproduction steps, and the impact you expect. Use the advisory thread for
follow-up and coordinated disclosure.

## Scope

This policy covers the repository's executable and release surfaces:

- Lean code, proofs, linters, and test drivers;
- Python tooling and release-gate scripts under `scripts/`;
- the C++17 evaluators and benchmark code;
- GitHub Actions workflows and dependency pins;
- tracked artifacts and documentation validation.

The mathematical claims, evidence classes, and research scope are documented in
`README.md` and `docs/`. Errors in claims or proofs without a security impact
can be reported as ordinary issues.

## Supported versions

Security fixes target the current default branch. There is no separate
long-term-support branch; older commits, forks, and copies outside this
repository are not supported. When possible, test against the latest
default-branch state before reporting.
