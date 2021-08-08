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