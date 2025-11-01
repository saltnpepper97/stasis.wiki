Stasis uses [clap](https://docs.rs/clap/latest/clap/) for proccessing command line arguments.

## Options
```
# Run Stasis normally
stasis

# Specify custom config path
stasis -c "/path/to/file"

# Show version information
stasis --version

# Start Stasis with verbose logging
stasis --verbose
```

## Subcommands
```
# Reload Stasis config
stasis reload

# Stop currently running instance
stasis stop

# Pause timers
stasis pause

# Resume timers
stasis resume

# List available actions
stasis list-actions

# Trigger a specific action (i.e. lock-screen/lock_screen, suspend, mycustomblock, etc.)
stasis trigger <action>

# or

stasis trigger all

# Get detailed printout of current config and idle info
stasis info
```

## Stasis Info

### Example printout

```
Status:
  IdleTime           = 0s
  Uptime             = 44m 41s
  IdleInhibited      = false
  ManuallyInhibited  = false

Config:
  PreSuspendCommand  = -
  MonitorMedia       = true
  IgnoreRemoteMedia  = true
  RespectInhibitors  = true
  DebounceSeconds    = 5
  LidCloseAction     = ignore
  LidOpenAction      = ignore
  InhibitApps        = mpv,(regex) .*\.exe,(regex) steam_app_.*

Actions:
  [Desktop]
    lock-screen          Timeout=300 Kind=lock_screen Command="hyprlock" ResumeCommand="notify-send 'Welcome Back dustin'"
    dpms                 Timeout=60 Kind=dpms Command="niri msg action power-off-monitors" ResumeCommand="niri msg action power-on-monitors"
    suspend              Timeout=1800 Kind=suspend Command="systemctl suspend"
```