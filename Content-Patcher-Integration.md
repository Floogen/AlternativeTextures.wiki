[Content Patcher](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md#what-is-content-patcher) is a powerful tool which allows you to edit game / custom assets based on [various conditions](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-tokens-guide.md#conditions).

Alternative Textures integrates with Content Patcher by creating [dynamic tokens](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/extensibility.md#add-a-token) via Content Patcher's API. Through these tokens, you can modify a Alternative Texture's `texture.png` and the changes will be applied while the game is running (according the content pack's [Update field](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md#common-fields). This allows you to do things such as changing the texture based on the current time or change its color based on the weather.

**Note:** Using Content Patcher along with Alternative Textures requires a fair bit of understanding of both mods and this part of the Wiki assumes you are familiar with them. If you are not, please read over the [Creating a Content Pack](https://github.com/Floogen/AlternativeTextures/wiki/Creating-a-Content-Pack) and Content Patcher's [Author Guide](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md) before proceeding.

## Important - Enabling Texture For Tracking
To enable your `texture.png` to be editable by Content Patcher, you must ensure that the `texture.json` has the `EnableContentPatcherCheck` set to `true`.

See the below example:
```jsonc
{
  "ItemName": "Mini-Obelisk",
  "Type": "Craftable",
  "Seasons": [ "Summer", "Fall" ],
  "EnableContentPatcherCheck": true,
  "Keywords": [ "Test" ],
  "TextureWidth": 16,
  "TextureHeight": 32,
  "Variations": 28
}
```

Failing to set `EnableContentPatcherCheck` to `true` will result in Content Patcher's changes not being detected by Alternative Textures.

**Note:** Only enable `EnableContentPatcherCheck` for textures you are using Content Patcher on. Enabling on all `texture.json` **is not recommended**, as it has adverse effects on the loading time while changing locations in-game.

## Using Content Patcher
To utilize Content Patcher, you'll need to first make a content pack for Content Patcher with a required dependency on Alternative Textures.

An example `manifest.json` for a Content Patcher content pack:
```jsonc
{
  "Name": "Example Content Patcher Test For Alternative Textures",
  "Author": "ExampleAuthor",
  "Version": "1.0.0",
  "Description": "Tests for using Content Patcher to modify Alternative Textures packs.",
  "UniqueID": "ExampleAuthor.ContentPatcherForAlternativeTextures",
  "UpdateKeys": [ "Nexus:???" ],
  "ContentPackFor": {
    "UniqueID": "Pathoschild.ContentPatcher"
  },
  "Dependencies": [
     {
        "UniqueID": "PeacefulEnd.AlternativeTextures",
        "IsRequired": true,
     }
  ]
}
```

### Making Texture Changes
To start making changes to the `texture.png`, you'll need to create a `content.json` file. This file is utilized by Content Patcher to detect which changes the content pack wants to make.

Example of a `content.json` which replaces the first variation in `textures.png` with a texture from `test_replacement.png`:
```jsonc
{
  "Format": "1.22.0",
  "DynamicTokens": [
    {
      "Name": "RandomY",
      "Value": "0"
    },
    {
      "Name": "RandomY",
      "Value": "32",
      "When": {
        "Query: {{Random: true, false |key={{Time}} }} = true": true
      }
    }
  ],
  "Changes": [
    {
      "LogName": "Test AT Modification",
      "Action": "EditImage",
      "Target": "{{PeacefulEnd.AlternativeTextures/Textures:ExampleAuthor.ExampleAlternativeTexturesPack.Mini-Obelisk_Summer}}",
      "FromFile": "assets/test_replacement.png",
      "FromArea": {
        "X": "0",
        "Y": "{{RandomY}}",
        "Width": "16",
        "Height": "32"
      },
      "ToArea": {
        "X": "0",
        "Y": "0",
        "Width": "16",
        "Height": "32"
      },
      "Update": "OnLocationChange"
    }
  ]
}
```

### The Alternative Textures Token
Notice the `"Target"` property is set to: `{{PeacefulEnd.AlternativeTextures/Textures:ExampleAuthor.ExampleAlternativeTexturesPack.Mini-Obelisk_Summer}}`

This is the dynamic token created by the framework to enable Content Patcher to target a `texture.png`. In this particular example, the Alternative Textures token is targeting the `ExampleAuthor.ExampleAlternativeTexturesPack.Mini-Obelisk` summer texture (from the [example pack](https://github.com/Floogen/AlternativeTextures/tree/development/AlternativeTextures/Examples/%5BAT%5D%20Example%20Pack/Textures/MiniObelisk)).

The token's structure is as follows:
`{{PeacefulEnd.AlternativeTextures/Textures:ALTERNATIVE_TEXTURES_MANIFEST_UNIQUE_ID.ItemName_Season}}`

**Note:** The input value `ALTERNATIVE_TEXTURES_MANIFEST_UNIQUE_ID.ItemName_Season` should be the manifest unique ID of the Alternative Textures content pack, _not_ the Content Patcher manifest.

## Modifying Alternative Texture's Tool Sprites
The frameworks tools are also available to be edited, should you want to utilize a Content Patcher pack to modify them.

The token's structure for AT's tools is slightly different:
`{{PeacefulEnd.AlternativeTextures/Tools:TOOL_NAME}}`

`TOOL_NAME` must be one of the following values:
* PaintBucket
* PaintBrush_Empty
* PaintBrush_Filled
* Scissors

Example of a `content.json` which replaces the Paint Bucket sprite with a texture from `alt_paint_bucket.png`:
```jsonc
{
  "Format": "1.22.0",
  "Changes": [
    {
      "LogName": "Test AT Tool Modification",
      "Action": "EditImage",
      "Target": "{{PeacefulEnd.AlternativeTextures/Tools:PaintBucket}}",
      "FromFile": "assets/alt_paint_bucket.png",
      "FromArea": {
        "X": "0",
        "Y": "0",
        "Width": "16",
        "Height": "16"
      },
      "ToArea": {
        "X": "0",
        "Y": "0",
        "Width": "16",
        "Height": "16"
      },
      "Update": "OnDayStart"
    }
  ]
}
```

## Caveats
When using Content Patcher to make changes with Alternative Textures, there are a few things to keep in mind.

#### Update rates
The framework will sync changes immediately with Content Patcher when using `OnDayStart` or `OnLocationChange` for the `Update` field.

The `OnTimeChange` **is not supported** for the `Update` field.

### Texture size limitation
You can only use Content Patcher against textures that are smaller than 16384 pixels in height. This includes the total height of split textures, such as `texture_0.png`, `texture_1.png` and so forth.