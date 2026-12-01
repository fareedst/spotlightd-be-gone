# [IMPL-SBG_PERSISTENCE] [ARCH-SBG_CORE_PURE] [ARCH-SBG_USER_STATE_LAYOUT] [REQ-SBG_PERSISTENCE]

Grammar-Version: v2

## LEDGER_ROUND_TRIP

- [IMPL-SBG_PERSISTENCE] [ARCH-SBG_CORE_PURE] [REQ-SBG_PERSISTENCE] How: Serialize ledger entries to user state path.

procedure LEDGER_SAVE:
  # [IMPL-SBG_PERSISTENCE] [ARCH-SBG_CORE_PURE] [REQ-SBG_PERSISTENCE] How: Serialize ledger to disk.
  Contract:
    INPUT: ledger, state_path
    OUTPUT: ok | io_error
    PRE: state_path parent exists or creatable
    POST: file contains all entries
    EFFECTS: IO
    TERMINATION: total
  WRITE serde JSON to state_path
  RETURN ok

procedure LEDGER_LOAD:
  # [IMPL-SBG_PERSISTENCE] [ARCH-SBG_CORE_PURE] [REQ-SBG_PERSISTENCE] How: Load ledger or default empty.
  Contract:
    INPUT: state_path
    OUTPUT: ledger | default_empty
    EFFECTS: IO
    TERMINATION: total
  IF file missing THEN RETURN empty ledger
  READ and PARSE into ledger
  RETURN ledger