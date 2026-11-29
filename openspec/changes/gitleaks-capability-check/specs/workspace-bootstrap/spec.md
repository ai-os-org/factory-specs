## MODIFIED Requirements

### Requirement: Tool check
`bootstrap.sh` SHALL stop with an install message when git, gh, yq, jq, node, docker or gitleaks is missing, and SHALL refuse a yq that is not mikefarah yq v4. It SHALL also refuse a gitleaks that has no `gitleaks git` command (gitleaks older than 8.19), naming the release binary or brew as the install path rather than Ubuntu's apt package.

#### Scenario: Python yq installed
- **WHEN** `yq --version` does not mention mikefarah
- **THEN** bootstrap exits 1 with "Install mikefarah/yq v4"

#### Scenario: gitleaks too old
- **WHEN** the installed gitleaks has no `git` command (for example Ubuntu's apt 8.16)
- **THEN** bootstrap exits 1 with a message saying gitleaks 8.19 or later is required, from the release binary or brew, not apt

#### Scenario: gitleaks current
- **WHEN** `gitleaks git --help` succeeds
- **THEN** the tool check passes, whatever version string the build reports
