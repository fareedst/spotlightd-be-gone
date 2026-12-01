# [IMPL-SBG_CLASSIFY] [ARCH-SBG_CORE_PURE] [REQ-SBG_CLASSIFICATION]

Grammar-Version: v2

## CLASSIFY_PATH

- [IMPL-SBG_CLASSIFY] [ARCH-SBG_CORE_PURE] [REQ-SBG_CLASSIFICATION] How: Derive Verdict action from path segments and Rules.

procedure CLASSIFY_PATH:
  # [IMPL-SBG_CLASSIFY] [ARCH-SBG_CORE_PURE] [REQ-SBG_CLASSIFICATION] How: Match path against rules and return Verdict.
  Contract:
    INPUT: path, rules
    OUTPUT: verdict
    PRE: path is normalized for comparison
    POST: verdict.action in {exclude, prune, pass}
    EFFECTS: pure
    TERMINATION: total
  FOR each rule in rules
    IF path matches rule pattern THEN
      RETURN verdict with matching action
  RETURN pass verdict