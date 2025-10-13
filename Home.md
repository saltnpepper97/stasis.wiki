# Welcome to the Stasis Wiki

> ⚠️ **BREAKING CHANGES in Latest Release**  
> The configuration format has been updated. Key changes:
> - `lock-command` is now configured **inside** the `lock-screen` block (helps detect running lockscreen instances)
> - `resume-command` is now **per-action** and optional (moved from global `idle` level into individual action blocks like `lock-screen`, `dpms`, `suspend`)
> - `debounce-seconds` is now configurable at the top level (default remains 3s)
>
> See the [Configuration Guide](https://github.com/saltnpepper97/stasis/wiki/Configuration) for migration details.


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

| Compositor | Support Status | Notes |
|------------|---------------|-------|
| **Niri** | ✅ Full Support | Tested and working perfectly |
| **Hyprland** | ✅ Full Support | Native IPC integration |
| **labwc** | ⚠️ Limited | Process-based fallback (details below) |
| **River** | ⚠️ Limited | Process-based fallback (details below) |
| **Your Favorite** | 🤝 PRs Welcome | Help us expand support! |

## Running Stasis
### Running Manually

Stasis must be started from within a running Wayland session.
You can start Stasis using the following command:


``` 
stasis 
```

### Systemd Service (Recommended)
Create `~/.config/systemd/user/stasis.service`
```
[Unit]
Description=Stasis Wayland Idle Manager
After=graphical-session.target
Wants=graphical-session.target

[Service]
Type=simple
ExecStart=%h/.local/bin/stasis
Restart=always
RestartSec=5
Environment=WAYLAND_DISPLAY=wayland-0

# Optional: wait until WAYLAND_DISPLAY exists
ExecStartPre=/bin/sh -c 'while [ ! -e /run/user/%U/wayland-0 ]; do sleep 0.1; done'

[Install]
WantedBy=default.target
```
