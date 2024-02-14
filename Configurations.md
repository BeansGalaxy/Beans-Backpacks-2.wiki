All of the mod's configuration is handled by vanilla data packs. If you need help getting started creating a data pack, read through the minecraft wiki's [Tutorials/Creating a data pack](https://minecraft.wiki/w/Tutorials/Creating_a_data_pack). Once you have your data pack created
add the folders so the structure looks like this.
```
data
└── beansbackpacks
    └── modify
        ├── blacklist_items
        ├── disable_chestplate
        └── disables_back_slot
```
For an example, check [`data/beansbackpacks/modify`](https://github.com/BeansGalaxy/Beans-Backpacks-2/tree/20.1/common/src/main/resources/data/beansbackpacks/modify). You'll find these three files, <br>

<dl>
<code>disable_chestplate</code>
<dd>
    Enables item to be worn in the Back Slot, and disables it from the Chestplate,
    <b><i>However</i></b>, items with any special attributes do not keep their 
    functionality nor support their custom models.
</dd>
<code>disables_back_slot</code>
<dd> 
    If this item is worn in the Chestplate, it disables anything from being worn
    in the Back Slot. Good for mods that add larger custom armor models.
</dd>
<code>blacklist_items</code>
<dd> 
    Any items written into this file will no longer be able to be stored in any backpack 
    inventory. This is useful to stop other mod's portable storage to be kept in backpack.
</dd>
</dl>

>If an Item is listed in both `disable_chestplate` and `disables_back_slot`, it will be removed 
from `disable_chestplate`. Useful if you no longer want the Elytra worn in the Back Slot.

These 3 text files are only a written list of items. Simply add any items, modded or vanilla, by their in-game item id. For example if I wanted Iron and Golden Chestplates to not be stored in the backpack I would write in `blacklist_items`

```
minecraft:iron_chestplate, minecraft:golden_chestplate
```