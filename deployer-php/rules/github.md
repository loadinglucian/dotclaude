---
paths: .github/**
---

# GitHub Actions Rules

Rules for GitHub Actions workflows, reusable actions, and CI/CD configuration in DeployerPHP.

> **IMPORTANT**
>
> - Use `setup-php-composer` action for all PHP workflows
> - Quality gate jobs must complete in under 3 minutes
> - All CI jobs are defined in a single `ci.yml` with `trust-context` gating — do not create separate workflow files for new quality gates or integration tests

## Context

### Workflow Categories

| Category          | Workflow                 | Timeout | Purpose                             |
| ----------------- | ------------------------ | ------- | ----------------------------------- |
| Quality Gates     | `ci.yml`                 | 3min    | Pint, PHPStan, Rector, Canary, Pest |
| Integration Tests | `ci.yml`                 | 12min   | VM + Cloud BATS tests               |
| Janitor           | `ci.yml`                 | 12min   | Cloud resource cleanup              |
| Automation        | `dependabot-automerge.yml` | N/A   | Dependabot auto-merge               |

**Quality Gate Jobs (in `ci.yml`):**

- `ci-canary` — Verify linters catch known violations (`run_quality`)
- `pint` — Code style check (`run_quality`)
- `phpstan` — Static analysis (`run_quality`)
- `rector` — Automated refactoring check (`run_quality`)
- `pest` — Unit tests with coverage (`run_secret_jobs` — requires secrets)

**Integration Test Jobs (in `ci.yml`):**

- `vm-tests-ubuntu24` — Server command tests on ubuntu24 (`run_secret_jobs`)
- `cloud-tests-do` — DigitalOcean cloud tests (`run_secret_jobs`, after vm-tests-ubuntu24)
- `cloud-tests-aws` — AWS cloud tests (`run_secret_jobs`, after vm-tests-ubuntu24)

**Janitor Jobs (in `ci.yml`):**

- `janitor-targeted` — Post-run resource cleanup (`always()`, after cloud tests)
- `janitor-sweep` — Hourly scheduled sweep (`run_sweep`)
- `janitor-manual` — Manual cleanup via workflow_dispatch (`run_manual_janitor`)

**Automation Workflows:**

- `dependabot-automerge.yml` — Auto-approve and merge dependabot PRs

### Directory Structure

```text
.github/
├── workflows/
│   ├── ci.yml                    # All quality gates + integration tests + janitor
│   └── dependabot-automerge.yml  # Auto-approve and merge dependabot PRs
├── actions/
│   └── setup-php-composer/
│       └── action.yml            # Reusable PHP setup
└── dependabot.yml                # Dependency update config
```

### Trust-Context Gating

`trust-context` is the first job in `ci.yml`. It classifies the trigger and outputs flags that all downstream jobs check via `needs.trust-context.outputs.*`:

| Output               | `pull_request` same-repo | `pull_request` fork | `push` main | `schedule` | `workflow_dispatch` |
| -------------------- | :----------------------: | :-----------------: | :---------: | :--------: | :-----------------: |
| `run_quality`        | ✓                        | ✓                   | ✓           |            |                     |
| `run_secret_jobs`    | ✓                        |                     | ✓           |            |                     |
| `run_sweep`          |                          |                     |             | ✓          |                     |
| `run_manual_janitor` |                          |                     |             |            | ✓                   |

Additional outputs: `cache_scope` (cache key segment), `checkout_ref` (commit SHA for integration jobs).

**Gate usage:**

```yaml
# Jobs that don't need secrets (run for all PRs including forks)
if: ${{ needs.trust-context.outputs.run_quality == 'true' }}

# Jobs that need secrets (skip fork PRs)
if: ${{ needs.trust-context.outputs.run_secret_jobs == 'true' }}
```

### Reusable Action: setup-php-composer

All PHP workflows use the local composite action for consistent setup:

```yaml
- name: Setup PHP and Composer
  uses: ./.github/actions/setup-php-composer
  with:
      php-version: '8.2' # Optional, default: 8.2
      coverage: 'true' # Optional, default: false (enables xdebug)
```

**Inputs:**

| Input         | Default | Description                |
| ------------- | ------- | -------------------------- |
| `php-version` | `8.2`   | PHP version to install     |
| `coverage`    | `false` | Enable xdebug for coverage |

### Secrets vs Variables

**Secrets (sensitive, encrypted):**

- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`
- `AWS_TEST_INSTANCE_TYPE`, `AWS_TEST_DISK_SIZE`
- `DO_API_TOKEN`
- `CF_API_TOKEN`
- `SSH_PRIVATE_KEY_B64` (base64-encoded SSH key)
- `DOTENV_FILE` (full .env file contents)

**Variables (public infrastructure IDs):**

- `AWS_TEST_IMAGE`, `AWS_TEST_KEY_PAIR`, `AWS_TEST_VPC`, `AWS_TEST_SUBNET`
- `AWS_TEST_HOSTED_ZONE`, `AWS_TEST_DOMAIN`
- `DO_TEST_SSH_KEY_ID`, `DO_TEST_REGION`, `DO_TEST_SIZE`, `DO_TEST_IMAGE`, `DO_TEST_VPC_UUID`
- `DO_TEST_DOMAIN`, `CF_TEST_DOMAIN`

## Examples

### Example: Adding a New Quality Gate Job to ci.yml

Add a new job inside `ci.yml` after the existing quality gate jobs:

```yaml
new-check:
    needs: trust-context
    if: ${{ needs.trust-context.outputs.run_quality == 'true' }}
    runs-on: ubuntu-latest
    timeout-minutes: 3
    concurrency:
        group: new-check-${{ github.ref }}
        cancel-in-progress: true

    steps:
        - name: Checkout code
          uses: actions/checkout@v4

        - name: Setup PHP and Composer
          uses: ./.github/actions/setup-php-composer

        - run: vendor/bin/some-tool --check
```

Use `run_secret_jobs` instead of `run_quality` if the job needs secrets (e.g., service tokens, cloud credentials).

### Example: Integration Test Job Structure

Integration test jobs depend on all quality gates and use `checkout_ref` for concurrency:

```yaml
vm-tests-ubuntu24:
    needs: [trust-context, ci-canary, pint, phpstan, rector, pest]
    if: ${{ needs.trust-context.outputs.run_secret_jobs == 'true' }}
    runs-on: ubuntu-24.04
    timeout-minutes: 12
    concurrency:
        group: bats-vm-ubuntu24-${{ needs.trust-context.outputs.checkout_ref }}
        cancel-in-progress: true

    steps:
        - uses: actions/checkout@v4
          with:
              ref: ${{ needs.trust-context.outputs.checkout_ref }}
        - uses: ./.github/actions/setup-php-composer
        - name: Run VM tests
          env:
              CI: 'true'
              BATS_DISTRO: ubuntu24
          run: ./bats.sh ci vm ubuntu24
```

### Example: Cloud Test Job-Level Env Vars

Cloud test credentials and config are defined at **job level** (not step level), so all steps share them:

```yaml
jobs:
    cloud-tests-do:
        runs-on: ubuntu-24.04
        timeout-minutes: 12
        env:
            CI: 'true'
            BATS_RUN_SUFFIX: ${{ github.run_id }}
            # Provider-specific vars loaded via DOTENV_FILE secret
        steps:
            - run: ./bats.sh ci cloud do
```

### Run-Scoped Resource Isolation

Cloud tests use `BATS_RUN_SUFFIX` (from `github.run_id`) to make resource names unique per CI run:

- **Server names:** `deployer-bats-aws-{SUFFIX}`, `deployer-bats-do-{SUFFIX}`
- **DNS records:** `r{SUFFIX}`, `r{SUFFIX}.v2` (e.g., `r123456.deployeraws.eu`)
- **SSH keys:** Named after the server (same suffix)

This enables parallel CI runs without resource collisions.

### Backstop Cleanup

Cloud tests use a two-tier `if: always()` cleanup step after the test run:

1. **Tier 1 — Deployer CLI:** Attempts cleanup through normal deployer commands
2. **Tier 2 — Raw cloud CLI:** Falls back to `aws` CLI / DO API `curl` if Deployer itself is broken

This is intentionally duplicated inline (not shared from BATS helpers) so cleanup works even if the helper code is the source of failure.

## Rules

### Workflow Patterns

- Quality gates: 3-minute timeout, `ubuntu-latest`, gated by `run_quality == 'true'`
- Integration tests: 12-minute timeout, `ubuntu-24.04`, gated by `run_secret_jobs == 'true'`
- Fork PRs: automatically excluded from secret jobs via `trust-context` — never add direct fork `if:` checks
- Always use `concurrency` to cancel superseded runs
- Integration jobs use `checkout_ref` output (not `github.ref`) in concurrency groups

### Concurrency Groups

```yaml
# Quality gates: group by job name and ref
group: pint-${{ github.ref }}

# Integration test jobs: group by job name and checkout_ref
group: bats-vm-ubuntu24-${{ needs.trust-context.outputs.checkout_ref }}
group: bats-cloud-do-${{ needs.trust-context.outputs.checkout_ref }}
group: bats-cloud-aws-${{ needs.trust-context.outputs.checkout_ref }}
```

### Permissions

- Use minimal permissions for each workflow
- `ci.yml`: `contents: read`, `actions: read`
- Dependabot automerge: `pull-requests: write`, `contents: write`

### Triggers

`ci.yml` handles all triggers:

- `pull_request` — quality gates + integration tests (secrets only for same-repo)
- `push` to `main` — quality gates + integration tests
- `schedule` (hourly) — janitor sweep
- `workflow_dispatch` — manual janitor with mode/suffix inputs

### Environment Files

Cloud tests load credentials from `.env` file:

```yaml
- name: Setup environment file
  run: |
      cat <<'EOF' > .env
      ${{ secrets.DOTENV_FILE }}
      EOF
```

## Constraints

- Never commit workflow changes directly to main
- Use `ci/*` branches to test workflow changes
- All PR checks must pass before merge
- Never store secrets in variables (use encrypted secrets)
- Quality gate timeouts must not exceed 3 minutes
- Always use setup-php-composer for PHP workflows (ensures caching)
- Never create separate workflow files for new quality gates or integration tests — add jobs to `ci.yml`
- Never use direct fork checks (`github.event.pull_request.head.repo.fork`) — use `trust-context` outputs
