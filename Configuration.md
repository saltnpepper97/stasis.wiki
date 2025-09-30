Stasis uses a configuration file written in [RUNE](https://github.com/saltnpepper97/rune-cfg.git), a simple but effective configuration language designed for clarity and ease of use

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

```
@author "Dustin Pilgrim"
@description "Stasis configuration file"

app_default_timeout 300

idle:
  resume_command "systemctl resume-sessions"
  pre_suspend_command "notify-send 'System suspending in 5 seconds' && sleep 5"
  monitor_media true
  respect_idle_inhibitors true

  inhibit_apps [
    "vlc"
    "Spotify"
    "mpv"
    r".*\.exe"
    r"steam_app_.*"
    r"firefox.*"
  ]

  # Desktop-only idle actions
  lock_screen:
    timeout = 300
    command "brightnessctl set 10% && sleep 0.2 && swaylock"
  end

  suspend:
    timeout 1800
    command "systemctl suspend"
  end

  dpms:
    timeout 330
    command "niri msg action power-off-monitors"
  end

  # Laptop-only AC actions
  on_ac:

    lock_screen:
      command "brightnessctl set 20% && sleep 0.2 && swaylock"
      timeout 300
    end

    dpms:
      command "niri msg action power-off-monitors"
      timeout 300
    end

    brightness:
      command "brightnessctl set 100%"
      timeout 0
    end

    suspend:
      command "systemctl suspend"
      timeout 1800
    end

    custom:
      command "notify-send 'AC mode custom action'"
      timeout 300
    end
  end

  # Laptop-only battery actions
  on_battery:

    lock_screen:
      command "brightnessctl set 10% && sleep 0.2 && swaylock"
      timeout 300
    end

    dpms:
      command "niri msg action power-off-monitors"
      timeout 300
    end

    brightness:
      command "brightnessctl set 30%"
      timeout 0
    end

    suspend:
      command "systemctl suspend"
      timeout 1200
    end

    custom:
      command "notify-send 'Battery mode custom action'"
      timeout 300
    end
  end
end
```

## Configuration options
### Idle Block Configuration
#### Global variables
 Outside of the `idle:` block you can define custom global variables to use as repeat variables.
```rune
default_timeout 30
idle:
  ...
  lock_screen:
    timeout: default_timeout
    command: "swaylock"
  end
end
```

#### Top level variables
- `resume_command [string]` - Command to run when resuming from idle
- `pre_suspend_command [string]` - Command to run before system suspend operations
- `monitor_media [boolean]` - Automatically detect media playback to prevent idle
- `respect_idle_inhibitors [boolean]` - Honor wayland idle inhibitor protocols (Note: Firefox and Steam don't pick this up, very few apps do. In order to inhibiting Stasis during video playback the `monitor_media` option is recommended)
- `inhibit_apps [array]` - Array of application names/regex patterns to prevent idle.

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
- Use raw string syntax: `r"pattern"` for all regex patterns
- Escape special characters properly: `\.` for literal dots, `\d+` for digits
- Use `.*` for wildcard matching
- Use `^` for start-of-string and `$` for end-of-string anchors
- Test your patterns with verbose logging to ensure they match correctly

> NOTE: Stasis uses [regex](https://docs.rs/regex/latest/regex#syntax) crate for pattern matching

### Action Blocks
Each action block has two configurable parameters:

`timeout` - Time in seconds before executing a command

`command` - Command to execute when execute on timeout

#### Pre-Defined Action Blocks
> Stasis comes with a set of **pre-defined** action blocks that are reserved for those specific actions. Those acion blocks are as follows:

***Lock Screen*** (`lock_screen` or `lock-screen`)

***Suspend*** (`suspend`)

***DPMS*** (`dpms`)

***Brightness*** (`brightness`)

#### Custom Action Blocks
Don't want to use the pre-defined system or just want to further extend the usage of Stasis for other purposes? That is where ***custom action blocks*** are handy. You can define an action block as follows:

```rune
idle:
  ...
  hibernate:
    timeout 3600  # 1 hour
    command "systemctl hibernate"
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
  end
end
```

### General Notes on RUNE in Stasis
***Variable naming:*** RUNE has a loose variable naming convention when it comes to ***snake-case*** vs ***kebab-case*** `-`/`_`. Avoid mixed cases in the same name, e.g. `this_is-bad`

***Null values:*** Both `null` and `None` are accepted and treated as no value of course you could just remove the config values altogether as well.
```
idle:
  resume_command None
  pre_suspend_command null
end
```
***Empty arrays:*** are valid:
```
idle:
  inhibit_apps []
end
```