Linux and Steam Deck users may need to adjust launch options for mods to work correctly, as Wine and Proton do not always load `dinput8.dll` or `winmm.dll` automatically. Some games may load one of them on their own, but it is recommended to explicitly set one using the overrides below.

## Steam Launch Options
### Using dinput8.dll
```sh
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

### Using winmm.dll
```sh
WINEDLLOVERRIDES="winmm=n,b" %command%
```

### Non-Steam Launchers
Each launcher handles environment variables differently. Refer to the documentation for the launcher you are using.

Useful resources:
* [Heroic Games Launcher](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher/discussions/2057)
* [Lutris](https://www.reddit.com/r/linux_gaming/comments/166krjb/how_to_add_winedlloverrides_in_lutris/)

## Additional Information
> [!IMPORTANT]
> When using Steam, the `WINEDLLOVERRIDES` variable must be included and must appear before `%command%` or mods may not load.

### Using other options
You can include additional tools in your Steam launch options. Example with mangohud:
```sh
WINEDLLOVERRIDES="winmm=n,b" mangohud %command%
```

### Checking other configurations
You can see common launch options used by other players on [ProtonDB](https://www.protondb.com/). Make sure you understand each part of a launch option before using it, as using random settings can cause performance or stability issues.