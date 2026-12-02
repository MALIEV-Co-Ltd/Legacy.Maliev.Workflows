# Legacy.Maliev.Workflows

Reusable CI/CD and publication gates for services migrated from the private MALIEV legacy monorepo into fresh public repositories.

## Repository scope

This repository contains reusable CI/CD actions, publication/security gates and
their infrastructure contract tests. Project-specific source-commit ledgers,
acceptance manifests, automation reports and tracking generators belong in
`Legacy.Maliev.MigrationTracking`, not in the reusable workflow dependency.

The tracking repository is currently local at
`B:\maliev-legacy\Legacy.Maliev.MigrationTracking`. Its extraction manifest
preserves the original files from Workflows commit
`eb4441d94c7f4d6a13619f7431fb3ceaee3d841d`; existing issue/PR evidence links and
Project #2 remain authoritative. This relocation does not declare any migration
complete. Reusable workflows do not check out or depend on that tracking repository.

## Trust boundaries

Pull-request validation is fork-safe and secretless. It runs with read-only repository contents, never uses `pull_request_target`, and receives no environment secret, cloud identity, package-write permission, GitHub App token, or personal access token. Validation may build, test, format, audit dependencies, scan for secrets, and scan containers; it cannot publish or deploy.

Deployment is a separate trusted boundary. Image publication and GitOps handoff may run only for a push to protected `main`, after the exact commit has passed its required validation check. Deployment jobs bind to a protected GitHub environment and use least-privilege OpenID Connect federation. Service repositories hand an immutable image digest to `maliev-gitops`; they do not run `kubectl`, Helm, or Argo commands against the cluster.

## Public history contract

Every consumer repository must be named `Legacy.Maliev.*` and start from a clean export with a new root commit. The private `maliev-web` `.git` directory, remotes, historical objects, credentials, generated secret material, backups, archives, dumps, and local environment files must never be copied. Any credential encountered during extraction is treated as compromised and rotated before publication.

## Cost boundary

This standard uses public GitHub Actions and existing MALIEV infrastructure. It creates no new billable Google Cloud resource, cluster, node pool, load balancer, or hosted runner. Migrated workloads remain in the existing `maliev-legacy` namespace and use the existing secret-delivery boundary.

## Consumer interfaces

The repository will expose these immutable, SHA-pinned interfaces:

- `.github/workflows/dotnet-validate.yml`: reusable validation for self-contained services, accepting `solution`, `working-directory`, and `dotnet-version`. The SDK defaults to `10.0.x`; callers can select .NET 11 with `11.0.100`.
- `actions/dotnet-validate/action.yml`: composite validation for callers that first check out service-specific sibling dependencies.
- `.github/workflows/publish-image.yml`: trusted image build, scan, and publication through Workload Identity Federation, returning an immutable `sha256` digest.
- `actions/gitops-handoff/action.yml`: secretless composite handoff of one validated image digest to a pull request in `MALIEV-Co-Ltd/maliev-gitops`.
- `scripts/Test-LegacyPublication.ps1`: fail-closed local gate for a fresh-history public repository candidate.
- `scripts/Publish-LegacyRepository.ps1`: publication, protection, and GitHub setting readback after the local gate succeeds.

Consumers must reference shared actions and reusable workflows by a complete 40-character commit SHA, never by a branch or floating tag. Shared workflows and actions store no service or deployment credential. The GitOps composite action accepts a token only from the service-owned job that invokes it. That caller job must bind its own protected deployment `environment`, restrict execution to protected `main`, and pass its environment-scoped secret explicitly.

Legacy service Docker contexts that depend on the public `Maliev.Aspire`,
`Maliev.MessagingContracts`, `Legacy.Maliev.ServiceDefaults`, or
`Legacy.Maliev.CompatibilityContracts` repositories pass their exact commit through the matching
`*-ref` input. The publisher checks out only the requested dependency under
`.dependencies` with persisted credentials disabled before building. Empty inputs perform no extra
checkout; branch names and floating tags are forbidden by the caller's repository contract.

### Exact-commit image validation prerequisite

The publisher's prerequisite job has only `contents: read` and `actions: read`,
not OIDC. The protected-environment publication job depends on its success and
rechecks the same self-contained trusted guard before checkout, immediately
before cloud authentication and immediately before registry push. YAML aliases
reuse the exact guard without executing a helper from caller-controlled source.
Caller checkout is pinned to `github.sha` and its actual HEAD is verified.

The fixed validation identity is the caller's active `ci-main.yml`, resolved to
its numeric workflow ID. Evidence must bind the same caller/head repository,
exact SHA, main push event and same-SHA `_build-and-test.yml` reference. The
selected latest run attempt must contain exactly one successful
`validate / validate` job, and every paginated job must be successful with the
same run ID, attempt and SHA. Missing, pending, failed, skipped, malformed,
duplicate, truncated or inaccessible evidence refuses publication without
printing API bodies or credentials. Run and latest-run evidence is read again
after job pagination. No historical green fallback is allowed: **all observed
matching runs must be completed successfully**, including an older run's rerun.
Operators must successfully rerun failed matching runs; starting another green
run does not erase failure evidence. Pagination exhaustion also fails closed.

Consumers adopting this immutable publisher version must grant `actions: read`
in their reusable-workflow caller job's permission ceiling. Existing pins and
default-off deployment gates are unchanged until a separately validated caller
adoption. This is not publication/provider readiness or deployment authorization.
Protected workflow review remains necessary; API success cannot prove that an
approved workflow's tests are sufficient. Rechecks narrow, but cannot atomically
eliminate, a GitHub-validation/registry-write race after the last observation.

For the Intranet compatibility Dockerfile `Legacy.Maliev.Intranet/Dockerfile`,
the trusted publisher also verifies all seven nonempty generated assets in the
built image before publication. It resolves the local image to an immutable ID,
exports a stopped disposable container's filesystem, and never starts the
application or executes its entrypoint. The known Intranet BFF Dockerfile is
exempt; an unknown Intranet Dockerfile fails closed. Other service repositories
retain their own asset contracts. Missing, empty, nonregular, duplicate or
uninspectable assets refuse publication with redacted diagnostics, and only the
check's uniquely named container is removed. Consumer adoption still requires
its pinned publisher update, image acceptance and deployment approval.

## GitOps handoff adoption

Contract `v1` initially allowlists only this established mapping:

```text
Legacy.Maliev.CountryService
  -> 3-apps/_legacy-country-service/overlays/legacy/kustomization.yaml
  -> image entry legacy-maliev-country-service
```

That dormant path is not yet present on `maliev-gitops` main. The GitOps adoption task must land and validate the dormant manifest before enabling a service caller. Until then, the action fails closed because its allowlisted target does not exist.

A service repository owns the protected environment and thin caller job:

```yaml
jobs:
  gitops-handoff:
    needs: publish
    if: >-
      github.ref == 'refs/heads/main' &&
      github.ref_protected == true &&
      (github.event_name == 'push' || github.event_name == 'workflow_dispatch')
    environment: production
    runs-on: ubuntu-24.04
    permissions:
      contents: read
    steps:
      - name: Hand immutable digest to GitOps
        uses: MALIEV-Co-Ltd/Legacy.Maliev.Workflows/actions/gitops-handoff@<40-character-commit-sha>
        with:
          service: Legacy.Maliev.CountryService
          image: asia-southeast1-docker.pkg.dev/example/legacy-maliev-country-service
          digest: ${{ needs.publish.outputs.digest }}
          gitops-path: 3-apps/_legacy-country-service/overlays/legacy/kustomization.yaml
          token: ${{ secrets.GITOPS_TOKEN }}
```

The action reports `changed=false` and `status=no-op` when the requested digest is already present; in that state it does not create a branch, push, or open a pull request. Unknown services and contract versions require an explicit reviewed allowlist update.

The caller token must be limited to `MALIEV-Co-Ltd/maliev-gitops` with only repository **Contents: read and write** and **Pull requests: read and write** permissions. It needs no workflow, administration, organization, package, or cluster permission. Checkout uses the token with credential persistence disabled; push receives an ephemeral per-command authorization header, `gh` receives `GH_TOKEN` only for its PR command step, and the action verifies that neither Git credential configuration nor an authenticated remote URL remains afterward.

## Repository contract

Operational aggregate receipts can be validated locally without credentials or
network access by the fail-closed consumer documented in
[`tools/analytics/README.md`](tools/analytics/README.md). The consumer preserves
the separation between source-attributed aggregate counts, qualification, and
campaign attribution.

Run the executable source contract with:

```powershell
dotnet test .\Legacy.Maliev.Workflows.slnx
```

During initial construction, this contract intentionally remains red until the required workflows, scripts, and Dependabot configuration are implemented in later validated slices.

### Optional formatter preflight

The composite action accepts optional `validation-mode: full` (default) or `format-only`. Full performs the original restore, Release build, formatter, tests and package audit. Format-only runs the same strict formatter command against sources already restored and built by the caller, and retains setup and security scanning. It requires disabled normal custody and an empty custody request. Unknown modes fail before helpers. A preflight cannot replace full validation, coverage or audit acceptance: callers must retain exactly one required full invocation on the same reviewed immutable action SHA, solution, directory, SDK, dependency mode, job/head and original deadline. Place at most one preflight after successful Release build and before expensive browser checks; enforce those conditions in caller contracts. The reusable workflow stays full-only.
