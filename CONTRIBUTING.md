# Contributing to RNT-LIGHT

A useful report connects a precise claim to an example another reader can check.
Open a [new issue](https://github.com/continuable-intelligence/RNT-LIGHT/issues/new/choose)
for a mathematical question, a correction, a reference or a reproduction problem.
For a vulnerability, use the [private reporting channel](SECURITY.md).

## Reproduce a result

Start with a full Git clone. The benchmark validator checks the original source
commit and its ancestry. A source archive or a shallow clone can omit that evidence.
Follow [Reproduction](README.md#reproduction) from the repository root.
The full check uses the pinned Lean toolchain, a C++17 compiler, Python, Node.js
and network access for dependencies and reference links.

```bash
.venv/bin/python scripts/reproduce.py --show-plan
.venv/bin/python scripts/reproduce.py --require-clean
```

The second command expects a clean checkout. During development, omit
`--require-clean` or run a focused check. For example, `lake build RNTTest`
checks the public Lean names and their axiom reports. The command
`.venv/bin/python scripts/check_docs.py --skip-external` checks the local
documentation without contacting the linked publications.

## Propose a change

- Identify the claim, hypothesis, observable or command affected. For a theorem,
  include its Lean name. For a citation, include a stable source and the relevant
  page or theorem number.
- Give the smallest example that distinguishes the correction from the old
  behavior. For a numerical claim, specify the input, reference and tolerance.
- Keep the README, examples and evidence for the changed claim in agreement.
  If a recorded file changes, refresh its references in the provenance manifest
  and update the binding date. Regenerate statistics with
  `.venv/bin/python scripts/generate_stats.py --write` after the evidence is current.
- Report the checks you ran and any you could not run. Remove private paths,
  credentials and unrelated logs.

Submit a focused pull request against `main`. The branch blocks force pushes and
deletion. The **Green release gate** must pass on the current base and review
conversations must be resolved. External fork runs require approval under the
[security policy](SECURITY.md#pull-requests-from-forks).

The repository is distributed under the [Apache License 2.0](LICENSE).
