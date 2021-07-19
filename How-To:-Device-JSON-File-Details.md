The JSON file is what allows DM to find devices without having to edit DM, and it also defines what various devices can do and how it can do them. In the How-To for adding new furniture it describes how to make a simple one pose device, but with this JSON and some creativity it can do a bit more.

> Note: all references to FORMID in the JSON must be in "ID|ESP" format.

## Overview
```json
{
	"Device": {
		"ID": STRING,
		"Activator": FORMID(ACTI),
		"Ghost": FORMID(STAT),
		"Inventory": FORMID(MISC),
		"ActorCount": INT,
		"GrabOffset": INT|FLOAT,
		"RandomSlotOnLoad": BOOL,
		"Objects": [
			{
				"Form": FORMID(*),
				"Name": STRING,
				"Pos": [ FLOAT, FLOAT, FLOAT ]
			},
			...
		],
		"Actors": [
			{
				"Name": STRING,
				"Package": FORMID(PACK),
				"HeadTracking": BOOL,
				"Moan": BOOL,
				"Pos": [ FLOAT, FLOAT, FLOAT ],
				"Objects": [
					{
						"Form": FORMID(*),
						"Name": STRING,
						"Pos": [ FLOAT, FLOAT, FLOAT ]
					},
					...
				],
				"Equips": [
					{ "Form": FORMID(ARMO) }
				],
				"Interactions": [
					{
						"Name": STRING,
						"Package": FORMID(PACK),
						"Reaction": FORMID(PACK)
					},
					...
				],
				"Races": [
					FORMID(RACE),
					...
				]
			},
			...
		]
	}
}
```

## Example: Basic Bitch Device - 1 Actor, 1 Pose

```json
{
	"Device": {
		"ID": "DSE-DollStand01",
		"Activator": "0x00182A|dse-display-model.esp",
		"Ghost": "0x001D91|dse-display-model.esp",
		"Inventory": "0x002DC7|dse-display-model.esp",
		"GrabOffset": 64.0,
		"Actors": [
			{
				"Name": "Doll On Display",
				"Package": "0x001D93|dse-display-model.esp",
			}
		]
	}
}
```