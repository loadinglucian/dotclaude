# DeployerPHP

We're building DeployerPHP, a set of command-line interface (CLI) tools for provisioning, installing, and deploying servers and sites using PHP. It serves as an open-source alternative to services such as Laravel Forge and Ploi. These tools are bundled as a Composer package built on Symfony Console. The name of the Composer package is `loadinglucian/deployer-php`.

> **IMPORTANT**
>
> - All object creation goes through `Container` (except DTOs/Builders)
> - DTOs are ALWAYS created via Builders, never directly with `new *DTO()`
> - Services throw complete, user-facing exceptions; Commands display them without prefixes

## Context

### Architecture

Update and maintain the Architecture section in `.claude/rules/main.md` as you make changes or make discoveries that are not immediately obvious and should be documented to figure things out easier in the future:

```mermaid
flowchart TD
    bin/deployer --> Container --> SymfonyApp --> Commands
    Commands --> Traits --> Services --> Repositories
    Services --> Builders --> DTOs
    Repositories --> Builders
    Commands -.-> playbooks[playbooks/]
```

```text
app/
├── Builders/          # DTO factory classes (centralized instantiation)
├── Console/           # Commands
│   ├── Nginx/         # Nginx web server control
│   ├── Cron/          # Cron job management
│   ├── Mariadb/       # MariaDB service control
│   ├── Memcached/     # Memcached service control
│   ├── Cloud/         # Cloud provider integrations
│   │   ├── Aws/       # AWS EC2 + Route53 integration
│   │   ├── Cf/        # Cloudflare DNS integration
│   │   └── Do/        # DigitalOcean integration
│   ├── Php/           # PHP-FPM service control
│   ├── Postgresql/    # PostgreSQL service control
│   ├── Redis/         # Redis service control
│   ├── Scaffold/      # Project scaffolding generators
│   ├── Server/        # Server management
│   ├── Site/          # Site management
│   └── Supervisor/    # Process management
├── Services/          # Business logic
│   ├── Aws/           # AWS API wrapper
│   ├── Cf/            # Cloudflare API wrapper
│   ├── Do/            # DigitalOcean API wrapper
│   └── RetryService.php # Shared retry/backoff orchestration
├── Repositories/      # Inventory access
├── DTOs/              # Readonly data objects
├── Traits/            # Shared command behavior
├── Contracts/         # BaseCommand
├── Enums/             # Domain enums (distribution, WWW mode, etc.)
├── Exceptions/        # Custom exceptions
├── Container.php      # DI auto-wiring
└── SymfonyApp.php     # CLI registration
playbooks/             # Remote bash scripts
```

| Layer        | Purpose                         | I/O         |
| ------------ | ------------------------------- | ----------- |
| Commands     | Orchestrate user interaction    | Yes         |
| Traits       | Shared command operations       | Via Command |
| Services     | Business logic, external APIs   | No          |
| Repositories | Inventory CRUD                  | No          |
| Builders     | Centralized DTO instantiation   | No          |
| DTOs         | Immutable readonly data objects | No          |
| playbooks/   | Remote server provisioning      | Via SSH     |

**Key Classes:**

- `Container` - DI auto-wiring via reflection
- `SymfonyApp` - Command registration, CLI entry
- `BaseCommand` - Command infrastructure (injected services)
- `RetryService` - Shared exponential backoff retries for transient external API/SSH failures
- `*Builder` - Centralized DTO creation (`SiteBuilder`, `ServerBuilder`, etc.)
- `*DTO` - Immutable data objects (`SiteDTO`, `ServerDTO`, etc.)
- `*Repository` - Inventory access (`ServerRepository`, `SiteRepository`)

**Command Domains:**

- Cloud (17): aws:dns:_, aws:key:_, aws:provision, cf:dns:_, do:dns:_, do:key:\*, do:provision
- Cron (3): create, delete, sync
- Mariadb (4): install, restart, start, stop
- Memcached (4): install, restart, start, stop
- Nginx (3): restart, start, stop
- Php (3): restart, start, stop
- Postgresql (4): install, restart, start, stop
- Redis (4): install, restart, start, stop
- Scaffold (2): ai, scripts
- Server (8): add, delete, firewall, info, install, logs, run, ssh
- Site (10): create, delete, deploy, dns:check, https, rollback, shared:list, shared:pull, shared:push, ssh
- Supervisor (6): create, delete, restart, start, stop, sync

**Install Credential Behavior:**

- `mariadb:install`, `postgresql:install`, and `redis:install` support `--display-credentials` and `--save-credentials`.
- BATS credential-auth validation for install commands must run from inside the server (localhost context via SSH) to align with default `server:install` firewall and local-account configuration.
- `memcached:install` intentionally has no credential output flow because Memcached is configured for localhost-only access and does not generate credentials.
- MariaDB, PostgreSQL, Redis, and Memcached install from OS-native Ubuntu packages.

**Playbook/Test Contracts:**

- Playbooks no longer consume `DEPLOYER_DISTRO`; OS/distro validation is centralized in `ServersTrait::getServerInfo()` and command/cloud image selection.
- BATS VM distro/port mapping is centralized in `tests/bats/lib/vm-matrix.bash`.
- `bats.sh` validates matrix entries against `tests/bats/lima/<distro>.yaml` `localPort` values at startup.
- Canonical AWS BATS invocations (from repo root):
  `./bats.sh run cloud-aws` for local runs, and
  `CI=true ./bats.sh ci cloud aws` for non-interactive CI-mode execution.
- BATS cloud cleanup naming contract is centralized in `tests/bats/lib/cloud-helpers.bash`: `BATS_RUN_SUFFIX` is normalized to canonical form and persisted in BATS tmpdir when unset so direct `bats` runs stay suffix-stable across tests, and AWS/DO test `server` + `key` names are always derived as `deployer-bats-<provider>-<suffix>` (not environment-overridable).
- BATS cloud DNS/site naming is run-suffix-stable and dual-site per provider: primary DNS/site use `r<suffix>` / `r<suffix>.<zone>`, and secondary DNS/site use `r<suffix>.v2` / `r<suffix>.v2.<zone>` (not environment-overridable); cloud tests no longer create or validate `www.*` records.
- `do:dns:list` output uses record labels (`Name: r<suffix>`) rather than FQDNs (`r<suffix>.<zone>`); BATS assertions should validate labels plus zone presence separately.
- Cloud site reachability checks run after `site:https` in `tests/bats/cloud-aws.bats` and `tests/bats/cloud-do.bats` to verify deployed app responses after TLS enablement.
- Cloud and VM BATS PHP version selection is pinned by default: primary `8.5` and secondary `8.4` (overridable via `CLOUD_TEST_PHP_PRIMARY_VERSION`, `CLOUD_TEST_PHP_SECONDARY_VERSION`, `VM_TEST_PHP_PRIMARY_VERSION`, `VM_TEST_PHP_SECONDARY_VERSION`).
- Cloud BATS installs both primary and secondary PHP versions on the same server (`server:install` + follow-up `--no-php-default`) and exercises deploy/HTTPS/HTTP validation for both primary and secondary sites.
- Cloud janitor discovery relies on this contract plus BATS tags (`ManagedBy`, `TestSuite`, `TestProvider`, `TestRunSuffix`) to find interrupted-run resources, including AWS EBS volumes.
- Stale cloud resource cleanup architecture is centralized in `tests/bats/lib/cloud-janitor.sh`; it is invoked by local/cloud BATS flows and by GitHub Actions workflows (`.github/workflows/bats-cloud.yml` targeted cleanup and `.github/workflows/bats-cloud-janitor.yml` scheduled/sweep janitor runs).
- `tests/bats/vm.bats` includes lifecycle coverage for all service `start`/`stop`/`restart` commands (`nginx`, `php`, `mariadb`, `postgresql`, `redis`, `memcached`, `supervisor`) with remote `systemctl is-active` assertions.
- `tests/bats/vm.bats` includes scaffold coverage for both `scaffold:scripts` and `scaffold:ai` by asserting generated files and template parity against `scaffolds/`.

**Server Info Validation:**

- `getServerInfo()` runs `server-info.sh` via SSH and validates distro (Ubuntu), version (LTS 24.04+), and permissions (root/sudo). This is the gate for playbook-dependent commands.
- Commands that only need SSH connection details (no playbooks, no server state) skip this validation for performance.
- Server-side: `selectServerDeets(skipInfo: true)` bypasses validation.
- Site-side: Use `selectSiteDeets()` → `getServerForSite()` instead of `selectSiteDeetsWithServer()`. Only safe for commands that don't use `executeCommand()` (e.g., pcntl_exec-based commands).

Commands that skip server info validation:

- `server:ssh` — Interactive SSH shell (pcntl_exec)
- `server:run` — Arbitrary remote command execution
- `site:ssh` — Interactive SSH to site directory
- `site:dns:check` — DNS resolution only (no server connection at all)

Site existence checks (`ensureSiteExists()`) use `sudo -n` when available so non-root SSH users with passwordless sudo can validate `/home/deployer/sites/*` and `/etc/nginx/sites-available/*` reliably.

**Site WWW Mode Behavior:**

- `site:create` auto-detects subdomains via `SitesTrait::isSubdomain()` using two-part ccTLD suffix inference (for example `co.uk`, `com.au`) and forces `www_mode=none` for subdomain sites.
- If a user passes `--www-mode` for a detected subdomain, only `none` is accepted; other values are ignored with a warning.
- Root domains keep the existing `www-mode` option/prompt flow (`redirect-to-root` default).
- Subdomain detection is centralized in `SitesTrait::isSubdomain()` and shared by `site:create` and `site:dns:check`.
- Site inventory persists `www_mode` and `has_www`; site commands should query `SiteDTO::$hasWww` instead of assuming `www.<domain>` exists.
- Canonical WWW mode values/options are centralized in `Enums\WwwMode`; `SiteBuilder`, `SitesTrait`, and site commands consume this enum to avoid divergence.

**External Integrations:**

```mermaid
flowchart LR
    Commands --> SshService --> phpseclib3
    Commands --> AwsService --> AWS-API
    Commands --> CfService --> CF-API
    Commands --> DoService --> DO-API
    Commands --> RetryService
    SshService --> RetryService
    AwsService --> RetryService
    CfService --> RetryService
    DoService --> RetryService
    Commands --> GitService --> git-cli
    Commands --> HttpService --> dns.google
    Commands --> IoService --> laravel-prompts
```

- `site:dns:check` wraps Google DNS lookups in `RetryService` (4 attempts, exponential backoff) to tolerate transient `dns.google` failures.
- `site:dns:check` checks `www.<domain>` only when `SiteDTO::$hasWww` is true and skips otherwise.

### Maintain

Keep architecture updated when making changes.

## Examples

### Example: DI Production

```php
// Production - use container for all object creation except DTOs/Builders
$service = $this->container->build(MyService::class);
```

### Example: DI Testing

```php
// Tests - container supports bind() for mocks
$container = new Container();
$container->bind(SshService::class, $mockSSH);
$command = $container->build(ServerAddCommand::class);
```

### Example: Exception Service

```php
// Service - complete message with context
throw new \RuntimeException("SSH key does not exist: {$privateKeyPath}");
throw new \RuntimeException("Server '{$name}' already exists");

// Preserve exception chain when wrapping
} catch (\Throwable $e) {
    throw new \RuntimeException(
        "SSH authentication failed for {$username}@{$host}. Check username and key permissions",
        previous: $e
    );
}
```

### Example: Exception Command

```php
// Command - display directly, no prefix
try {
    $this->servers->create($server);
} catch (\RuntimeException $e) {
    $this->nay($e->getMessage());  // Already complete
    return Command::FAILURE;
}
```

### Example: Exception Wrong

```php
// WRONG - redundant prefix
$this->nay('Failed to add server: ' . $e->getMessage());
```

### Example: Builder Fresh Creation

```php
// Create new DTO - only specify needed fields, others use defaults
$site = SiteBuilder::new()
    ->domain($domain)
    ->server($server->name)
    ->phpVersion($phpVersion)
    ->build();
```

### Example: Builder Copy-Modify

```php
// Copy existing DTO, change specific fields - other fields preserved automatically
$site = SiteBuilder::from($site)
    ->repo($repo)
    ->branch($branch)
    ->build();
```

### Example: Builder Hydration

```php
// Hydrate from storage array - validation and type-safety handled by builder
$site = SiteBuilder::fromStorage($data)->build();
```

### Example: Builder Wrong

```php
// WRONG - direct DTO instantiation (bypasses centralized creation)
$site = new SiteDTO(domain: $d, repo: $r, branch: $b, server: $s, ...);

// RIGHT - use builder
$site = SiteBuilder::new()->domain($d)->server($s)->...->build();
```

## Standards

- Use `$container->build(ClassName::class)` for all object creation except DTOs/Builders
- Use Builders for all DTO instantiation (`SiteBuilder::new()`, `::from()`, `::fromStorage()`)
- Services throw complete, user-facing exceptions with context
- Commands display exception messages directly without adding prefixes
- Preserve exception chain with `previous: $e` when wrapping exceptions

## Constraints

- Never instantiate DTOs directly with `new *DTO()`—use the corresponding Builder
- Never add prefixes when displaying exception messages in Commands
- Never wrap exceptions without `previous: $e` to preserve the chain
- Never bypass Container for object creation (except DTOs/Builders)
