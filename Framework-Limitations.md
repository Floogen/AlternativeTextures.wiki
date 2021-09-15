Some objects aren't currently supported by the framework due to needing special logic to handle the texture replacement.

These objects **_may eventually_** become supported.

&nbsp;
### Currently Unsupported
* ~~Purchasable Furniture~~ - Supported in v2.1.0+
* [Recoloring](https://stardewvalleywiki.com/Chest#Coloring) of Chests & Stone Chests
* Animated [Producer Framework Mod](https://www.nexusmods.com/stardewvalley/mods/4970) Machines
* [Bigger Craftables](https://www.nexusmods.com/stardewvalley/mods/7530)
* [Content Patcher Animations](https://www.nexusmods.com/stardewvalley/mods/3853)
* ~~[Crafted Paths](https://stardewvalleywiki.com/Crafting#Decor)~~ - Supported in v1.1.0+
* [Woodchipper](https://stardewvalleywiki.com/Wood_Chipper)


### Texture Height Restriction (AT v4.0.0+)
Texture files must be under 16384 pixels in height, due to native restrictions. This height limit applies only to the singular `texture.png` file.

Split textures, such as `texture_0.png`, `texture_1.png` and so forth, do not have this limitation. This means you can bypass the height limitation of 16384 pixels by using split textures opposed to a singular `texture.png`.