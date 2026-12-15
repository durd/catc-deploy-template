# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this is

`catc_deploy_template.py` deploys a Day-N template to Cisco Catalyst Center
devices or sites. It is a single self-contained file, run directly from a shell
by an operator. There is no package and no test suite. `README.md` documents it
for users. Keep it in sync when flags or behavior change.

## Constraints

- **Code against Python 3.12.** The script checks for 3.12+ at startup, so any
  3.12 patch release works (Ubuntu 24.04 ships 3.12.3, the reference is
  3.12.13). Use 3.12 syntax and stdlib freely, but nothing added in 3.13 or
  later.
- **Dependencies are in `requirements.txt`.** Third-party packages are fine when
  they help; add each one there with a minimum version that supports Python
  3.12. Use the local venv (`python3 -m venv venv`,
  `venv/bin/pip install -r requirements.txt`) and run the script with
  `venv/bin/python`.
- **One file.** Don't split the script into several files. Operators copy it
  around on its own.
- **License header.** The script starts with the MIT notice from `LICENSE`, as
  copies travel without the repo. Keep it, and keep the two in sync.
- **Credentials** come from `CC_USER`/`CC_PASS` with an interactive prompt as
  fallback. Never hard-code them, log them, or add them to examples.

## Style

- Match the existing code: plain functions, short docstrings, `sys.exit("message")`
  for fatal errors, `print()` for progress (no logging framework).
- `argparse` with `RawDescriptionHelpFormatter` and usage examples in the module
  docstring.
- Comments explain *why* (API quirks, CC behavior), not what the code does.

## Safety

This script changes production network devices.

- Changes must be safe by default. Keep dry-run / confirmation behavior
  (`--dry-run`, `--yes`) working, and don't make changes to devices without the
  operator asking.
- Never run the script against a real host to test a change. Verify with
  `python3 -m py_compile catc_deploy_template.py` and `--help`, and say what you
  couldn't test.
- Catalyst Center API responses vary between releases. Handle missing fields
  defensively (`.get()`), and note in a comment which release a workaround is for
  if you know it. The script is tested against Catalyst Center 3.2.3; changes
  must keep working there.

## Commits

Small, focused commits with an imperative summary line, e.g.
"Make --save the default". Update `README.md` in the same commit when
user-facing behavior changes.

The script started in `durd/scratch` as `cc_deploy_template.py`, and its
history came along. Older commit messages use that name and refer to PRs there
as `durd/scratch#N`.
