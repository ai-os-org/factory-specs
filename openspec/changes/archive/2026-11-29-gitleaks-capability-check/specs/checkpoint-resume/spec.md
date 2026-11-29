## MODIFIED Requirements

### Requirement: Secrets never pushed
Checkpoint SHALL unstage everything and stop if a staged path looks like a secret (`.env*`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `id_rsa*`/`id_ed25519*`/`id_ecdsa*`, `credentials[.json]`). It SHALL run gitleaks over exactly the commits to push and stop on a finding. A scan that cannot run, or a commit range git cannot resolve, SHALL stop the checkpoint with its own message and SHALL never be reported as a found secret or treated as a clean scan.

#### Scenario: .env staged
- **WHEN** `repos/svc-orders/.env` is new
- **THEN** checkpoint resets the index and stops with "a changed file looks like a secret"

#### Scenario: Secret in a commit
- **WHEN** a commit to push contains a token gitleaks detects
- **THEN** checkpoint stops with "gitleaks found a secret in the commits to push" and pushes nothing

#### Scenario: gitleaks cannot run
- **WHEN** gitleaks exits with an error rather than a finding (missing `git` command, bad flag, unreadable repo)
- **THEN** checkpoint stops with "gitleaks couldn't scan <repo>" and an upgrade hint, and pushes nothing

#### Scenario: Unresolvable range
- **WHEN** git cannot resolve the range from the branch on GitHub (or the default branch) to HEAD
- **THEN** checkpoint stops before scanning and pushes nothing
