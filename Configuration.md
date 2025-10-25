# Configuration Guide

> ⚠️ **BREAKING CHANGES in Latest Release**  
> The configuration format has been updated significantly. Key changes:
> - The `idle ... end` block is now renamed to **`stasis ... end`**  
> - Config execution now happens **in order**, and **timeouts are per-step** instead of global  
> - New top-level actions for lid events: `lid_close_action` and `lid_open_action`
>
> See the [Configuration Guide](https://github.com/saltnpepper97/stasis/wiki/Configuration) for detailed migration instructions.
## Migration Example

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

# Default timeout for apps (in seconds)
app_default_timeout 300

#
# Stasis configuration
#
stasis:
  pre_suspend_command "hyprlock"
  monitor_media true
  ignore_remote_media true
  respect_idle_inhibitors true
  #lid_close_action "lock-screen"
  #lid_open_actoin "wake"
  # Debounce: default is 3s; can be customized if needed
  # debounce-seconds 4

  inhibit_apps [
    "vlc"
    "Spotify"
    "mpv"
    r".*\.exe"
    r"steam_app_.*"
    r"firefox.*"
  ]

  # Desktop-only idle actions (applies to all devices)
  lock_screen:
    timeout 300
    command "swaylock"
    resume-command "notify-send 'Welcome Back $env.USER!'"
  end

  dpms:
    timeout 60
    command "niri msg action power-off-monitors"
    resume-command "niri msg action power-on-monitors"
  end

  suspend:
    timeout 1800
    command "systemctl suspend"
    resume-command None
  end

  # Laptop-only AC actions
  on_ac:

    # Step 1: Adjust brightness (instant)
    # define it first so it does not retrigger later
    custom-brightness-instant:
      timeout 0
      command "brightnessctl set 100%"
    end

    # Step 1: Ensure screen is locked
    lock_screen:
      timeout 300
      command "swaylock"
    end

    brightness:
      timeout 10
      command "brightnessctl set 30%"
    end

    # Step 2: Turn off monitors after dropping brightness
    dpms:
      timeout 60
      command "niri msg action power-off-monitors"
    end

    # Step 4: Suspend after idle period
    suspend:
      timeout 300
      command "systemctl suspend"
    end

    # Step 5: Custom AC action
    custom:
      timeout 300
      command "notify-send 'AC mode custom action'"
    end
  end

  # Laptop-only battery actions
  on_battery:

    # Step 1: Lock screen
    lock_screen:
      timeout 300
      command "swaylock"
    end

    # Step 2: Turn off monitors
    dpms:
      timeout 300
      command "niri msg action power-off-monitors"
    end

    # Step 3: Reduce brightness
    brightness:
      timeout 10
      command "brightnessctl set 30%"
    end

    # Step 4: Suspend sooner than AC
    suspend:
      timeout 1200
      command "systemctl suspend"
    end

    # Step 5: Custom battery action
    custom:
      timeout 300
      command "notify-send 'Battery mode custom action'"
    end
  end
end
```

## Configuration Options

### Idle Block Configuration

#### Global Variables
Outside of the `idle:` block you can define custom global variables to use as repeat variables.
```rune
default_timeout 30
stasis:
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
stasis:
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
stasis:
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
    custom-instant-brightness:
      timeout 0
      command "brightnessctl set 60%"
    end
    
    lock-screen:
      command "swaylock"
      lock-command "swaylock"
      timeout 180
      resume-command "notify-send 'Unlocked (Battery)'"
    end

    brightness:
      timeout 10
      command "brightnessctl set 30%"
    end

    dpms:
      command "niri msg action power-off-monitors"
      timeout 10
      resume-command "niri msg action power-on-monitors"
    end

    suspend:
      command "systemctl suspend"
      timeout 300
    end
  end
end
```

### General Notes on RUNE in Stasis

**Variable naming:** RUNE has a loose variable naming convention when it comes to **snake-case** vs **kebab-case** `-`/`_`. Avoid mixed cases in the same name, e.g. `this_is-bad`

**Null values:** Both `null` and `None` are accepted and treated as no value. Of course you could just remove the config values altogether as well.
```rune
stasis:
  pre-suspend-command None
  debounce-seconds null
end
```

**Empty arrays:** are valid:
```rune
stasis:
  inhibit_apps []
end
```