# HyperFleet Renovate configuration

This repository is the shared [Renovate](https://docs.renovatebot.com/) policy for the `openshift-hyperfleet` organization. It gives repositories a consistent update schedule, Go module hygiene, risk-tiered labels, and predictable dependency grouping.

## Use the preset

After this repository is created in the organization, a consumer extends the default preset from its root `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>openshift-hyperfleet/renovate-config"]
}
```

`default.json` is Renovate's conventional organization preset. Do not append `:main`: Renovate interprets a colon suffix as a preset filename, not a Git branch.

Consumer configuration is merged after the shared preset. Add only genuinely repository-specific rules in a consumer, and keep narrower matching rules after its `extends` declaration.

## Policy

| Update class | Labels | Merge behavior |
| --- | --- | --- |
| Go patch, minor, and pin (non-0.x) | `lgtm`, `approved`, `ok-to-test` | Tide after CI |
| Go 0.x patch, minor, or pin | `manual-review-required`, `ok-to-test` | Tide after human `/lgtm` and CI |
| Go major | `manual-review-required`, `ok-to-test` | Tide after human `/lgtm` and CI |
| Go vulnerability fix on a direct module | Same as the matching Go update type | Same as the equivalent Go update |
| Go vulnerability fix on an indirect module | `manual-review-required`, `ok-to-test` | Tide after human `/lgtm` and CI |
| Trusted Red Hat or Konflux Docker patch, minor, or pin (non-0.x) | `lgtm`, `approved`, `ok-to-test` | Tide after CI |
| Trusted Red Hat or Konflux Docker 0.x patch, minor, or pin | `manual-review-required`, `ok-to-test` | Tide after human `/lgtm` and CI |
| Third-party Docker patch, minor, or pin | `manual-review-required`, `ok-to-test` | Tide after human `/lgtm` and CI |
| Trusted Red Hat or Konflux Docker digest | `lgtm`, `approved`, `ok-to-test` | Tide after CI |
| Third-party Docker digest or major image | `manual-review-required`, `ok-to-test` | Tide after human `/lgtm` and CI |
| Non-major Konflux/Tekton docker or annotation reference (non-0.x) | `lgtm`, `approved`, `ok-to-test` | Tide after CI |
| Konflux/Tekton 0.x reference or third-party version, digest, or major | `manual-review-required`, `ok-to-test` | Tide after human `/lgtm` and CI |
| Pre-commit hook | `manual-review-required`, `ok-to-test` | Tide after human `/lgtm` and CI |

`sigs.k8s.io/controller-runtime` is grouped into the `kubernetes monorepo` PR because each controller-runtime minor pins one `k8s.io/client-go` minor and only compiles against that one. Bumping `k8s.io/*` alone leaves the build broken inside controller-runtime until the matching release lands in the same branch.

Vulnerability fixes are grouped per repository into one `security fixes` PR for each review tier: `renovate/manual-security-fixes` for fixes that need a human and `renovate/auto-security-fixes` for fixes that the update-type policy auto-approves. A major fix still opens its own `major-` branch. Without the group, Renovate opens one PR per vulnerable module; those PRs all change `go.mod` and `go.sum`, so each merge forces the rest to rebase.

The shared preset creates and updates branches only on Monday between 00:00 and 03:59 UTC (`updateNotScheduled: false`). It disables Go indirect-dependency updates, except for vulnerability fixes, which stay enabled and always need human review. It also applies strict Go-version compatibility filtering and scans `.tekton/**/*.yaml` for Tekton references. Major Go upgrades run `gomodUpdateImportPaths` before `gomodTidy`, so module-path and checksum changes are generated together.

Docker Hub `golang` images are held below Go 1.27 (`allowedVersions: "<1.27"`). Red Hat has not published Go 1.27 builder images yet (`ubi9/go-toolset` and the Prow `ocp/builder` images stop at 1.26), so a `golang` 1.27 bump would ship binaries built with a Go version that Prow does not test and Konflux components do not use. Renovate still proposes 1.26 patch releases. Remove the rule once the Red Hat 1.27 images exist (HYPERFLEET-1916).

Renovate automerge is disabled for every rule. The labels express update eligibility for Tide: trusted non-major updates can merge after CI, while `manual-review-required` updates still need a human `/lgtm` even when CI is green.

`packageRules` and `addLabels` merge when more than one rule applies. Renovate combines labels for every update on a branch, so automatic and manual updates use distinct branch prefixes and cannot share a PR. Validate the effective config in MintMaker before rollout.

## Update decision flow

```mermaid
flowchart TD
    U["Dependency update"] --> D{"Disabled?"}

    D -->|"Go digest, or Go indirect without a vulnerability fix"| N["No PR"]
    D -->|"No"| V{"Go vulnerability fix on an indirect module?"}

    V -->|"Yes"| H["Human review"]
    V -->|"No"| T{"Update type"}

    T -->|"digest / pinDigest"| S{"Trusted image source?"}
    S -->|"Yes"| A["Auto-approved"]
    S -->|"No"| H

    T -->|"major"| H
    T -->|"patch / minor / pin"| Z{"Current version is 0.x?"}

    Z -->|"Yes"| H
    Z -->|"No"| M{"Manager"}

    M -->|"gomod"| A
    M -->|"Docker / Tekton"| DS{"Trusted image source?"}
    M -->|"pre-commit"| H

    DS -->|"Yes"| A
    DS -->|"No"| H

    A --> AL["Labels: lgtm, approved, ok-to-test<br/>Branch prefix: auto-"]
    H --> HL["Labels: manual-review-required, ok-to-test<br/>Branch prefix: manual-"]
    HL --> R["Reviewer adds lgtm + approved"]

    AL --> CI{"CI green?"}
    R --> CI
    CI -->|"Yes"| TM["Tide merges PR"]
    CI -->|"No"| W["Wait for fixes"]

    classDef approve fill:#d7f5df,stroke:#26834a,color:#111;
    classDef review fill:#fff0c7,stroke:#a66b00,color:#111;
    classDef stop fill:#f8d7da,stroke:#b4232c,color:#111;
    classDef merge fill:#dbeafe,stroke:#2563eb,color:#111;

    class A,AL approve;
    class H,HL,R review;
    class N,W stop;
    class TM merge;
```

`APPROVE` = `lgtm`, `approved`, `ok-to-test`. `HUMAN` = `manual-review-required`, `ok-to-test`.

Non-major flow is sequential: check `0.x` first, then manager type. Go modules skip the trusted-source check. Docker and Tekton non-0.x updates still require a trusted Red Hat/Konflux source to auto-approve. Pre-commit hook updates always need human review, because hook pins are repository-wide gates and a silent bump changes the checks every contributor runs.

A vulnerability fix on an indirect Go module is the one exception to the disable rule: the rule that re-enables it sits after `Disable indirect Go dependency updates`, and Renovate's last matching rule wins. Because `addLabels` merges across matching rules, re-enabling alone would also hand it the `lgtm` and `approved` labels from the non-major Go rule and put it in the `gomod non-major` group, so it would merge without a human inside a mixed PR. The auto-approve rule therefore excludes indirect vulnerability fixes with `$not(isVulnerabilityAlert = true and depType = "indirect")`, and a separate rule gives the fix `manual-review-required` and `ok-to-test` and the `manual-` branch prefix, so it joins the manual security PR and never shares a branch with an auto-approved update. A human still confirms the advisory covers what the module does. Direct dependency fixes keep the update-type policy, because that is the behaviour they had before this exception existed.

## Go module behavior

```text
patch/minor/pin (non-0.x)    → approve
0.x patch/minor/pin          → human
major                        → human
vulnerability fix (direct)   → follows update type
vulnerability fix (indirect) → human
vulnerability fixes          → grouped per review tier (auto-/manual-security-fixes)
indirect                     → disabled (vulnerability fixes excepted)
digest                       → disabled
Go-incompatible              → filtered out
import migration             → automatic
go mod tidy                  → automatic
controller-runtime           → grouped with kubernetes monorepo
```

## Local validation

Install hooks once:

```sh
make install-hooks
```

Run the repository check directly:

```sh
make validate
```

The pre-commit hook runs `make validate` whenever `default.json` changes, alongside secret scanning, JSON validation, and file-hygiene checks. MintMaker updates the pinned Renovate validator version in `Makefile` via `renovate.json`. This repository intentionally does not use a GitHub Actions workflow.

## Rollout and rollback

Create and protect this repository before modifying consumers. Migrate one repository at a time and use a `renovate/reconfigure` PR to prove that MintMaker can resolve the remote preset.

If a consumer regresses, restore its previous standalone `renovate.json`. Do not delete or rename this repository while any consumer extends it.

Prow removes `lgtm` after a branch synchronization. MintMaker currently does not restore it after a rebase or regenerated update, so a trusted reviewer must reissue `/lgtm` until the separate trusted-app sticky-LGTM enhancement is available.
