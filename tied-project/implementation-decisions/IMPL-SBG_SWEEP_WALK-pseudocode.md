# [IMPL-SBG_SWEEP_WALK] [ARCH-SBG_ORCHESTRATION] [REQ-SBG_SWEEP_PRUNE]

Grammar-Version: v2

## COLLECT_HITS

- [IMPL-SBG_SWEEP_WALK] [ARCH-SBG_ORCHESTRATION] [REQ-SBG_SWEEP_PRUNE] How: Walk tree, classify entries, skip pruned subtrees, collect exclude hits.

procedure COLLECT_HITS:
  # [IMPL-SBG_SWEEP_WALK] [ARCH-SBG_ORCHESTRATION] [REQ-SBG_SWEEP_PRUNE] How: Depth-first walk with prune skip and exclude collection.
  Contract:
    INPUT: root, rules
    OUTPUT: hits
    PRE: root is directory
    POST: each hit path classified as exclude
    EFFECTS: IO
    TERMINATION: total
  FOR each entry under root (depth-first)
    verdict := CALL CLASSIFY_PATH(entry, rules)
    IF verdict.action is prune THEN SKIP subtree
    IF verdict.action is exclude THEN APPEND to hits
  RETURN hits

procedure CLASSIFY_PATH:
  # [IMPL-SBG_CLASSIFY] [ARCH-SBG_CORE_PURE] [REQ-SBG_CLASSIFICATION] How: Composition stub for classify during walk.
  Contract:
    INPUT: path, rules
    OUTPUT: verdict
    EFFECTS: pure
    TERMINATION: total
  RETURN verdict