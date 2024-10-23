## Difference from versions prior to Update 4.1.0
If you have used Custom Keycards before, you will remember that in the `CustomKeycards` folder there was only one `config.json` in which you had all Keycard Doors of your server. As of version `4.1.0`, the regular Keycards Doors can be divided into locations. You can create an infinite number of `.json` files in the `Locations` folder and put different Keycard Doors in each file. This is done to make it easier to customise your Keycard Doors as you can now split them into locations, for example you can make files `Bolota.json`, `NWAF.json` and `Tisy.json` so you have 3 configs and they all will spawn at server startup.

**If you upgraded to the new version `4.1.0` and you already had an old `config.json` configured, the mod will automatically convert it to the new location file `0_ConvertedConfig.json`, and rename the old `config.json` to `config.old` on server statup.**

## .json Files
You can create an infinite number of `.json` files with different names in the `Locations` folder. All these files will be loaded on server startup (you can check this by looking in your server script.log and finding this line there `SCRIPT : [INFO] [Custom Keycards] Successfully loaded XX location(s).`)

## Editing Config File
`"LocationName": "Your Location Name"` - is initially created just for you, you can put any text you want here. This text will be used in the logs.\
`"KeycardDoors" : []"` - this array should contain your Keycard Doors. There can be an infinite number of them, separated by a comma.

Let's look at the `Keycard Door` itself separately:

`"ClassName": "evg_simpleDoor1"` - Here you must enter the ClassName of Keycard Door. All ClassNames can be found in the `.INFO` folder in the `@Custom Keycards` mod folder.\
`"Position": []` - XYZ position of this door.\
`"Orientation": []` - XYZ orientation of this door.\
`"Scale": 1.0` - Scale of this door.\
`"AutoCloseTime": 60.0` - Time (in seconds) until the door closes automatically. If the value is `0`, the door will not close until server restart.\
`"ItemsToOpen": []` - ClassName(s) of the item(s) that will open this door. You can use any item(s), even a can of beans.\
`"DamageToItem": 30.0` - Damage to the item after it opens this door. This value is **NOT** a percentage.\
`"OpenSound": 1` - `1 - Enabled` / `0 - Disabled`. Whether the opening sound of this door will be played.\
`"ErrorSound": 1` - `1 - Enabled` / `0 - Disabled`. Whether the error sound of this door will be played.\
`"CloseSound": 1` - `1 - Enabled` / `0 - Disabled`. Whether the close sound of this door will be played.\
`"AlarmSound": 0` - `1 - Enabled` / `0 - Disabled`. Whether the alarm sound of this door will be played.\
`"AlarmSoundSetName": "CK_KeycardAlarm_SoundSet"` - The name of the sound to be played as alarm.\
`"AlarmPositions": []` - XYZ position to play the alarm sound. There can be several of these positions. If the position is equal to zero vector (`0, 0, 0`), the sound will be played on the door itself.\
`"Notification": 0` - `1 - Enabled` / `0 - Disabled`. Will this door send notification of it been openned to all players.\
`"NotificationLocationName": "Zelenogorsk"` - Location name that will be used in notification.\
`"NotificationText": "Keycard Room was unlocked at %1"` - Notification text. `%1` will be replaced by `"NotificationLocationName"`, you can also remove `%1` from text.\
`"NotificationTime": 15` - Time (in seconds) that notification will be shown to players.\
`"LootCrates": []` - Loot Crates settings. More details [below](https://github.com/EvgenyN-Lowner/Custom-Keycards/wiki/%5B2%5D-Creating-new-Keycard-Door#loot-crates).

## Loot Crates
With the `4.1.0` update, Loot Crates have been added to the mod. They are linked to specific Keycard Doors and have different settings. Each Keycard Door can have multiple Loot Crates separated by a comma.

`"ClassName": "evg_MediumCrate_01"` - Here you must enter the ClassName of Loot Crate. All ClassNames can be found in the `.INFO` folder in the `@Custom Keycards` mod folder.\
`"Position": []` - XYZ position of this Loot Crate.\
`"Orientation": []` - XYZ orientation of this Loot Crate.\
`"SpawnChance": 25.0` - The chance of this Loot Crate to spawn. Percentage, from 0 to 100.\
`"SpawnType": 0` - There are 3 `SpawnType` for Loot Crates. `0` Spawns Loot Crate at server start. `1` Spawns Loot Crate after opening Keycard Door and despawn this Loot Crate after closing Keycard Door. `2` Spawns Loot Crate after opening Keycard Door, but without despawn.\
`"UnlockTime": 5` - Time to `Unlock` Loot Crate. If the value is `0`, the Loot Crate will be `Unlocked`.\
`"ItemsToOpen": []` - ClassName(s) of item(s) that can be used to `Unlock` the Loot Crate.\
`"DamageToItem": 25.0` - Damage to the item used to `Unlock` this Loot Crate. This value is **NOT** a percentage.\
`"LootTableNames": []` - Name of the file(s) (without `.json`) with the loot preset(s). These file(s) must be located in the `LootTables` folder. You can use multiple files, one random will be selected when the loot is spawned.

## Default `0_DefaultLocation.json`
`0_DefaultLocation.json` is a working config that is created **automatically** if the `Locations` folder is empty. In this file you can see what a properly filled config looks like (there is only one door in this config, you can add more):
```json
{
    "LocationName": "Zelenogorsk Location Config",
    "KeycardDoors": [
        {
            "ClassName": "evg_simpleDoor1",
            "Position": [
                1234.5670166015626,
                1234.5670166015626,
                1234.5670166015626
            ],
            "Orientation": [
                0.0,
                0.0,
                0.0
            ],
            "Scale": 1.0,
            "AutoCloseTime": 60.0,
            "ItemsToOpen": [
                "evg_keycards_Tisy01",
                "evg_keycards_Red"
            ],
            "DamageToItem": 30.0,
            "OpenSound": 1,
            "ErrorSound": 1,
            "CloseSound": 1,
            "AlarmSound": 0,
            "AlarmSoundSetName": "CK_KeycardAlarm_SoundSet",
            "AlarmPositions": [
                [
                    0.0,
                    0.0,
                    0.0
                ]
            ],
            "Notification": 0,
            "NotificationLocationName": "Zelenogorsk",
            "NotificationText": "Keycard Room was unlocked at %1",
            "NotificationTime": 15,
            "LootCrates": [
                {
                    "ClassName": "evg_MediumCrate_01",
                    "Position": [
                        1234.5670166015626,
                        1234.5670166015626,
                        1234.5670166015626
                    ],
                    "Orientation": [
                        0.0,
                        0.0,
                        0.0
                    ],
                    "SpawnChance": 25.0,
                    "SpawnType": 0,
                    "UnlockTime": 5,
                    "ItemsToOpen": [
                        "Lockpick"
                    ],
                    "DamageToItem": 25.0,
                    "LootTableNames": [
                        "0_DefaultLootTable"
                    ]
                }
            ]
        }
    ]
}
```