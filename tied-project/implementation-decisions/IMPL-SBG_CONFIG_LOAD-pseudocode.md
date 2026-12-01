# [IMPL-SBG_CONFIG_LOAD] [ARCH-SBG_USER_STATE_LAYOUT] [REQ-SBG_USER_CONFIG]

Grammar-Version: v2

## LOAD_CONFIG

- [IMPL-SBG_CONFIG_LOAD] [ARCH-SBG_USER_STATE_LAYOUT] [REQ-SBG_USER_CONFIG] How: Read TOML from user config path with defaults.

procedure LOAD_CONFIG:
  # [IMPL-SBG_CONFIG_LOAD] [ARCH-SBG_USER_STATE_LAYOUT] [REQ-SBG_USER_CONFIG] How: Load TOML config with defaults.
  Contract:
    INPUT: config_path optional
    OUTPUT: config
    POST: config includes sweep_roots and rules
    EFFECTS: IO
    TERMINATION: total
  path := config_path OR default_config_path()
  READ TOML into config struct
  RETURN config