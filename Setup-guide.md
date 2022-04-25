Requires [gmsv_mysqloo](https://github.com/FredyH/MySQLOO).

## Shared config

Copy `gamemode/config/sh_config.example` to `gamemode/config/sh_config.lua` and change the values in there to your liking. (For TRP 3 the shared config is stored on git so there is no example copying involved)

By default the server starts off in private mode, you can whitelist yourself by adding your STEAMID to `GM.PrivateSteamIDs` as a string.

Developers (added by adding your STEAMID to `GM.Developers`) get access to some extra commands that normal superadmins don't. These differ per script and generally aren't that useful unless you know what you're doing.

## Server config

Copy `gamemode/config/sv_config.example` to `gamemode/config/sv_config.lua` and replace the info with that of your own database. The gamemode will automatically generate the necessary tables for you.