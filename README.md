# duty-demo-repo

Demo target for the **failed-build duty agent** (Agentware 2026, T5).

`src/calc.py` contains a deliberately planted trivial bug: `add`
computes `totl` but returns `total`, so CI fails with a NameError.
The duty agent reproduces the failure in a sandbox, fixes it there,
re-runs green, and pushes the fix to a `duty-fix-*` branch — merging
stays a human decision.
