# [IMPL-SBG_MARKER] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_MARKER_EXCLUSION]

Grammar-Version: v2

## MARK_DIRECTORY

- [IMPL-SBG_MARKER] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_MARKER_EXCLUSION] How: Create .metadata_never_index under target dir.

procedure MARK_DIRECTORY:
  # [IMPL-SBG_MARKER] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_MARKER_EXCLUSION] How: Write metadata_never_index marker file.
  Contract:
    INPUT: dir
    OUTPUT: ok | io_error
    POST: marker file exists at marker_path(dir)
    EFFECTS: IO
    TERMINATION: total
  CREATE marker file at marker_path(dir)
  RETURN ok

procedure UNMARK_DIRECTORY:
  # [IMPL-SBG_MARKER] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_MARKER_EXCLUSION] How: Remove marker and update ledger.
  Contract:
    INPUT: dir, ledger
    OUTPUT: changed: boolean
    POST: marker removed when present; ledger updated
    EFFECTS: IO, State
    TERMINATION: total
  IF marker exists THEN REMOVE and UPDATE ledger
  RETURN changed