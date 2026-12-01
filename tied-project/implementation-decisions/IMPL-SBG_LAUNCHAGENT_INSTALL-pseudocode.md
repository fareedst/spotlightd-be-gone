# [IMPL-SBG_LAUNCHAGENT_INSTALL] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_LAUNCHAGENT]

Grammar-Version: v2

## PLIST_AND_INSTALL

- [IMPL-SBG_LAUNCHAGENT_INSTALL] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_LAUNCHAGENT] How: Emit LaunchAgent plist XML; install writes user LaunchAgents (deferred live load).

procedure PLIST_XML:
  # [IMPL-SBG_LAUNCHAGENT_INSTALL] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_LAUNCHAGENT] How: Build LaunchAgent plist XML.
  Contract:
    INPUT: bin, config_path, interval, log_path
    OUTPUT: xml string
    POST: valid plist keys for ProgramArguments and StartInterval
    EFFECTS: pure
    TERMINATION: total
  BUILD xml from parameters
  RETURN xml

procedure INSTALL_LAUNCHAGENT:
  # [IMPL-SBG_LAUNCHAGENT_INSTALL] [ARCH-SBG_MACOS_INTEGRATION] [REQ-SBG_LAUNCHAGENT] How: Write and load user agent.
  Contract:
    INPUT: config_path
    OUTPUT: ok | platform_error
    EFFECTS: IO
    TERMINATION: total
  WRITE plist to LaunchAgents directory
  LOAD via launchctl when on macOS