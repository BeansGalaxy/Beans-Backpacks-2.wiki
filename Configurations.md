All of the mod's configuration is handled by vanilla data packs. If you need help getting started creating a data pack, read through the minecraft wiki's [Tutorials/Creating a data pack](https://minecraft.wiki/w/Tutorials/Creating_a_data_pack). 

## Item Lists

Once you have your data pack created add the folders so the structure looks like this.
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

By using `!` in front of an item, such as `!minecraft:shulker_box`, removes that item from the list and overrides all other modifications. If you would like to allow shulker boxes to be carried in backpacks add each variant of the boxes to the `blacklist_items` list.

## Adding Modded Trims

If a mod's trim's are not yet supported and you would like to add them yourself, you can simply do so by creating a resource pack and adding the texture's .png to the file path `assets/beansbackpacks/textures/trims/`. 

Note that the backpack model uses a custom texture for each trim that you will need to create. [This](https://github.com/BeansGalaxy/Beans-Backpacks-2/blob/20.1/assets/examples/Blank%20Textures/entity.png) is a template texture used to get started. Also checkout the [existing trim textures](https://github.com/BeansGalaxy/Beans-Backpacks-2/tree/20.1/common/src/main/resources/assets/beansbackpacks/textures/trims) for reference. Trim textures use specific gray values to replace with the appropriate material's colors so be sure to use the existing gray values. The `silence` trim pattern has a good range of values.