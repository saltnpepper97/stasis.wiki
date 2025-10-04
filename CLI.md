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

# Trigger all idle timers immediately
stasis trigger-idle

# Trigger `pre-suspend-command`
stasis trigger-pre-suspend

# Get detailed printout of current config and idle info
stasis info
```

## Stasis Info

### Example printout

```
General:
  ResumeCommand      = killall waybar && waybar
  PreSuspendCommand  = notify-send 'Suspending in 3 seconds...' && sleep 3
  MonitorMedia       = true
  RespectInhibitors  = true
  InhibitApps        = mpv,(regex) .*\.exe,(regex) steam_app_.*
  IdleTime           = 0s
  Uptime             = 2s
  IdleInhibited      = false

Actions:
  [Desktop]
    desktop.dpms         Timeout=330 Kind=dpms Command="niri msg action power-off-monitors"
    desktop.lock-screen  Timeout=300 Kind=lock_screen Command="hyprlock"
    desktop.suspend      Timeout=1800 Kind=suspend Command="systemctl suspend"
```