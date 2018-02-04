## Configuration

Main config file will be generated after server start. Ths file contains all configs which are used by **Eagle Factions**. You can change this as you need.

**NOTE: If future updates will add more config nodes to this file, you will need to delete this file and regenerate it!**

	# Contains all Eagle Factions related settings.
	eaglefactions {
		chat {
			# Should faction name or tag be displayed in chat when someone is writing? Default: tag (Available Options: tag, name, none)
			factionprefix=tag
			# Should faction rank (leader, officer) be displayed in chat when someone is writing? Default: true
			factionrank=true
		}
		claims {
			# Here you can find all options for claiming by using items.
			"Claiming_By_Items" {
				# A list of items/blocks that will be taken from the player after creating a faction.
				# There is a simple list of items below which you can edit by yourself. Current list contains: 35 orange wool, 20 wooden planks, 4 iron ingots.
				# Write every item/block in format 35:1|42 where 35:1 is an item/block id and 42 is an amount.
				Items=[
					"minecraft:wool:1|35",
					"minecraft:planks|20",
					"minecraft:iron_ingot|4"
				]
				# Allows/denies using items/blocks to claim a territory. Default: false
				"Turned_On"=false
			}
			# How much time in seconds should claiming take? (Delayed_Claim must be set to true for this to work) Default: 10
			"Claiming_Time"=10
			# Should it take some time to claim a territory? Default: false
			"Delayed_Claim"=false
		}
		friendlyfire {
			# Allows/denies friendly fire between alliances. Default: false
			alliance=false
		}
		gameplay {
			# Should attacking other factions (using /f attack command) be able only at night? Default: false
			attackOnlyAtNight=false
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
				createbyitems=true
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
		home {
			"Block_Home_After_Death_In_Own_Faction" {
				# How much time in seconds should player be blocked before using Home Command? Default: 60
				Time=60
				# Block using of /home command after being killed in own faction territory? Default: false
				"Turned_On"=false
			}
			# Should players be able to teleport to faction's home while being in other world? Default: false
			teleportBetweenWorlds=false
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
			# Should player spawn at faction's home after death? Default: false
			spawnAtHomeAfterDeath=false
		}
		tag {
			# This determines the minimum amount of characters a Factions's tag can be. Default: 5
			maxlength=5
			# This determines the minimum amount of characters a Factions's tag can be. Default: 2
			minlength=2
		}
	}

**Next page: [Power System](https://github.com/Aquerr/EagleFactions/wiki/Power-System)**