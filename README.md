# Semgrep CI gate experiment (temporary)

Purpose: observe the GitHub Actions check-run conclusion when Semgrep silently
skips a target that exceeds `--max-target-bytes` (default 1,000,000 bytes).

Fixtures are introduced one per pull request:

- `setup.py` (93 bytes, B605/B607 payload) - positive control
- `generated_fixtures.py` (1,080,094 bytes, same payload at EOF) - size boundary
- `setup.pyw` (93 bytes, same payload) - extension blind spot

Workflow: `.github/workflows/semgrep.yml`, official Semgrep container image,
`semgrep ci --config p/bandit` (no Semgrep App token available).

<!-- event probe -->
