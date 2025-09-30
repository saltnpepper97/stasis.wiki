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