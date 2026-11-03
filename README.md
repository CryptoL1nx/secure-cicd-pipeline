# secure-cicd-pipeline

> **Warning:** this repository contains an intentionally vulnerable application, built for learning DevSecOps. Never deploy it or run it on an exposed network.

A hands-on DevSecOps project: a small Flask application with deliberately planted vulnerabilities, and a GitHub Actions pipeline that scans it on every push and fails the build when it finds problems. The plan is to then fix each vulnerability and show the before/after.

**Status: in progress.** Secret detection and static analysis are done. Dependency scanning, container scanning, the quality gate and the remediation are still to come (see the roadmap).

## Why this project

I wanted to understand how security checks fit into a CI/CD pipeline, not just run tools. Each vulnerability below is planted on purpose, so I know exactly what each scanner should find, and I can explain what it found, why it matters, and how to fix it.

## The vulnerable application

A minimal Flask API (`app.py`) with a SQLite database, a `Dockerfile` and a `requirements.txt`.

| ID | Vulnerability | Location | Detected by |
|---|---|---|---|
| VULN-01 | Hardcoded secret (fake token) in source code | `app.py` | Gitleaks (done) |
| VULN-02 | SQL injection (query built with an f-string) | `/user` route | Semgrep (done) |
| VULN-03 | Command injection (`shell=True` with user input) | `/ping` route | Semgrep (done) |
| VULN-04 | Debug mode on, server bound to `0.0.0.0` | end of `app.py` | Semgrep (done) |
| VULN-05 | Outdated dependencies with known CVEs | `requirements.txt` | pip-audit (Phase 5, planned) |
| VULN-06 | Container runs as root, heavy and old base image | `Dockerfile` | Trivy (Phase 6, planned) |

The token in `app.py` is fake. It was invented for this project.

## The pipeline

Defined in `.github/workflows/security.yml`. It runs on every push to `main` and on every pull request. Each check is a separate job running on a fresh GitHub-hosted runner, so a failure in one job does not hide the results of the others.

| Job | Tool | What it checks | Status |
|---|---|---|---|
| Secret detection | Gitleaks 8.28.0 | Secrets in the code and in the full Git history | Done |
| Code analysis (SAST) | Semgrep 1.183.0 | Dangerous coding patterns | Done |
| Dependency scan (SCA) | pip-audit | Known vulnerabilities in third-party packages | Planned |
| Container scan | Trivy | Image and Dockerfile issues | Planned |

A job that finds a problem exits with a non-zero code, which turns the job red. At this stage, red is the expected result, because the vulnerabilities are still in the code.

### Design choices

- **Pinned versions.** Tools are pinned to exact versions so results are reproducible.
- **Checksum verification.** The Gitleaks binary is checked against a SHA-256 hash before it is used, to reduce supply-chain risk.
- **Least privilege.** The workflow only has `contents: read` permission.
- **Full history scan.** The checkout uses `fetch-depth: 0` so Gitleaks can find secrets that were deleted in later commits.
- **Redacted logs.** Gitleaks runs with `--redact`, so the secret value does not appear in public logs.
- **Exit codes as the gate.** Semgrep runs with `--error` so that findings fail the job. Without it, Semgrep would report findings and still exit with 0.

## Results so far

**Gitleaks** (7 commits scanned): 1 finding, the hardcoded token in `app.py`, line 9 (rule `generic-api-key`). The scan also reports the commit that introduced it.

**Semgrep** (151 rules): 7 findings, which come from 3 root causes:

- SQL injection (2 rules)
- command injection (3 rules)
- debug mode and exposed host (2 rules)

Several rules overlap on the same line, so the raw count overstates the number of distinct problems. One finding comes from a Django rule applied to a Flask app, and its suggested fix (Django QuerySets) does not apply here. Triage of these results is planned for the quality gate phase.

## Known limitations

- The pipeline currently detects problems after they are pushed to `main`. It does not prevent them from reaching `main`. Branch protection with required checks on pull requests is planned for the quality gate phase.
- Scanners produce overlapping findings and some false positives. Each decision to accept or dismiss a finding will be documented.

## Roadmap

- [x] Phase 1: repository and first workflow
- [x] Phase 2: vulnerable application and Dockerfile
- [x] Phase 3: secret detection (Gitleaks)
- [x] Phase 4: static analysis (Semgrep)
- [ ] Phase 5: dependency scanning (pip-audit)
- [ ] Phase 6: container and Dockerfile scanning (Trivy)
- [ ] Phase 7: quality gate (severity thresholds, false-positive handling, results in GitHub's Security tab)
- [ ] Phase 8: remediation (fix every finding, pipeline goes green, before/after comparison)
- [ ] Phase 9: architecture diagram, write-up

A second repository will run the same pipeline against OWASP Juice Shop, focusing on triage of a noisy scan rather than fixing everything.
