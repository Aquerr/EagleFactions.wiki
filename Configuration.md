## Configuration

Main config file will be generated after server start. Ths file contains all configs which are used by EagleFactions. You can change this as you need.

**NOTE: If future updates will add more config nodes to this file, then you will need to delete this file and regenerate it!**

	# Contains all Eagle Factions related settings.
	eaglefactions {
		chat {
			# Should faction name or tag be displayed in chat when someone is writing? Default: tag (Available Options: tag, name, none)
			factionprefix=tag
			# Should faction rank (leader, officer) be displayed in chat when someone is writing? Default: true
			factionrank=true
		}
		friendlyfire {
			# Allows/denies friendly fire between alliances. Default: false
			alliance=false
		}
		gameplay {
			# How much time in seconds takes destroying a claim. Default: 10
			attacktime=10
			# Blocks entering faction's lands that players are offline. Default: true
			blockEnteringFactions=true
			# Block entering to the SafeZone from the WarZone. Default: false
			blockSafeZoneWhileInWarZone=false
			# Require claims to be connected? Default: true
			connectedClaims=true
			# Faction creation node. You can choose if faction should be created by items or for free.
			factioncreation {
				# Allows/denies using items/blocks to create a faction. Default: false
				createbyitems=false
				# A list of items/blocks that will be taken from the player after creating a faction.
				# There is a simple list of items below which you can edit by yourself. Current list contains: 35 orange wool, 20 wooden planks, 4 iron ingots.
				# Write every item/block in format 35:1|42 where 35:1 is an item/block id and 42 is an amount.
				items=[
					"minecraft:wool:1|35",
					"minecraft:planks|20",
					"minecraft:iron_ingot|4"
				]
			}
		}
		name {
			# This determines the maximum amount of characters a Factions's name can be. Default: 30
			maxlength=30
			# This determines the minimum amount of characters a Factions's name can be. Default: 3
			minlength=3
		}
		playerlimit {
			# Player limit in the faction. Default: 15
			limit=15
			# Turns on/off player limit in factions. Default: false
			playerlimit=false
		}
		power {
			# How much power will be removed on player death. Default: 2.0
			decrement=2.0
			# How much power will be restored for player after 1 minute of playing. (0.04 per minute = 1,2 per hour.) Default: 0.04
			increment=0.04
			# Player kill award. Default: 2.0
			killaward=2.0
			# Maximum amount of power a player can have. Default: 10.0
			maxpower=10.0
			# Punishment after killing a teammate. Default: 1.0
			punishment=1.0
			# Starting amount of power. Default: 5.0
			startpower=5.0
		}
		spawn {
			# Allows/denies mob spawning on factions lands. Default: false
			mobs=false
		}
		tag {
			# This determines the minimum amount of characters a Factions's tag can be. Default: 5
			maxlength=5
			# This determines the minimum amount of characters a Factions's tag can be. Default: 2
			minlength=2
		}
	}


**Next page: [Power System](https://github.com/Aquerr/EagleFactions/wiki/Power-System)**