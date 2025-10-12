## Common Issues
### Stasis not detecting apps:
- Ensure your compositor is supported (see [Supported Compositors](https://github.com/saltnpepper97/stasis#Compositor-Support))
- Check that the app names in `inhibit_apps` match the actual application names
- Use `stasis -v` or look in `~/.cache/stasis/stasis.log` for detailed logs on detected apps

### Regex patterns not matching:
- Ensure you're using raw string syntax: `r"pattern"`
- Test patterns with verbose logging to see what apps are detected
- Remember that River uses process-based detection (fallback) which may have different app names

### Service not starting:
- Verify the `ExecStart` path in your systemd service file
- Check service logs: `journalctl --user -u stasis.service`

### Configuration not reloading:
- Use `stasis reload` to send reload signal to running daemon
- Check configuration syntax if reload fails

### Configuration errors:
- Validate your RUNE syntax (see [RUNE notes](https://github.com/saltnpepper97/stasis/wiki/Configuration#general-notes-on-rune-in-stasis))
- Verify you're using the correct built-in action block names (they are fixed as of v0.1.2)
- Check the manual: `man 5 stasis`
- Use verbose logging to identify configuration issues

### Brightness not correctly resetting:
- Check the logs `cat ~/.cache/stasis/stasis.log` if you see something saying a warning about setting brightness you most likely need to add yourself to the `video` group

```sh
sudo gpasswd -a <user> video
```

### Input timer increasing randomly
- if you notice the idle timer counting up even while using your mouse or keyboard, ensure your user is in the `input` group:
```sh
sudo gpasswd -a <user> input
```

> Your problem not listed here and you tried everything? Open a [bug report](https://github.com/saltnpepper97/stasis/issues/new)