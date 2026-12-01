# [IMPL-SBG_CLI_ENTRY] [ARCH-SBG_CLI_LIBRARY_SPLIT] [REQ-SBG_CLI_SURFACE]

Grammar-Version: v2

## CLI_DISPATCH

- [IMPL-SBG_CLI_ENTRY] [ARCH-SBG_CLI_LIBRARY_SPLIT] [REQ-SBG_CLI_SURFACE] How: Parse clap command and delegate to orchestration API.

procedure CLI_MAIN:
  # [IMPL-SBG_CLI_ENTRY] [ARCH-SBG_CLI_LIBRARY_SPLIT] [REQ-SBG_CLI_SURFACE] How: Parse argv and dispatch orchestration.
  Contract:
    INPUT: argv
    OUTPUT: exit_code
    POST: subcommand mapped to sweep, resweep, status, list, unmark, or forget-root
    EFFECTS: IO
    TERMINATION: total
  PARSE cli into command enum
  LOAD config
  MATCH command
    sweep => RUN_SWEEP(...)
    resweep => RUN_RESWEEP(...)
    status => STATUS_SNAPSHOT(...)
    ...
  RETURN exit_code