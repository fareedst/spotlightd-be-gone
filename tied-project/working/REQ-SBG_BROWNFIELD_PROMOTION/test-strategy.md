# Test strategy — REQ-SBG_BROWNFIELD_PROMOTION

Brownfield promotion: **no new RED product tests** unless `@build-plan` finds an REQ without any test anchor (gap).

## Existing evidence (baseline)

| Check | Command / artifact | Expected |
|-------|-------------------|----------|
| Workspace tests | `PATH=…1.96… cargo test --workspace` | 40 passed |
| CI mirror | `make ci` | all green |
| Composition | `crates/sbg/tests/*.rs` | 6 integration tests |

## Promotion gates (build-plan)

| ID | Gate |
|----|------|
| T-001 | Each `implemented_observed` REQ cites test module or test name in detail |
| T-002 | Each `implemented_static` REQ cites source path + optional unit test |
| T-003 | Each `deferred` REQ lists verification gap in `limitations` |
| T-004 | `pseudocode_validate` clean for all new/changed IMPL sidecars |
| T-005 | `tied_validate_consistency` zero errors |
| T-006 | `make ci` after any doc-only edits |

## Security

- No live `launchctl load` in promotion steps.
- MCP writes only under `tied-project/`.