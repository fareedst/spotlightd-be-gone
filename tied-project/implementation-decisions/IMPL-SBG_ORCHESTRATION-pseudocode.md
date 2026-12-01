# [IMPL-SBG_ORCHESTRATION] [ARCH-SBG_ORCHESTRATION] [REQ-SBG_ORCHESTRATION]

Grammar-Version: v2

## RUN_SWEEP

- [IMPL-SBG_ORCHESTRATION] [ARCH-SBG_ORCHESTRATION] [REQ-SBG_ORCHESTRATION] How: Resolve roots, collect hits, apply mark when not dry_run.

procedure RUN_SWEEP:
  # [IMPL-SBG_ORCHESTRATION] [ARCH-SBG_ORCHESTRATION] [REQ-SBG_ORCHESTRATION] How: Coordinate roots, sweep collection, and conditional marking.
  Contract:
    INPUT: config, paths, dry_run
    OUTPUT: stats
    PRE: config loads rules and ledger
    POST: stats reflect scanned, marked, errors
    EFFECTS: IO, State
    TERMINATION: total
  roots := RESOLVE_SWEEP_ROOTS(config, paths)
  FOR each root in roots
    hits := COLLECT_HITS(root, rules)
    FOR each hit in hits
      IF NOT dry_run THEN CALL MARK_DIRECTORY(hit)
  AGGREGATE stats
  RETURN stats

## COLLECT_HITS

- [IMPL-SBG_ORCHESTRATION] [IMPL-SBG_SWEEP_WALK] [ARCH-SBG_ORCHESTRATION] [REQ-SBG_SWEEP_PRUNE] How: Composition stub for sweep walk callee.

procedure COLLECT_HITS:
  # [IMPL-SBG_ORCHESTRATION] [IMPL-SBG_SWEEP_WALK] [ARCH-SBG_ORCHESTRATION] [REQ-SBG_SWEEP_PRUNE] How: Delegated to sweep walk (composition stub).
  Contract:
    INPUT: root, rules
    OUTPUT: hits
    EFFECTS: IO
    TERMINATION: total
  RETURN hits

## MARK_DIRECTORY

- [IMPL-SBG_ORCHESTRATION] [IMPL-SBG_MARKER] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_MARKER_EXCLUSION] How: Composition stub for marker callee.

procedure MARK_DIRECTORY:
  # [IMPL-SBG_ORCHESTRATION] [IMPL-SBG_MARKER] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_MARKER_EXCLUSION] How: Delegated to marker module (composition stub).
  Contract:
    INPUT: dir
    OUTPUT: ok
    EFFECTS: IO
    TERMINATION: total
  RETURN ok