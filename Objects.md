# Item

An item is a hash table, [essentially an object](https://www.lua.org/pil/16.html) consisting of values attatched to "keys"

An item has key, values of

- **damage**: *integer* describes how much durability an item has lost, think of this value as max_durability - current_durability
- **isCraftable**: *boolean* (Specific to AE2 ME systems) if the item is a crafting result from an encoded pattern in any ME autocrafting multiblocks this is true
- **size**: *integer* number of items found in that item stack, this value may be higher than 64 if the item stack is in an ME system
- **maxSize**: *integer* maximum number of items in a stack of this item, this value may not change depending on what the item is contained in
- **label**: *String* the item label, e.g "Gold Ingot"
- **maxDamage**: *integer* the maximum durability of an item (or the maximum amount of damage an item may take before breaking)
- **hasTag**: *boolean* if the item has an NBT tag this value is true
- **name**: *String* the item name, e.g minecraft:gold_ingot

Further entries are only applicable if config file has been edited to enable them

- **id**: *integer* - the item id e.g for gold: 266. Vanilla ids will remain constant for a given version of the game, however mod items may fluctuate depending on modpack. Use at your own risk. *requires insertIdsInConverters=true*
- **oreNames**: *String* - the item group(/s) that this item belongs to e.g for white glass:"blockGlass", "blockGlassWhite" *requires insertIdsInConverters=true*

Code block below shows the Item table of stone

```lua
item = {
  label = "Stone",
  damage = 0,
  oreNames = {"stone"},
  id = 1,
  size = 1,
  hasTag = false,
  maxDamage = 0,
  maxSize = 1,
  isCraftable = false,
  name = "minecraft:stone"
}
```