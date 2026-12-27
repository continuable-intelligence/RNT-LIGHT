# Security

## Report a vulnerability privately

Use [GitHub private vulnerability reporting](https://github.com/continuable-intelligence/RNT-LIGHT/security/advisories/new).
Keep the report and follow-up in that thread until a disclosure is agreed.
Include the affected commit or tag, the relevant file, the impact and a small,
safe way to reproduce the problem. Remove credentials and personal data.

We review reports against `main` and the latest tagged release. Reports about
older versions are welcome when they help identify a problem that still applies.

This policy covers code execution during builds, dependencies, automation,
the integrity of published artifacts and the verification tools. A question
about a theorem, hypothesis, citation or measurement belongs in a public
[issue](https://github.com/continuable-intelligence/RNT-LIGHT/issues/new/choose)
unless it also exposes a security vulnerability.

## Pull requests from forks

The build executes code from the proposed revision. GitHub requires maintainer
approval before running workflows from external contributors' forks. Review the
proposed revision, including changes to the build, tests and dependencies, before
approving execution. Repeat the review when the revision changes.

The release job uses the `pull_request` event for proposed changes, read-only
repository contents and a checkout without persisted credentials. Approval to
run a check is separate from the decision to merge. Changes to `main` require a
pull request and a successful **Green release gate**.
