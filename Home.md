# Welcome to the Stasis Wiki

## Quick Links
 
[Website](https://saltnpepper97.github.io/stasis/)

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
