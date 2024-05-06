# `beansbackpacks-common.json5`

## Maximum Stacks
Edit the maximum stacks of each backpack-like container. Note that there isn't a field for **Iron, Gold, or Netherite** since Gold and Netherite Backpacks are both variants of the Iron Backpack & data driven through data-packs. Changing `metal_max_stacks` will alter the size of ***all*** metal backpacks if they are not defined in their data ae. Gold Backpacks. As of 0.27-v2 there is no way to alter the size of Netherite Backpacks. (Coming Soon)

|  name  |  value range  |  default |
|-------|--------|--------|
| `leather_max_stacks` | 1 -> 64 | 4 |
| `ender_max_stacks` | 1 -> 8 | 4 |
| `winged_max_stacks` | 1 -> 64 | 4 |
| `metal_max_stacks` | 1 -> 64 | 7 |
| `pot_max_stacks` | 1 -> 128 | 128 |
| `cauldron_max_buckets` | 1 -> 128 | 24 |

## Gamerules

Altering these values will change the defaults of their respective gamerule but can still be changed on a per-world basis.

|  name  |  default  |  description  |
|-------|--------|--------|
| `lockBackpackOffline` | false | If a player is logged out of the server all except their Ender Backpacks will become locked |
| `lockEnderOffline` | false | If a player is logged out of the server all of their Ender Backpacks will become locked |
| `unbindEnderOnDeath` | false | When a player dies with a ender backpack equipped, that backpack will forget it's owner |
| `lockBackpackNotOwner` | false | Players cannot access backpacks that they are not the owner of |
| `keepBackSlot` | false | Players dying will keep their backpack when respawning |

# `beansbackpacks-client.json5`

|  name  |  default  |  description  |
|-------|--------|--------|
| `instant_place` | false | Pressing the key to place your backpack will instantly place it with out the need to right click. |
| `menu_visibility` | HIDE_ABLE | DISABLE: Hides the backpack help icon from the inventory <br> HIDE_ABLE: Includes an Icon in the bottom right of the menu to hide the menu until a new backpack is discovered <br> SHOWN: Menu cannot be hidden and will always be present in the inventory |
| `hidden_tabs` | "" | For internal use to save what screens were last present when the player hid the help menu |
| `tooltip_style` | COMPACT | Changes the appearance of the tooltip shown when hovering over an equipped backpack <br> VANILLA: Simmilar to the bundle's graphic but altered to support more items. <br> COMPACT: Default tooltip. Shows as many items as possible without getting too large <br> INTEGRATED: Displays the backpack's inventory over the minecraft's inventory |

# Data Configurations

All of the mod's configuration is handled by vanilla data packs. You can start by using the [Modify Data Template.zip](https://github.com/BeansGalaxy/Beans-Backpacks-2/files/14963880/Modify.Data.Template.zip). If you're curious about more on data packs, read through the minecraft wiki's [Tutorials/Creating a data pack](https://minecraft.wiki/w/Tutorials/Creating_a_data_pack). 

## Item Lists

Once you have your data pack created, add the folders so the structure looks like this.
```
data
└── [folder named anything but 'beansbackpacks']
    └── modify
        ├── blacklist_items
        ├── disable_chestplate
        ├── disables_back_slot
        ├── elytra_items
        └── remove_backpack_keys
```
For an example, check [`data/beansbackpacks/modify`](https://github.com/BeansGalaxy/Beans-Backpacks-2/tree/20.1/common/src/main/resources/data/beansbackpacks/modify). You'll find these four files, <br>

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
<code>elytra_items</code>
<dd> 
    All items in this file will grant the player elytra flight and will be allowed to be worn in the backslot.
    Also while any of these items are equipped, it disables the backslot and backpacks cannot be worn with them.
</dd>
</dl>

>Note if an Item is listed in both `disable_chestplate` and `disables_back_slot`, it will be removed 
from `disable_chestplate`.

These 3 text files are only a written list of items. Simply add any items, modded or vanilla, by their in-game item id. For example if I wanted Iron and Golden Chestplates to not be stored in the backpack I would write in `blacklist_items`

```
minecraft:iron_chestplate, minecraft:golden_chestplate
```

Using `!` in front of an item, such as `!minecraft:shulker_box`, removes that item from the list and overrides all other modifications. If you would like to allow shulker boxes to be carried in backpacks, add each variant of the boxes to the `blacklist_items` list, or `!minecraft:elytra` to return the elytra back to it's vanilla functionality.

## Additional Lists

<dl>
<code>remove_backpack_keys</code>
<dd> 
    This file works differently than all the other ones. Remove any backpacks by adding their `key` into this folder. This only removes their functionality and recipe, it will not remove any from your world. Here's an example of all the key's in the game now, it should be obvious which key relates to which backpack.
</dd>
</dl>

```
leather, gold, iron, netherite, winged, ender
```

## Adding Modded Elytra (WIP)

Add the in-game item id to `elytra_items` to allow any item, modded or vanilla, to be equipped in the Back Slot and grant the player elytra flight.

## Translations

This mod is fully translatable, but I only took 3 years of Spanish and failed one of those. If you wanted to help, leave a pull request (or just an issue if you are un-familiar with github) with your lang file and the language translated to and I will add your translations to the mod. 

Here is the [lang file](https://github.com/BeansGalaxy/Beans-Backpacks-2/tree/20.1/common/src/main/resources/assets/beansbackpacks/lang) for the English translation of the mod. Translations are added through resource packs, if you need any help creating one read [Creating a Resource Pack](https://minecraft.wiki/w/Tutorials/Creating_a_resource_pack) on the minecraft wiki. If you're unsure what to name your lang file, use the in-game locale code according to [this chart](https://minecraft.wiki/w/Language).

Looking through the lang file of my mod you might see symbols like `§7` and `%d`. `§7` is the color translation code used to turn the color of minecraft text a light gray. `%d` is a reference determined by the code, in this case it references the key binds for the Backpack Action hotkey and the Use key.
