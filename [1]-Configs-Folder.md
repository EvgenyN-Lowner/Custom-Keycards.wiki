`CustomKeycards` folder with all mod configs will be created **AUTOMATICALLY** after the **FIRST** start of the server with the mod installed. Your folder will be located at the path:

`"profiles folder"/CustomKeycards` and will look like this:

![folderAll](https://i.imgur.com/jaTows8.png)

## Logs Folder
The logs folder is named `0_Logs` to always be at the very top. In it you can find `.log` files, which will contain useful information such as:
* Server startup log with timestamp
* Log about opening Keycard Door / Keycard Building's Door in location by player (Nickname + SteamID64)
* Log about automatic Keycard Door / Keycard Building's Door closing
* Log about unlocking Loot Crate by player (Nickname + SteamID64)

## Locations Folder
`Locations` folder contains `.json` files of the locations, which consist of `Keycards Doors`. If folder is empty, the default config `0_DefaultLocation.json` with Keycard Door example will be **automatically** created at server startup.

More information about Keycard Doors here: [[2] Creating new Keycard Door](https://github.com/EvgenyN-Lowner/Custom-Keycards/wiki/%5B2%5D-Creating-new-Keycard-Door)

## LootTables Folder
`LootTables` folder contains `.json` configs with presets of loot to spawn in crates bound to Keycard Doors. If folder is empty, the default config `0_DefaultLootTable.json` with Loot Preset example will be **automatically** created at server startup.

More information about LootTables here: [[4] Creating new Loot Table](https://github.com/EvgenyN-Lowner/Custom-Keycards/wiki/%5B4%5D-Creating-new-Loot-Table)

## Static_Locations Folder
`Static_Locations` folder contains `.json` configs with locations consisting of Keycard Buildings. If folder is empty, the default config `0_DefaultStaticLocation.json` with Keycard Building example will be **automatically** created at server startup.

More information about Keycard Buildings here: [[3] Adding Building to Keycard System](https://github.com/EvgenyN-Lowner/Custom-Keycards/wiki/%5B3%5D-Adding-Building-to-Keycard-System)

## itemsRename.json Config
`itemsRename.json` is config file where you can set new names and descriptions for Keycards. If the file doesn't exist, the default `itemsRename.json` with 2 rename examples will be **automatically** created at server startup.

More information about Renaming Keycards here: [[5] Renaming Keycards](https://github.com/EvgenyN-Lowner/Custom-Keycards/wiki/%5B5%5D-Renaming-Keycards)