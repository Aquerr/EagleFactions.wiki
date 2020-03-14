## Dynmap Integration

Eagle Factions provides support for [Dynmap](https://github.com/webbukkit/dynmap).

You can **enable/disable** it inside config file.

When this integration is **enabled**, Eagle Factions will try to connect to Dynmap mod/plugin and will display **factions' territories in dynamic map**.

Some additional information about the faction can be viewed after **clicking** the territory in the map. By default, faction's leader and information about faction memebrs is showed in the information window.  

Here is the config part for Dynmap:
```
#######################################################
#                                                     #
#                  Dynmap Integration                 #
#                                                     #
#######################################################

dynmap {
    # Enables Dynmap Integration
    enabled=false

    ### Customization (you can pick the colors on HEX color pciker)
    # Color of faction that isn't Safe or War zone
    faction-color=0x00FF00

    # Color of SafeZone faction
    safezone-color=0x800080

    # Color of WarZone faction
    warzone-color=0xFF0000

    # Icon of the faction home marker. Full icon list is located at
    # https://github.com/webbukkit/DynmapCore/blob/master/src/main/java/org/dynmap/markers/impl/MarkerAPIImpl.java#L65-L74
    faction-home-marker="greenflag"

    ### Factions privacy (Information showed in faction description showed in an infowindow)

    # Shows the faction's leader
    show-faction-leader=true

    # Shows info about faction members
    members-info=true
}
```