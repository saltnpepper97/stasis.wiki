# Configuration Guide

> ⚠️ **BREAKING CHANGES in Latest Release**  
> The configuration format has been significantly updated:
> - **`lock-command`** is now configured inside the `lock-screen` block (helps Stasis detect running lockscreen instances)
> - **`resume-command`** is now per-action and optional (moved from global `idle` level into individual action blocks)
> - **`debounce-seconds`** is now configurable at the top `idle` level (default is 3s, previously hardcoded to 3s)
> - **Global `resume_command`** has been removed - use per-action `resume-command` instead
> - **`pre_suspend_command`** is now **`pre-suspend-command`** (kebab-case)
>
> See the migration example below to update your config.

## Migration Example

**Old format:**
```rune
idle:
  resume_command "systemctl resume-sessions"  # ❌ No longer supported
  pre_suspend_command "notify-send 'Suspending'"
  
  lock_screen:
    timeout = 300
    command "swaylock"  # ❌ No lock-command specified
  end
end
```

**New format:**
```rune
idle:
  ignore_remote_media ✅ This stops KDEConnect and other apps who play connected media from triggering timer pauses
  pre-suspend-command "notify-send 'Suspending'"  # ✅ Now kebab-case or snake_case
  debounce-seconds 4  # ✅ Now configurable (optional, default is 3)
  
  lock-screen:
    timeout = 300
    command "swaylock"
    lock-command "swaylock"  # ✅ Required for lock detection
    resume-command "notify-send 'Welcome back!'"  # ✅ Per-action resume
  end
  
  dpms:
    timeout = 330
    command "niri msg action power-off-monitors"
    resume-command "niri msg action power-on-monitors"  # ✅ Per-action resume
  end
end
```

---

Stasis uses a configuration file written in [[RUNE](https://github.com/saltnpepper97/rune-cfg.git)](https://github.com/saltnpepper97/rune-cfg.git), a simple but effective configuration language designed for clarity and ease of use.

## Configuration File Location
The default config can be found at:

```
/usr/share/doc/stasis/stasis.rune
```

Create the configuration file at:
```
~/.config/stasis/stasis.rune
```

To get started quickly, copy the default config or use the example config below:
```
mkdir -p ~/.config/stasis
cp /usr/share/doc/stasis/stasis.rune ~/.config/stasis/stasis.rune
```

## Example Configuration
Create the configuration file at `~/.config/stasis/stasis.rune` and copy this:

```rune
@author "Dustin Pilgrim"
@description "Stasis configuration file"

idle:
  monitor-media true
  respect-idle-inhibitors true
  pre-suspend-command None
  debounce-seconds 4
  
  inhibit_apps [
    "mpv",
    r".*\.exe",
    r"steam_app_.*",
    r"DUSK.*"
  ]
  
  lock-screen:
    lock-command "hyprlock"
    timeout = 5
    command "hyprlock"
    resume-command "notify-send 'Welcome Back $env.USER!'"
  end
  
  dpms:
    timeout = 10
    command "niri msg action power-off-monitors"
    resume-command "niri msg action power-on-monitors"
  end
  
  suspend:
    timeout 15
    command "systemctl suspend"
    resume-command None
  end
end
```

## Configuration Options

### Idle Block Configuration

#### Global Variables
Outside of the `idle:` block you can define custom global variables to use as repeat variables.
```rune
default_timeout 30
idle:
  ...
  lock-screen:
    timeout: default_timeout
    command: "swaylock"
  end
end
```

#### Top Level Variables
- **`monitor-media [boolean]`** - Automatically detect media playback to prevent idle
- **`respect-idle-inhibitors [boolean]`** - Honor Wayland idle inhibitor protocols (Note: Firefox and Steam don't pick this up, very few apps do. For inhibiting Stasis during video playback the `monitor-media` option is recommended)
- **`pre-suspend-command [string]`** - Command to run before system suspend operations
- **`debounce-seconds [integer]`** - Time in seconds to debounce idle state changes (default: 3)
- **`inhibit_apps [array]`** - Array of application names/regex patterns to prevent idle

#### App Inhibitor Patterns

The `inhibit_apps` array supports both literal app names and regex patterns using raw string syntax:

```rune
inhibit_apps [
  "spotify"              # Exact match
  "mpv"                  # Exact match
  r".*\.exe"             # Regex: any .exe file
  r"steam_app_\d+.*"     # Regex: Steam applications with digits
  r"firefox.*"           # Regex: Firefox and variants
  r"^chrome.*"           # Regex: Chrome browsers (starts with 'chrome')
  r".*[Vv]ideo.*"        # Regex: apps containing 'Video' or 'video'
]
```

**Regex Pattern Guidelines:**
- Use raw string syntax: `r"pattern"` for all [regex](https://docs.rs/regex/latest/regex#syntax) patterns
- Escape special characters properly: `\.` for literal dots, `\d+` for digits
- Use `.*` for wildcard matching
- Use `^` for start-of-string and `$` for end-of-string anchors
- Test your patterns with verbose logging to ensure they match correctly

> NOTE: Stasis uses [regex](https://docs.rs/regex/latest/regex#syntax) crate for pattern matching

### Action Blocks
Each action block has the following configurable parameters:

- **`timeout [integer]`** - Time in seconds before executing a command
- **`command [string]`** - Command to execute when timeout is reached
- **`resume-command [string]`** (optional) - Command to execute when resuming from this action
- **`lock-command [string]`** (lock-screen only) - Command used to detect if lockscreen is already running

#### Pre-Defined Action Blocks
> Stasis comes with a set of **pre-defined** action blocks that are reserved for specific actions. Those action blocks are as follows:

**Lock Screen** (`lock_screen` or `lock-screen`)
- Special parameter: `lock-command` - Used to detect running lockscreen instances

**Suspend** (`suspend`)

**DPMS** (`dpms`)

**Brightness** (`brightness`)

#### Custom Action Blocks
Don't want to use the pre-defined system or just want to further extend the usage of Stasis for other purposes? That is where **custom action blocks** are handy. You can define an action block as follows:

```rune
idle:
  ...
  hibernate:
    timeout 3600  # 1 hour
    command "systemctl hibernate"
    resume-command "notify-send 'System resumed from hibernation'"
  end
  
  shutdown:
    timeout 7200  # 2 hours
    command "systemctl poweroff"
  end
  
  notify_user:
    timeout 600   # 10 minutes
    command "notify-send 'Long idle detected'"
  end
  
  backup_data:
    timeout 1200  # 20 minutes
    command "/home/user/scripts/backup.sh"
    resume-command "/home/user/scripts/backup-cleanup.sh"
  end
end
```

### Laptop-Specific Configuration (AC/Battery)

Stasis supports separate configurations for AC power and battery modes on laptops:

```rune
idle:
  monitor-media true
  respect-idle-inhibitors true
  
  # Laptop-only AC actions
  on_ac:
    lock-screen:
      command "swaylock"
      lock-command "swaylock"
      timeout 300
      resume-command "notify-send 'Unlocked (AC)'"
    end

    dpms:
      command "niri msg action power-off-monitors"
      timeout 300
      resume-command "niri msg action power-on-monitors"
    end

    brightness:
      command "brightnessctl set 100%"
      timeout 0
    end

    suspend:
      command "systemctl suspend"
      timeout 1800
    end
  end

  # Laptop-only battery actions
  on_battery:
    lock-screen:
      command "swaylock"
      lock-command "swaylock"
      timeout 300
      resume-command "notify-send 'Unlocked (Battery)'"
    end

    dpms:
      command "niri msg action power-off-monitors"
      timeout 300
      resume-command "niri msg action power-on-monitors"
    end

    brightness:
      command "brightnessctl set 30%"
      timeout 0
    end

    suspend:
      command "systemctl suspend"
      timeout 1200
    end
  end
end
```

### General Notes on RUNE in Stasis

**Variable naming:** RUNE has a loose variable naming convention when it comes to **snake-case** vs **kebab-case** `-`/`_`. Avoid mixed cases in the same name, e.g. `this_is-bad`

**Null values:** Both `null` and `None` are accepted and treated as no value. Of course you could just remove the config values altogether as well.
```rune
idle:
  pre-suspend-command None
  debounce-seconds null
end
```

**Empty arrays:** are valid:
```rune
idle:
  inhibit_apps []
end
```