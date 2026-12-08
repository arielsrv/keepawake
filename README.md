# keepawake

Keeps a Mac awake and the session active while it runs.

- Holds a `caffeinate -dims` assertion: no display, idle, disk or system sleep.
- Moves the mouse one pixel right and back every 30 seconds with
  [cliclick](https://github.com/BlueM/cliclick), so the screen does not lock
  and chat apps do not mark you as away.

Stop it with `Ctrl+C`; the Mac goes back to its normal sleep settings.

## Install

```sh
brew install arielsrv/tap/keepawake
```

This also installs `cliclick`. The first time it runs, macOS asks to give your
terminal Accessibility permission (System Settings → Privacy & Security →
Accessibility), which `cliclick` needs to move the mouse.

## Usage

```sh
keepawake          # move the mouse every 30 s
keepawake -i 60    # every 60 s
keepawake -h       # help
keepawake -v       # version
```

## License

MIT
