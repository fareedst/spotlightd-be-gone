# [IMPL-SBG_GIT_EXCLUDE] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_GIT_LOCAL_EXCLUDE]

Grammar-Version: v2

## ENSURE_GIT_EXCLUDE

- [IMPL-SBG_GIT_EXCLUDE] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_GIT_LOCAL_EXCLUDE] How: Append marker-relative path to .git/info/exclude when inside repo.

procedure ENSURE_GIT_EXCLUDE:
  # [IMPL-SBG_GIT_EXCLUDE] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_GIT_LOCAL_EXCLUDE] How: Idempotent info/exclude update.
  Contract:
    INPUT: marked_dir
    OUTPUT: path_to_exclude_file | none
    POST: idempotent line in info/exclude when git root found
    EFFECTS: IO
    TERMINATION: total
  git_dir := FIND_GIT_DIR(marked_dir)
  IF git_dir is none THEN RETURN none
  APPEND exclude line if missing
  RETURN info/exclude path