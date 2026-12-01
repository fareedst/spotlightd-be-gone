# [IMPL-SBG_RULES] [ARCH-SBG_CORE_PURE] [REQ-SBG_CLASSIFICATION]

Grammar-Version: v2

## RULES_CONTAINER

- [IMPL-SBG_RULES] [ARCH-SBG_CORE_PURE] [REQ-SBG_CLASSIFICATION] How: Hold exclude and prune pattern sets for classify and sweep.

procedure LOAD_RULES_FROM_CONFIG:
  # [IMPL-SBG_RULES] [ARCH-SBG_CORE_PURE] [REQ-SBG_CLASSIFICATION] How: Build Rules from config section.
  Contract:
    INPUT: config_rules_section
    OUTPUT: rules
    POST: rules usable by CLASSIFY_PATH
    EFFECTS: pure
    TERMINATION: total
  PARSE patterns from config
  RETURN rules