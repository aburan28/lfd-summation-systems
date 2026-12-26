# Mixed-plane cross-Gram obstruction

2026-12-26. Task branch `research/mixed-plane-obstruction-20261226`; draft PR to be opened.

## Scope

Formalize the off-diagonal quadratic-form obstruction to replacing the secret plane in the genus-two theta plane-sum collapse with a fixed public auxiliary plane. Preserve the same-plane RM construction and the existing LFD development, root import, and pinned audit set.

## Planned artifacts

- `formal/ICFallDegrees/MixedPlaneObstruction.lean`, deliberately outside the root import and pinned audit set.
- `experiments/mixed-plane-obstruction/README.md` with the mathematical scope and reproduction command.
- `experiments/mixed-plane-obstruction/verify.py` with the failing non-diagonal witness and diagonal/common-plane positive controls.

## Checks

Pending: Lean build and axiom audit, Python controls, repository source checks, and diff review. Existing `docs/ACTIVE.md` is left untouched to avoid clobbering concurrent authors' queue updates.
