This is a in-depth guide on **_every_** feature of Bean's Backpacks. I would like mod pack creators and curious players to have a thorough understanding without cluttering the Forge/Modrinth descriptions. This guide will go through every aspect of the mod and give a clear understanding of the numbers and facts, not just _"The Iron Backpack holds more"_.

## Crafting
So far there are 5 different backpacks, Leather, Iron, Gold, Netherite, and Decorated Pots. Iron and Gold Backpacks are only unique cosmetically, other than how they look they are the same backpack.

<dl>
<strong>Leather</strong>
<dd>
     Holds 4 stacks of items <br>
     Dyable <br>
</dd>
<strong>Iron & Gold<img align="right" src="https://github.com/BeansGalaxy/Beans-Backpacks-2/blob/20.1/assets/images/recipes.gif?raw=true" alt="Back Slot" style="margin:20px"></strong>
<dd>
     Holds 7 stacks of items <br>
     Trimmable <br>
</dd>
<strong>Netherite</strong>
<dd>
     Holds 9 stacks of items <br>
     Trimmable <br>
     Fire-Resistant
</dd>
<strong>Decorated Pots</strong>
<dd>
     Holds an unlimited amount of items <br>
     Can only store 1 type of item <br>
     Pot cannot be taken off while items are inside<br>
     Sherds used to craft pots are displayed on the players back<br>
     On Death, non-64-stacking items (Lava Buckets, Ender Pearls) delete after dropping 108+ stacks for performance reasons.<br>
</dd>
</dl>

## Inventory Controls

Place your Backpack item in the new Back Slot, it'll be found in-between the feet of your player and the off-hand slot in the inventory. Fill the backpack by holding items with the cursor and **clicking on the backpack**, take items by clicking the backpack with an empty cursor. The last item put in will always be the item you grab.

To quickly move items between the inventory and the backpack, hold the **Backpack Action hotkey + Left Click**. The Backpack Action hotkey defaults to the key you have bound to sprint. If you would prefer another key you can change it in the key binds screen. Changing the key bind to anything on the mouse instantly moves the item.

To take off the backpack while items are inside you must place the backpack into the world while using **Hotkey + Right Click** on a block or other backpack. If the key bind is bound to the mouse you only need to use the Hotkey button on a block to place it. Right Clicking on a backpack with the hotkey and no other backpack equipped will quickly equip it.

## Placed Backpacks

If you place a Backpack on the side of a block it will hang there until the block is broken or damaged. If you placed it on the top or bottom of a block, or the block it was hanging from is broken, the backpack will react to **gravity, pistons, and float in water**. Backpacks don't move in flowing liquids so you don't have to worry about it floating away. 

Interacting with Backpacks open a menu, hotkey controls are the same except you have access to _**all**_ of the items stored in the backpack versus only the last item placed inside like in the inventory. Perfect for grabbing something that might have fallen to the bottom.

Backpacks can only be destroyed by fire unless it is a netherite backpack, or the player punches the backpack. Punching the backpack works similar to the boat, attacking it twice will break the backpack if you are the player who placed it, _if not_ it takes 3.

## Customizations

Leather backpacks can be **dyed** just like leather armor and can be washed in cauldrons. Metal backpacks can be used with **trims**. If another mod adds custom trims, a custom texture needs to be provided so let me know if any trims from other mods don't work by leaving an issue on github. Alternatively you could add them yourself by following the guide [[Adding Modded Trims|Configurations#adding-modded-trims]].

## The Elytra

If your looking for a more robust implementation of the elytra, like support for modded elytra-like items, check out [Elytra Slot](https://modrinth.com/mod/elytra-slot/version/6uCj1VmZ)! If you're looking to return elytra's back to taking the chestplate slot, add it to `disables_back_slot`. Check out [[Item Lists|Configurations#item-lists]] on the Configurations page for a guide.

I plan to tackle a more conclusive elytra implementation in soon to come updates, where you can add modded elytra-like items through config and a new winged backpack. Currently the code is not written to support any other items than the vanilla elytra and makes it rough to add anything on top of it for now.