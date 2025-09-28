# Welcome to the Stasis Wiki

## Quick Links
 
[Configuration Guide](https://github.com/saltnpepper97/stasis/wiki/Configuration)  
[CLI](https://github.com/saltnpepper97/stasis/wiki/CLI)  
[Troubleshooting](https://github.com/saltnpepper97/stasis/wiki/Troubleshooting)

## What is Stasis?

Stasis is a modern Wayland idle manager built to be simple, effective, and reliable.
It helps you manage your session’s idle state with smart timeouts, media awareness, and app-specific inhibition—all powered by the clean and intuitive [RUNE](https://github.com/saltnpepper97/rune-cfg.git) configuration language

>Think of Stasis as the guardian of your Wayland session’s activity, keeping your system balanced between being active when you need it and saving power when you don’t.




## Supported Compositors
Stasis integrates with each compositor's **native IPC Protocol** to detect apps and handle idle inhibition. If no officially supported compositor is found it falls back to using process detection

| Compositor | Status |
|-------------|--------|
| Niri | ✅ Tested & working |
| River | ✅ Supported (process-based detection fallback) |
| Hyprland | ✅ Supported |
| Others | ❌ Not yet (contributions welcome!) see [CONTRIBUTING]() for details |

## Getting Started
### Running Manually
``` 
stasis 
```

### Systemd Service (Recommended)
Create `~/.config/systemd/user/stasis.service`
```
[Unit]
Description=Stasis Wayland Idle Manager
After=graphical-session.target

[Service]
ExecStart=%h/.local/bin/stasis
# Use /usr/local/bin/stasis if installed system-wide
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
```
