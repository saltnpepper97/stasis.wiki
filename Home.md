# Welcome to the Stasis Wiki

> ⚠️ **BREAKING CHANGES in Latest Release**  
> The configuration format has been updated significantly. Key changes:
> - The `idle ... end` block is now renamed to **`stasis ... end`**  
> - Config execution now happens **in order**, and **timeouts are per-step** instead of global  
> - New top-level actions for lid events: `lid_close_action` and `lid_open_action`
>
> See the [Configuration Guide](https://github.com/saltnpepper97/stasis/wiki/Configuration) for detailed migration instructions.

## Quick Links
 
[Configuration Guide](https://github.com/saltnpepper97/stasis/wiki/Configuration)  
[CLI](https://github.com/saltnpepper97/stasis/wiki/CLI)  
[Troubleshooting](https://github.com/saltnpepper97/stasis/wiki/Troubleshooting)  
[Waybar](https://github.com/saltnpepper97/stasis/wiki/Waybar)  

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

**NOTE:** Before you begin, please make sure you are part of the `input` group.

to check whether you are a part of the `input` group run this following command in
your terminal:

```
groups $USER
```

if you get something like 

```
dustin : dustin wheel audio input storage video
```

you are good to go. If `input` does not show up like above run

```
sudo usermod -a -G input $USER
```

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
