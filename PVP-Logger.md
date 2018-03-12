## General
PVP-Logger is a feature that you can enable/disable in **Eagle Factions**.

PVP-Logger prevents players from disconnecting (escaping) during a fight. ⚔️

Player who disconnects during a fight will be punished and killed. 💀

## Code snippet from the config file

```
# Here you can turn on/off PVP-Logger & change the time (seconds)
# when player will be able to disconnect after being attacked.
pvp-logger {
    active=true

    time=60
}
```

`active` = turn on/off PVP-Logger

`time` = time (in seconds) which after a player will be able to disconnect without being punished.