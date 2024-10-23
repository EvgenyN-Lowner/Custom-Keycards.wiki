## .json Files
You can create an infinite number of `.json` files with different names in the `LootTables` folder. All these files will be loaded on server startup (you can check this by looking in your server script.log and finding this line there `SCRIPT : [INFO] [Custom Keycards] Successfully loaded XX lootTable(s).`)

## Creating Loot Table in game
To simplify the creation of Loot Tables, the `EVG_LootCrateHelper` crate has been added to the mod. To create Loot Table, put the items you want (with attachments and cargo) into this crate, then pick up the `EVG_CustomKeycardsHelper`. You will be given the action to create a Loot Table, once used, the Loot Table will be **automatically generated** and copied to your `clipboard`.

Video of creating new Loot Table using EVG_LootCrateHelper and EVG_CustomKeycardsHelper.

## Editing Config File
`"LootTable": []` - this array contains the items of this preset, separated by commas.

Loot Table Item:

`"SpawnChance": 65.0` - The chance of this item being spawned. Percentage from 0 to 100.\
`"VariantsClassNames": []` - The ClassName(s) of the item(s) that should spawn. You can add several ClassNames, for example several colours(variants) of the same weapon.\
`"MinAmount": 1" - Minimum AMOUNT of item to spawn.\
`"MaxAmount": 2" - Maximum AMOUNT of item to spawn.\
`"MinQuantity": 0.0" - Minimum QUANTITY of item to spawn. Item quantity works differently depending on the type of item. If it is `WEAPON`, then this value will fill the bolt first and then the internal magazine, for example if quantity is equal to 1, then a cartridge will be pushed in the bolt of the weapon, and if quantity is equal to 5 and the weapon is an SKS, then 1 cartridge will be pushed in the bolt and the other 4 in the internal magazine. If it is `MAGAZINE`, then quantity will be equal to the number of rounds in the magazine. In all other cases Quantity will be equal to the real Quantity of the item, for example if quantity will be equal to 500 and the item is a water bottle, it will be half full because max quantity of vanilla bottle is 1000 in its config.cpp. You can also set the quantity value to -1, then the item will be assigned its max quantity.\
`"MaxQuantity": 1.0" - Maximum QUANTITY of item to spawn.\
`"MinHealth": 1" - Minimum HEALTH of item to spawn. Percentage from 0 to 100.\
`"MaxHealth": 1" - Maximum HEALTH of item to spawn. Percentage from 0 to 100.\
`"Attachments": []" and  `"Cargo": []" - there's polymorphism involved. The same `Loot Table Item`(s) will be used here as the one you just modified, for easier understanding, see how it is done in the default `0_DefaultLootTable.json`

## Default `0_DefaultLootTable.json`
`0_DefaultLootTable.json` is a working config that is created **automatically** if the `LootTables` folder is empty. In this file you can see what a properly filled config looks like (there is only one building with one door in this config, you can add more):
```json
{
    "LootTable": [
        {
            "SpawnChance": 65.0,
            "VariantsClassNames": [
                "M4A1",
                "M4A1_Green",
                "M16A2"
            ],
            "MinAmount": 1,
            "MaxAmount": 2,
            "MinQuantity": 0.0,
            "MaxQuantity": 1.0,
            "MinHealth": 25.0,
            "MaxHealth": 75.0,
            "Attachments": [
                {
                    "SpawnChance": 75.0,
                    "VariantsClassNames": [
                        "Mag_STANAG_30Rnd",
                        "Mag_STANAGCoupled_30Rnd",
                        "Mag_STANAG_60Rnd",
                        "Mag_CMAG_30Rnd"
                    ],
                    "MinAmount": 1,
                    "MaxAmount": 1,
                    "MinQuantity": 5.0,
                    "MaxQuantity": 30.0,
                    "MinHealth": 100.0,
                    "MaxHealth": 100.0,
                    "Attachments": [],
                    "Cargo": []
                },
                {
                    "SpawnChance": 25.0,
                    "VariantsClassNames": [
                        "ReflexOptic"
                    ],
                    "MinAmount": 1,
                    "MaxAmount": 1,
                    "MinQuantity": -1.0,
                    "MaxQuantity": -1.0,
                    "MinHealth": 100.0,
                    "MaxHealth": 100.0,
                    "Attachments": [
                        {
                            "SpawnChance": 100.0,
                            "VariantsClassNames": [
                                "Battery9V"
                            ],
                            "MinAmount": 1,
                            "MaxAmount": 1,
                            "MinQuantity": 100.0,
                            "MaxQuantity": 100.0,
                            "MinHealth": 100.0,
                            "MaxHealth": 100.0,
                            "Attachments": [],
                            "Cargo": []
                        }
                    ],
                    "Cargo": []
                }
            ],
            "Cargo": []
        },
        {
            "SpawnChance": 90.0,
            "VariantsClassNames": [
                "WaterBottle",
                "Vodka"
            ],
            "MinAmount": 1,
            "MaxAmount": 3,
            "MinQuantity": 100.0,
            "MaxQuantity": 1000.0,
            "MinHealth": 50.0,
            "MaxHealth": 100.0,
            "Attachments": [],
            "Cargo": []
        },
        {
            "SpawnChance": 100.0,
            "VariantsClassNames": [
                "NailBox"
            ],
            "MinAmount": 0,
            "MaxAmount": 2,
            "MinQuantity": -1.0,
            "MaxQuantity": -1.0,
            "MinHealth": 100.0,
            "MaxHealth": 100.0,
            "Attachments": [],
            "Cargo": []
        }
    ]
}
```