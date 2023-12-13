# Freezing a player in place
On some places, especially on authentication servers, you may want to freeze players in place. This can be achieved through changing certain settings in the config.toml file.

The affected lines will be listed here. Please note that you **cannot** simply copy and paste the contents as your configuration may have other values inbetween.
```
[player]
gamemode = "CREATIVE"
# This will remove the player's hotbar.
tablistGamemode = "SPECTATOR"
# Disallow the ability to toggle their flight mode
allowFly = false
# And force them to spawn with fly-mode enabled.
autoFly = true
# Change the speed to 0 so they cannot move
flySpeed = 0.0
# Hide coordinates
hideDebugInfo = true
```

In theory, the player should now be able to rotate but not move at all.
Please note that some client modifications may change the flight speed and thus break this limitation.