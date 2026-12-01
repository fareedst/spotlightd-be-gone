# spotlightd-be-gone product tokens (REQ-SBG)

**Scope:** Client vocabulary for brownfield TIED promotion. Methodology tokens remain in `tied-bundle/`.

## Naming

- **`REQ-SBG_*`** — product behavior, verification, or deferred boundaries
- **`ARCH-SBG_*`** — module and trust boundaries
- **`IMPL-SBG_*`** — implementation units aligned to Rust modules

## Status vocabulary (brownfield)

| Label | Meaning in detail YAML |
|-------|-------------------------|
| `implemented_static` | Behavior documented and read from source; not live-observed (EDPC `source_static`) |
| `implemented_observed` | Automated test or command receipt (e.g. 40/40 `cargo test`) |
| `deferred` | REQ stub; acceptance cites explicit verification gap |
| `documentation_only` | Traceability to EDPC/meta; no product behavior |

Authoritative **Implemented/Complete** status only via **`tied_verify`** with update when verification-gated.

## Parent request

`REQ-SBG_BROWNFIELD_PROMOTION` — elevates README and EDPC claims into project V+R+A+I.

## Trace

- Working plan: `tied-project/working/REQ-SBG_BROWNFIELD_PROMOTION/PLAN.md`
- EDPC parent: `REQ-TIED_EDPC_COMPREHENSION`
- Non-tied mirror: `tied-project/non-tied-plans/sbg-brownfield-vrai-promotion/PLAN.md`