This is a in-depth guide on **_every_** feature of Bean's Backpacks. I would like mod pack creators and curious players to have a thorough understanding without cluttering the Forge/Modrinth descriptions. This guide will go through every aspect of the mod and give a clear understanding of the numbers and facts, not just _"The Iron Backpack holds more"_.

> All this information covers the most up-to-date version. 1.20.2 is outdated and a few details on this page might not be true in that version.

## Kinds of Backpacks
There are 8 different backpacks: Leather, Iron, Gold, Netherite, Decorated Pots, Cauldrons, Ender, and Winged. Iron and Gold Backpacks are only unique cosmetically. Other than how they look, they are the same backpack.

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
     Holds 11 stacks of items <br>
     Trimmable <br>
     Fire-Resistant
</dd>
<strong>Decorated Pots</strong>
<dd>
     Holds 128 stacks <br>
     Can only store 1 type of item <br>
     Pot cannot be taken off while items are inside<br>
     Sherds used to craft pots are displayed on the players back<br>
     On Death, pots drop as an item that cannot be picked up unless the Back Slot is empty<br>
</dd>
<strong>Cauldrons</strong>
<dd>
     Holds 24 buckets <br>
     Also can pickup Honey & Powdered Snow <br>
     Cauldrons cannot be taken off while holding fluid<br>
     On Death, cauldrons drop as an item that cannot be picked up unless the Back Slot is empty<br>
</dd>
<strong>Ender Backpacks</strong>
<dd>
     Holds 4 stacks of items <br>
     Trimmable <br>
     Links inventory with all Ender Backpacks bound to a specific player <br>
     Can be bound to <i>your</i> player by crafting or trimming the backpack <br>
</dd>
<strong>Winged Backpacks</strong>
<dd>
     Holds 4 stacks of items <br>
     Dyable <br>
     Enables elytra flight while equipped <br>
</dd>
</dl>

## Inventory Controls

Place your Backpack item in the new Back Slot, it'll be found in-between the feet of your player and the off-hand slot in the inventory. Fill the backpack by holding items with the cursor and **clicking on the backpack**, take items by clicking the backpack with an empty cursor. The last item put in will always be the item you grab.

To quickly move items between the inventory and the backpack, hold the **Backpack Action hotkey + Left Click**. The Backpack Action hotkey defaults to the key you have bound to sprint. If you would prefer another key you can change it in the key binds screen. Changing the key bind to anything on the mouse instantly moves the item.

To take off the backpack while items are inside you must place the backpack into the world while using **Hotkey + Right Click** on a block or other backpack. If the key bind is bound to the mouse, or if `instant_place` in the config is set to true, you only need to use the Hotkey button on a block to place it. Right Clicking on a backpack with the hotkey and no other backpack equipped will quickly equip it.

## Pick Block

Using Pick Block will first search your inventory as usual. If nothing is found, it will then search your backpack. Pick block will never fill your backpack with any items. If your inventory is full and there's a match in the backpack, the Pick Block fails and plays a hit sound effect.

## Placing Backpacks

Since by default hot key to place the backpack is bound to sprint, the game makes some checks for the context of the click until it can place the backpack.

| Check | Result |
|-------|--------|
| If a backpack wouldn't fit | cancel |
| If the player is stood still | place |
| If the item held has a use | cancel |
| If the block pressed has a use | cancel |

If the checks finish without being canceled then a backpack is created where the player clicked. These checks were put in place to make interactions like running while opening a door feel natural with the backpack hotkey.

## Placed Backpacks

If you place a Backpack on the side of a block it will hang there until the block is broken or damaged. If you placed it on the top or bottom of a block, or the block it was hanging from is broken, the backpack will react to **gravity, pistons, and float in water**. Backpacks don't move in flowing liquids so you don't have to worry about it floating away. 

Interacting with Backpacks open a menu, hotkey controls are the same except you have access _**to all**_ the items stored in the backpack versus _only_ the last item placed inside like in the inventory. Perfect for grabbing something that might have fallen to the bottom.

Backpacks can only be destroyed by fire unless it is a netherite backpack, or the player punches the backpack. Punching the backpack works similar to the boat, attacking it twice will break the backpack if you are the player who placed it, _if not_ it takes 3.

## Customizations

Leather backpacks can be **dyed** just like leather armor and can be washed in cauldrons. Metal backpacks can be used with **trims**. If another mod adds custom trims, a custom texture needs to be provided so let me know if any trims from other mods don't work by leaving an issue on github. Alternatively you could add them yourself by following the guide [[Adding Modded Trims|Configurations#adding-modded-trims]].

## Picking Up Items

While wearing a backpack picking up items work a little differently. Here are the steps it takes
1. Fill any matching item stacks in the **Inventory**.
2. If there are matching items in the **Backpack**, store the item in there.
3. Find an empty slot in the **Inventory**.
4. Find any room in the **Backpack**.

## Locking The Backpack & Other Containers

A lock is crafted with a tripwire hook and a gold nugget. Right clicking a backpack you placed will lock it and other players cannot equip it or open it. It can still be broken but take 8 hits to break it instead of the usual 3. To unlock the backpack, shift right click and the lock will be returned to you. Locks can also be used to lock all kinds on containers in the game (Chests, Furnaces, Barrells). Locking a container consumes the lock and cannot be removed unless the block is broken.
If the container is locked, only the player who locked it can access it.

## The Elytra

Elytra's can be worn in the Back Slot, if you have an Elytra equipped in the Chestplate Slot you cannot equip a backpack. If you're looking to return elytra's back to its original functionality or add modded elytra items to the Back Slot, Check out [[Item Lists|Configurations#item-lists]] on the Configurations page for a guide.

## Ender Backpacks

Ender Backpacks (EBs) let you transfer items anywhere over your world in a ***vwoomp***. First EBs are bound to a player either when they craft a new backpack, or trim/retrim an existing one, so that means you give your friend the extra EB you've crafted and your back inventories will be tied together. Alternatively placing the Backpacks remembers what player it was bound to, so setting one on top of a hopper and going caving with another is a good way to transport items back to your base.

These Backpacks are also trimmable. Trimming a backpack binds it to yourself and also updates all your other Ender Backpacks