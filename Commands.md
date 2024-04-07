The commands in this mod can all be accessed with `/beansmod` followed by the titles below
## `give`
takes a player target *(`@a`, `@p`, player name, ect.)* followed by a registered `backpack_id`. For example, to give all players netherite backpacks the command would look like: `/beansmod give @a netherite`. For gold: `/beansmod give @a gold`

## `enderdata`

<dl>
<code>list</code>
<dd>
    Lists all saved entries by player name. If a player name is not present, the UUID of the entity is given.
</dd>
<code>clear_player</code>
<dd> 
    Removes all Ender Data relevant to your player, or specified players when using its subcommand <code>targets</code> and specifying an online player
</dd>
<code>clear_all</code>
<dd> 
    Removes all Ender Data entries from the server including their stored items and armor trims. To specify what entries to remove you can use one of their subcommands. 
<br><code>no_data</code>: removes all entries that do not store any items or is not trimmed. 
<br><code>empty_inventories</code>: removes all entries that don't hold any items. Will delete data for trims.
<br><code>empty_name</code>: removes all entries without a player name associated with the UUID of the data. Useful my testing but I see no real use in managing data in-game.
</dd>
</dl>

## `gamerule`
**renamed from `config` in update 20.1-0.23-v2*

<dl>
<code>keepBackSlot</code>
<dd> 
    On death, the player will keep their equipped backpack if set to true. <br>
    <i>False by default</i>
</dd>
<code>lockBackpackNotOwner</code>
<dd> 
    If the player didn't place the backpack, it will be unable to opened if set to true. <br>
    <i>False by default</i>
</dd>
<code>lockBackpackOffline</code>
<dd> 
    If a Backpack cannot find who placed it online, it will be unable to opened if set to true. <br>
    <i>False by default</i>
</dd>
<code>lockEnderWhenLoggedOff</code>
<dd> 
    If a Ender Backpack cannot find who it's bound to online, it will be unable to open by players if set to true. <br>
    <i>False by default</i>
</dd>
<code>unbindEnderOnDeath</code>
<dd>
    When a player dies while wearing a Ender Backpack, that backpack will unbind it's self if set to true.
    from the player to prevent greifing.<br> 
    <i>False by default</i>
</dd>
</dl>