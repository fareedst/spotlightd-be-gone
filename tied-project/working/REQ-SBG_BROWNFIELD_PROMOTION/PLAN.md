# REQ-SBG_BROWNFIELD_PROMOTION — brownfield V+R+A+I elevation

**Request token:** `REQ-SBG_BROWNFIELD_PROMOTION`  
**plan_phase:** `verification-complete`  
**depth_tier:** `minimal`  
**gate_policy:** `advisory`  
**Brownfield:** elevates EDPC claims + README + existing tests into project TIED indexes (retroactive pseudo-code; no mandatory product feature work).

**JEV plan-skills adjunct:** skipped (no JEV skill in scope).  
**Plan process tools adjunct:** skipped.

## Restated goal

Populate [`tied-project/`](../../../) **requirements**, **architecture**, and **implementation** indexes and detail files from brownfield evidence (EDPC comprehension, claims ledger, developer mirror, test-coverage close-out), including **deferred** domains as traceable REQ stubs.

## Refinement log (`@refine-plan`, 2026-12-01)

| Topic | Resolution |
|-------|------------|
| Execution lane | **`@build-plan`** after this refine (TIED MCP writes + pseudo-code; minimal/no product code) |
| REQ count | **14 product REQs** + parent `REQ-SBG_BROWNFIELD_PROMOTION`; cross-cutting merged (no separate CLASSIFICATION_ORDER vs MODULE_BEHAVIOR) |
| Meta domains 14, 18–20 | No REQ row — documented under parent acceptance + EDPC trace |
| Test evidence | CL-SBG-005 → **40/40** on rustc 1.96 (`make ci`) |
| `project-identity.v1.yaml` | Fix `writable_root` to this repo in **build-plan bootstrap** |
| Adversarial inquiry | Not activated at `minimal` tier |

## Evidence inputs

| Artifact | Path |
|----------|------|
| EDPC charter (20 domains) | [`../REQ-TIED_EDPC_COMPREHENSION/evidence/edpc/client-assessment-charter.v1.yaml`](../REQ-TIED_EDPC_COMPREHENSION/evidence/edpc/client-assessment-charter.v1.yaml) |
| Claims | [`../REQ-TIED_EDPC_COMPREHENSION/evidence/edpc/claims-ledger.v1.yaml`](../REQ-TIED_EDPC_COMPREHENSION/evidence/edpc/claims-ledger.v1.yaml) |
| Queues Q-001/A-003 | [`../REQ-TIED_EDPC_COMPREHENSION/evidence/edpc/edpc-queues.v1.yaml`](../REQ-TIED_EDPC_COMPREHENSION/evidence/edpc/edpc-queues.v1.yaml) |
| Mirror | [`../../../docs/DEVELOPER_MIRROR.md`](../../../docs/DEVELOPER_MIRROR.md) |
| Test close-out | [`../../non-tied-plans/sbg-test-coverage/evidence/close-out-handoff.md`](../../non-tied-plans/sbg-test-coverage/evidence/close-out-handoff.md) |

## Canonical REQ catalog (index targets)

| Token | EDPC domain | Status class | Evidence |
|-------|-------------|--------------|----------|
| `REQ-SBG_BROWNFIELD_PROMOTION` | 20 (governance) | parent | This PLAN |
| `REQ-SBG_MARKER_EXCLUSION` | 1, 15 | implemented_static | CL-SBG-001, README |
| `REQ-SBG_CLASSIFICATION` | 3 | implemented_static | CL-SBG-003, F-002 |
| `REQ-SBG_SWEEP_PRUNE` | 2, 3 | implemented_static | CL-SBG-002, sweep tests |
| `REQ-SBG_PERSISTENCE` | 3, 8 | implemented_static | ledger, roots, list/unmark |
| `REQ-SBG_GIT_LOCAL_EXCLUDE` | 3 | implemented_static | gitignore tests |
| `REQ-SBG_CLI_SURFACE` | 5 | implemented_static | main.rs, cli_smoke |
| `REQ-SBG_USER_CONFIG` | 11 | implemented_static | config.rs |
| `REQ-SBG_ORCHESTRATION` | 3, 7 | implemented_static | orchestration.rs |
| `REQ-SBG_LAUNCHAGENT` | 4 | deferred | install.rs, plist unit test |
| `REQ-SBG_SPOTLIGHT_OBSERVED` | 6 | deferred | no live mdutil/Spotlight observe |
| `REQ-SBG_AUTOMATED_VERIFICATION` | 9, 10 | implemented_observed | 40 tests, make ci |
| `REQ-SBG_CI` | 12 | deferred | no `.github/workflows` |
| `REQ-SBG_TIED_CLIENT_BOUNDARY` | 17 | implemented_static | CL-TIED-001/002 |

**Excluded from REQ index (rationale in parent detail):** domain 13 telemetry, 14 cost, 7 OFSM live ops, 18–19 methodology bulk (link only).

## ARCH catalog

| Token | REQ dependencies |
|-------|------------------|
| `ARCH-SBG_WORKSPACE` | layout, deps MSRV |
| `ARCH-SBG_CORE_PURE` | classification, persistence core |
| `ARCH-SBG_CLI_LIBRARY_SPLIT` | CLI, orchestration |
| `ARCH-SBG_USER_STATE_LAYOUT` | config, paths |
| `ARCH-SBG_ORCHESTRATION` | sweep/resweep, error tolerance |
| `ARCH-SBG_MACOS_INTEGRATION` | marker, git, LaunchAgent |
| `ARCH-SBG_TIED_CLIENT_LAYOUT` | tied-project vs tied-bundle |

## IMPL catalog (retroactive sidecars)

| Token | Module(s) |
|-------|-----------|
| `IMPL-SBG_CLASSIFY` | `sbg-core/classify.rs` |
| `IMPL-SBG_RULES` | `sbg-core/rules.rs` |
| `IMPL-SBG_PERSISTENCE` | `ledger.rs`, `roots.rs` |
| `IMPL-SBG_SWEEP_WALK` | `sweep.rs` |
| `IMPL-SBG_MARKER` | `marker.rs` |
| `IMPL-SBG_GIT_EXCLUDE` | `gitignore.rs` |
| `IMPL-SBG_ORCHESTRATION` | `orchestration.rs` |
| `IMPL-SBG_CONFIG_LOAD` | `config.rs` |
| `IMPL-SBG_LAUNCHAGENT_INSTALL` | `install.rs` |
| `IMPL-SBG_CLI_ENTRY` | `main.rs` |

Every `essence_pseudocode` block: token comments per `[PROC-IMPL_PSEUDOCODE_TOKENS]`; brownfield **retrofit** from current code (LEAP only if code must change).

## Traceability sketch

```mermaid
flowchart TB
  subgraph req [REQ_SBG]
    R1[REQ_SBG_MARKER_EXCLUSION]
    R2[REQ_SBG_CLASSIFICATION]
    R3[REQ_SBG_SWEEP_PRUNE]
    R4[REQ_SBG_AUTOMATED_VERIFICATION]
  end
  subgraph arch [ARCH_SBG]
    A1[ARCH_SBG_CORE_PURE]
    A2[ARCH_SBG_ORCHESTRATION]
  end
  subgraph impl [IMPL_SBG]
    I1[IMPL_SBG_CLASSIFY]
    I2[IMPL_SBG_SWEEP_WALK]
    I3[IMPL_SBG_ORCHESTRATION]
  end
  R1 --> A2
  R2 --> A1
  R3 --> A2
  A1 --> I1
  A2 --> I2
  A2 --> I3
  R4 -.-> I1
  R4 -.-> I2
  R4 -.-> I3
```

## `@build-plan` phases (ordered)

1. **bootstrap** — `tied_config_get_base_path`; fix [`project-identity.v1.yaml`](../../../project-identity.v1.yaml); PRELOAD vocab `sbg-product-tokens.md`.
2. **req-author** — MCP create parent + 13 children in `requirements.yaml` + detail files.
3. **arch-author** — 7 ARCH details with `related_requirements`.
4. **impl-retrofit** — pseudo-code sidecars; `pseudocode_validate` before marking persist steps.
5. **semantic-tokens** — register all new tokens.
6. **validate** — `lint_yaml`, `tied_validate_consistency`, `tied_verify` (update if gated).
7. **doc-sync** — DEVELOPER_MIRROR §1/§8; optional claims-ledger CL-SBG-005 text refresh (non-blocking).

## Checklist entry

**Scenario:** Change to existing system — start `session-bootstrap` → `change-definition` → impact → author-requirement/architecture/impl records → pseudo-code gates → **verification** (tests already green).

## Do next

**`@build-plan`** for `REQ-SBG_BROWNFIELD_PROMOTION` (required; `plan_phase: pre-implementation`).

## Related plans

- Non-tied mirror: [`../../non-tied-plans/sbg-brownfield-vrai-promotion/PLAN.md`](../../non-tied-plans/sbg-brownfield-vrai-promotion/PLAN.md)