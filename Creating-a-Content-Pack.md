A content pack for Alternative Textures (AT) allows for texture variation for most placeable objects.

These content packs are compatible with other AT content packs, meaning multiple packs can modify the same object (e.g. multiple AT content packs can offer alternative textures for the [Mini-Obelisk](https://stardewvalleywiki.com/Mini-Obelisk) object).

### TL;DR Edition
1. Create a parent folder with the content pack's name.
2. Create and fill in `manifest.json` as a [content pack](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest).
3. Create a `Textures` folder, add it under the content pack's main folder.
4. Create a sub-folder under `Textures` with the name of the object

    a. The name of the folder(s) under `Textures` don't matter, but it is recommended to use the object's name for clarity.
5. Create a `texture.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/AlternativeTextures/wiki/Creating-a-Content-Pack).
6. Create a `texture.png` under the same sub-folder.

***
# Structure
An Alternative Textures content pack consists of the following structure:
```
[AT] Example Pack
├── manifest.json
│
└── Textures
    ├── Cask_Summer
    │   ├── texture.json
    │   └── texture.png
    │
    └── Sunflower
        ├── texture.json
        └── texture.json
```

If this is your first time creating a content pack, it may be useful to read the [Stardew Valley Wiki for creating a content pack](https://stardewvalleywiki.com/Modding:Content_packs).

&nbsp;
# First Steps
The first step to making your content pack is to create a top level folder with the name of your content pack. For example: `[AT] Example Pack`.

After that, you'll want to create the `manifest.json` file under that folder. Detailed instructions can be found on the [Stardew Valley Wiki](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest). Additionally, you can check out the [example manifest.json](https://github.com/Floogen/AlternativeTextures/blob/098e957e5861c4e456cdec2d57fc513a8ce41c5c/AlternativeTextures/Examples/%5BAT%5D%20Example%20Pack/manifest.json) as a reference.

For example:
```
[AT] Example Pack
└──  manifest.json
```
<br/><br/>
It is important to note that the `manifest.json` file must contain the following for it to be a content pack by Alternative Textures:
```json
"ContentPackFor": {
    "UniqueID": "PeacefulEnd.AlternativeTextures",
    "MinimumVersion": "USE.LATEST.VERSION"
}
```

**Note:** Replace `"MinimumVersion": "USE.LATEST.VERSION"` with the latest version number of Alternative Textures [found here](https://github.com/Floogen/AlternativeTextures/blob/2552e036243ffad47bde487e7b37b26c50a98086/AlternativeTextures/Properties/AssemblyInfo.cs#L35).

&nbsp;
# Creating Textures

### The folder structure
You will first need to create a `Textures` folder underneath your main content pack folder.

After creating the `Textures` folder you'll want to create a sub-folder **for every object** you want to modify, like so:
```
.
└── Textures
    ├── Poppy
    │
    ├── MiniObelisk
    │
    └── StoneChest
```

&nbsp;
## Adding texture variation
To add an alternative texture to your content pack, the framework requires a `texture.json` under each sub-folder of `Textures`.

For example: 
```
.
└── Textures
    ├── Poppy
    │   ├── texture.json
    │   └── texture.png
    │
    ├── MiniObelisk
    │   ├── texture.json
    │   └── texture.png
    │
    └── StoneChest
        ├── texture.json
        └── texture.json
```

The file `texture.json` determines what object to give alternative textures and what variations to apply.

An overview of the required properties for `texture.json`:
Property |  | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | **Required** | Name of the item, which **must match exactly** to the item's name)<br/>**For crops and saplings:** Use the seed's name (e.g. Bean Starter, Poppy Seeds, Apple Sapling) | `N/A`
`Type` | **Required** | The type of the item (e.g. `Crop` for crops, `Craftable` for chests)<br/>[See this page for more details]() | `N/A`
`TextureWidth` <sup>[1](#dimensions)</sup> | **Required** | Width of the texture in pixels<br/>**Note:** This is the width of the item's vanilla texture, which may not match to `texture.png`'s width | `N/A`
`TextureHeight` <sup>[1](#dimensions)</sup> | **Required** | Height of the texture in pixels<br/>**Note:** This is the height of the item's vanilla texture, which may not match to `texture.png`'s height | `N/A`
`Variations` | **Required** | The number of variations within `textures.png` (i.e. rows of variations)<br/>Required if not using `ManualVariations` | 
`ManualVariations` | **Optional** | Overrides `Variations`<br/>[See this page for more details]()  | `N/A`

1. <a name="dimensions">`TextureWidth` and `TextureHeight` require the dimensions of the _item being replaced_, which may not exactly match the width of height of `texture.png`.</a><br/>
    a. Sunflowers would have a `TextureWidth` of 96 and a `TextureHeight` of 32.<br/>
    b. Mini-Obelisks would have a `TextureWidth` of 16 and a `TextureHeight` of 32.<br/>
    c. Apple Sapling would have a `TextureWidth` of 432 and a `TextureHeight` of 80.<br/>

### Basic example
This is a simple `texture.json`, which adds a two texture variations for the Sunflower object.

```jsonc
{
  "ItemName": "Sunflower Seeds",
  "Type": "Crop",
  "TextureWidth": 96,
  "TextureHeight": 32,
  "Variations": 2
}
```

The corresponding `texture.png`

![](https://github.com/Floogen/AlternativeTextures/blob/development/AlternativeTextures/Examples/%5BAT%5D%20Example%20Pack/Textures/Sunflower/texture.png)

**Note:** You can see `Variations` was given the value of 2. This value reflects the amount of rows within `texture.png`, which is divided by the given value in `TextureHeight`.