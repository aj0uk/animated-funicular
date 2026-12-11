# Central DAST Security Workflows (`security-workflows`)

Organization-wide Dynamic Application Security Testing (DAST) workflows powered by **ProjectDiscovery Nuclei** and **Katana**, managed centrally by Application Security.

These workflows validate running staging and preview environments from the outside—catching exposed secrets/configs, security misconfigurations, and runtime injection flaws—while publishing native **SARIF** alerts directly to each repository's **GitHub Security → Code scanning** tab.

---

## Repository Structure

```text
.
├── .github/
│   ├── actions/
│   │   └── resolve-auth/
│   │       └── action.yml        # Shared auth engine (Static, Entra OIDC, Entra Browser + TOTP) & Anti-IdP guard
│   └── workflows/
│       ├── dast-baseline.yml     # Plane A: Fast (<60s), non-mutating PR & baseline checks
│       └── dast-deep-fuzz.yml    # Plane B: OpenAPI/Katana route discovery + active parameter fuzzing (-dast)
└── README.md
```

---

## How the Two Scanning Planes Work

Rather than firing all ~10,000 community templates or running slow crawlers on every Pull Request, scanning is split into two focused workflows:

| Workflow | Purpose & Scope | Templates Executed | Typical Runtime | State Mutation |
| :--- | :--- | :--- | :--- | :--- |
| **`dast-baseline.yml`** | **Fast PR & Hygiene Check:** Root-level checks for exposed `.env`/`.git`/actuator/Swagger files, permissive CORS, debug leaks, and high-severity misconfigurations. Automatically skips docs-only PRs (`*.md`, `docs/`). | ~200 stack-agnostic `critical,high` templates (`http/exposures/`, `http/misconfiguration/`) + repo `.nuclei-templates/` | **15–45s** | **None** (Read-only probes) |
| **`dast-deep-fuzz.yml`** | **Discovery & Active Fuzzing:** Auto-detects OpenAPI/Swagger schemas (or falls back to headless **Katana** JS/form crawling), then injects active payloads (SQLi, XSS, LFI, SSTI, CMDi) into discovered parameters. | ~40 active `-dast` parameter fuzzers (`critical,high,medium`) against discovered routes | **2–10m** | **Yes** (Run against Staging only) |

### Built-In Safety Guardrails
* **Zero External OAST Egress (`-ni`):** Out-of-band `Interactsh` callbacks are disabled across all runs. Traffic stays strictly point-to-point between GitHub runners and target endpoints.
* **Anti-IdP Bounce Guard:** Pre-flight checks verify authenticated reachability before scanning. If credentials fail and a target redirects (`302`) to `login.microsoftonline.com`, the scan aborts cleanly rather than scanning Microsoft's login servers.
* **Destructive Route Exclusion:** Headless Katana crawls exclude `/logout`, `/delete`, `/password-reset`, and `/webhook` patterns (`-cos`) and enforce conservative request rate limits (`-rl 20–25`).
* **Raw Response Scrubbing (`-omit-raw`):** Full HTTP bodies are omitted from SARIF/JSONL artifacts to prevent staging tokens or PII from persisting in CI logs.

---

## Three Ways to Run Scans

### 1. Zero-Touch Organization Ruleset (Recommended Production Mode)
Repositories tagged with Organization Custom Property `has_web_surface = true` automatically inherit `dast-baseline.yml` on Pull Requests targeting their default branch—**zero workflow YAML files required in the app repository**. Configure behavior via Repository Variables and Secrets (see table below).

### 2. Per-Repository Caller Workflow (Explicit / Custom Pipelines)
Add `.github/workflows/dast.yml` to an application repository to invoke both central workflows explicitly (for example, after deploying an ephemeral PR preview or running on a nightly schedule):

```yaml
name: DAST Security Scans

on:
  pull_request:
    types: [opened, synchronize, reopened]
  schedule:
    - cron: '0 2 * * *' # Nightly deep discovery + fuzzing at 02:00 UTC
  workflow_dispatch:

permissions:
  contents: read
  security-events: write
  id-token: write # Required when using auth_mode: "entra-oidc"

jobs:
  baseline-checks:
    if: github.event_name == 'pull_request'
    uses: your-org/security-workflows/.github/workflows/dast-baseline.yml@v1
    with:
      target_url: ${{ vars.DAST_TARGET_URL }}
      auth_mode: "entra-oidc"
      entra_scope: "api://my-staging-app/.default"

  discovery-and-fuzz:
    if: github.event_name == 'schedule' || github.event_name == 'workflow_dispatch'
    uses: your-org/security-workflows/.github/workflows/dast-deep-fuzz.yml@v1
    with:
      target_url: ${{ vars.DAST_TARGET_URL }}
      auth_mode: "entra-oidc"
      entra_scope: "api://my-staging-app/.default"
      openapi_path: "" # Optional: e.g. "docs/openapi.json" or "/v3/api-docs"
```

### 3. Ad-Hoc Manual Scan (Direct UI Dispatch)
Security engineers can run on-demand scans against any URL without modifying target repositories:
1. Open the **Actions** tab in `security-workflows`.
2. Select **Central DAST Baseline** or **Central DAST Discovery & Fuzzing**.
3. Click **Run workflow** and provide `target_url`, `auth_mode`, and optional `openapi_path` / `target_repo`.

---

## Authentication Modes & Configuration Reference

Both workflows support four authentication strategies via `workflow_call` inputs **or** standardized Repository Variables/Secrets (under **Settings → Secrets and variables → Actions**):

| `auth_mode` | Target App Type | Required Inputs / Repo Variables (`vars.*`) | Required Secrets (`secrets.*`) |
| :--- | :--- | :--- | :--- |
| **`none`** *(default)* | Public web apps or unauthenticated endpoints | `DAST_TARGET_URL` | *None* |
| **`static`** | API keys, Basic Auth, or pre-minted tokens | `DAST_TARGET_URL`, `DAST_AUTH_MODE=static` | `DAST_AUTH_HEADER` *(full header, e.g. `X-API-Key: xxx` or `Authorization: Bearer xxx`)* |
| **`entra-oidc`** | **Recommended:** Entra ID APIs, SPAs, & Azure EasyAuth apps (zero stored secrets) | `DAST_TARGET_URL`, `DAST_AUTH_MODE=entra-oidc`, `DAST_ENTRA_SCOPE` *(e.g. `api://app-id/.default`)* | *None* — uses Org Variables `ORG_DAST_ENTRA_CLIENT_ID` & `ORG_DAST_ENTRA_TENANT_ID` via GitHub OIDC federation |
| **`entra-browser`** | Legacy server-rendered web apps requiring interactive Entra browser session cookies | `DAST_TARGET_URL`, `DAST_AUTH_MODE=entra-browser` | `DAST_ENTRA_USER`, `DAST_ENTRA_PASS`, and optional `DAST_ENTRA_TOTP` *(Base32 MFA secret)* |

*(Optional for `dast-deep-fuzz.yml`)*: Set `vars.DAST_OPENAPI_PATH` (e.g., `docs/openapi.yaml` or `/swagger/v1/swagger.json`) if your API specification lives at a non-standard path.

---

## Adding Repo-Specific Custom Checks (Optional)

Teams can version-control bespoke security regression checks alongside their application code by placing Nuclei YAML templates inside a `.nuclei-templates/` directory at the root of their repository. Both central workflows detect and execute `.nuclei-templates/*.yaml` automatically.

```yaml
# Example: .nuclei-templates/internal-admin-auth-check.yaml
id: internal-admin-unauth-regression
info:
  name: Unauthenticated Access to Internal Admin Endpoint
  author: checkout-team
  severity: high

http:
  - method: GET
    path:
      - "{{BaseURL}}/api/internal/admin/config"
    matchers-condition: and
    matchers:
      - type: status
        status: [200]
      - type: word
        words: ["featureFlags"]
```

---

## Reading Results & Telemetry

1. **Run Telemetry:** Open any completed GitHub Actions run to view the **Step Summary** table showing target URL, auth mode, discovered route count (`openapi` vs `katana`), scan duration, and finding count.
2. **Vulnerability Details:** Verified findings publish to the repository's **Security → Code scanning** tab under two non-overlapping categories:
   * `nuclei-dast-baseline` (PR & baseline hygiene findings)
   * `nuclei-dast-deep-fuzz` (Nightly discovery & parameter fuzzing findings)

---

## Maintainers & Versioning

* Owned by **Application Security** (`@your-org/security-team`).
* Production callers and Organization Rulesets pin to the `v1` release tag. Test changes on a branch before advancing `v1`:
  ```bash
  git tag -fa v1 -m "Update v1 release"
  git push origin v1 --force
  ```
