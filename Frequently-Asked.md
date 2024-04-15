### Backport to Versions Earlier than 1.20.1?
  - Before I can tackle backporting I first want to get this mod out of beta. After, I have an idea to port only the leather backpack item since trims and decorated pots were added in 1.20. I would like to setup some sort of upgrade system or enchantments so players don't have an overpowered item in the early game/boring item in the late game, but that's far down the road. 
<br>

### My mod adds Custom Trims, but they don't work with your backpacks!
  - I will be adding custom trims to as many mods as I can, in the meantime if a mod is not yet supported you can add them yourself, simply by adding the textures to `assets/beansbackpacks/textures/trims/`. Checkout [Adding Modded Trims](https://github.com/BeansGalaxy/Beans-Backpacks-2/wiki/Adding-Modded-Trims) for more details. 
<br>

### Is there an option to wear Elytra on the chestplate?
  - Yes! In a recent update you can now wear the elytra either in the Back-Slot or in the Chestplate-Slot *(Note an Elytra in the Chestplate* ***disables*** *the Back-Slot, so you still can't wear Backpacks with them)* 
<br>

### When a player dies with our mods installed your backpack gets deleted!
  - I've added Events for both [Fabric](https://github.com/BeansGalaxy/Beans-Backpacks-2/blob/bb3ecdbf62990679dc34b771048bba7ef1aad20d/fabric/src/main/java/com/beansgalaxy/backpacks/platform/FabricCompatHelper.java#L64) & [Forge](https://github.com/BeansGalaxy/Beans-Backpacks-2/blob/bb3ecdbf62990679dc34b771048bba7ef1aad20d/forge/src/main/java/com/beansgalaxy/backpacks/platform/ForgeCompatHelper.java#L69) fired when the player dies and the Back Slot is meant to drop. The event's context gives you access to the equipped Back Stack as an `ItemStack` and the player's back inventory as an `Container` *(`Inventory.class` for Yarn)*. Canceling this event *(call `Context.cancel()` on fabric)* will stop my processing of the Back Slot if you need to access it later. **PLEASE CHECK** if `keepBackSlotGamerule()` is true, if so then the Back Slot item should stay with the player and it's inventory should not be cleared.
