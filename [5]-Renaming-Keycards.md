As of version `4.1.0`, you can easily change the name and description of Keycads (only Keycards, other items won't work).

## Editing Config File
`"Enabled": 0` - `1 - Enabled` / `0 - Disabled`. Whether this config is enabled or not. If so, the items below will be renamed.\
`"ItemRenames": []` - array with items to be renamed.

Renamed Item:

`"ItemClassName": "evg_keycards_Blue"` - ClassName of Keycard to be changed.\
`"ItemNewName": "Cool Blue Keycard"` - New Keycard NAME. You can use translation strings too, for example `#CK_KEYCARD_TISY02_NAME`.\
`"ItemNewDescription": "Blue Keycard from Cool Keycard Door near Zelenogorsk!"` - New Keycard DESCRIPTION. You can use translation strings too, for example `#CK_KEYCARD_TISY02_DESC`.

## Default `itemsRename.json`
`itemsRename.json` is a working config that is created **automatically** if it doesn't exist. In this file you can see what a properly filled config looks like:
```json
{
    "Enabled": 0,
    "ItemRenames": [
        {
            "ItemClassName": "evg_keycards_Blue",
            "ItemNewName": "Cool Blue Keycard",
            "ItemNewDescription": "Blue Keycard from Cool Keycard Door near Zelenogorsk!"
        },
        {
            "ItemClassName": "evg_keycards_Tisy02",
            "ItemNewName": "#CK_KEYCARD_TISY02_NAME",
            "ItemNewDescription": "#CK_KEYCARD_TISY02_DESC"
        }
    ]
}
```