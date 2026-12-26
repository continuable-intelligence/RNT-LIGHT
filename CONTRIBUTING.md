# Contributing to RNT-LIGHT

## Before you start

- Open an issue for a defect or a focused feature proposal.
- For security vulnerabilities, follow [SECURITY.md](SECURITY.md) instead of
  opening a public issue.
- Contributions are distributed under the [Apache License 2.0](LICENSE).

## Development setup

The repository pins Lean `v4.21.0-rc3` and the Mathlib revision recorded in
`lake-manifest.json`. From the repository root, create the Python environment:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-lint.txt
.venv/bin/python scripts/bootstrap_lint_tools.py
```

The release gate requires Python 3.10 or newer; CI uses Python 3.12.

## Release gate

After setup, run the complete release gate:

```bash
.venv/bin/python scripts/reproduce.py
```

This is the entry point used in CI with `--require-clean`. The gate builds and
tests the Lean library, compiles the README witnesses, checks the axiom surface
and provenance, replays the exact and binary64 artifacts, exercises negative
controls, verifies the generated statistics artifact, validates local
documentation, and applies warning-clean static analysis to the tracked Lean,
Python, C++17, shell, workflow, and JSON surfaces. It must pass before a pull
request is merged.

Useful focused commands:

- `.venv/bin/python scripts/reproduce.py --show-plan` prints the gate commands
  without running them.
- `.venv/bin/python scripts/check_docs.py --skip-external` checks local
  documentation links without live external probes.

The gate does not rewrite tracked statistics or provenance artifacts. When a
change affects them, regenerate the artifact with its script (for example,
`scripts/generate_stats.py --write`) and refresh the hash-bound metadata; the
gate fails on stale artifacts.

## Pull requests

- Keep each change focused on one issue or extension.
- State the evidence class (`Machine-checked`, `Executable validation`, or
  `Research frontier`) and include an independent falsification path.
- For mathematical extensions, identify the operator, load, and observable, and
  prove the required bridge.
- Preserve existing proofs, citations, and artifact schemas unless the change
  explicitly requires updating them.
- Ensure `.venv/bin/python scripts/reproduce.py --require-clean` passes on a
  clean worktree, or explain any environment-only limitation in the pull
  request.
