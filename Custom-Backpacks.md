Adding unique backpacks to the game is handled by vanilla data and resource packs. It helps to
think of the resource pack as handling the client or everything we see, and the data pack 
handling the server or the logic.

If you need help getting started creating a data pack, read through the minecraft wiki's [Tutorials/Creating a data pack](https://minecraft.wiki/w/Tutorials/Creating_a_data_pack). Once you have your data pack created create a .json file under [`data/[anything]/recipes`](https://github.com/BeansGalaxy/Beans-Backpacks-2/tree/20.1/common/src/main/resources/data/beansbackpacks/recipes). This file will 
describe the all the backpack's unique data. The name is not important, but should be easily recognizable. For this example, we will add copper backpacks to the game.
```
data
└── [anything]
    ├── recipes
    |   └── copper_backpack.json
    └── advancements
        └── recipes
            └── copper_backpack.json
```

<h2> Defining Your Data</h2>

Inside the first file (not under advancements) you first need to specify the `"type"`. This determines
where you'll be crafting this backpack and can either be
`beansbackpacks:crafting` or `beansbackpacks:smithing`.

Next is deciding what items you will use to craft the Backpack. This
differs between whether it is a crafting or smithing recipe, but 
`"material"` is _preferably_ the ingredient the backpack is trying to imitate.

| beansbackpacks:crafting        | beansbackpacks:smithing                 |
|--------------------------------|-----------------------------------------|
| `"material"`  Primary material | `"template"` Template used for smithing |
| `"binder"`  Secondary material | `"base"` Item being upgraded            |
|                                | `"material"` Primary material           |

Finally, define the data. You'll need to define all of these fields for either `"type"`.

| Field          | Definition                                                                                        |
|----------------|---------------------------------------------------------------------------------------------------|
| `"name"`       | The default display name for the item                                                             |
| `"key"`        | Unique identifier for the resources. <br/> Must only use characters a-z A-Z and _                 |
| `"kind"`       | Determines special properties of a backpack <br/> Must be either `LEATHER`, `METAL` or `UPGRADED` |
| `"max_stacks"` | How many stacks can a backpack can hold<br/> Note that                                            |


<dl>
<strong>What does <code>"kind"</code> mean?</strong>
<dd>
    <code>LEATHER</code> backpacks can be dyed <br>
    <code>METAL</code> backpacks can be trimmed <br>
    <code>UPGRADED</code> backpacks can be trimmed and are fire-resistant
</dd>
<strong>Note on <code>"max_stacks"</code></strong>
<dd> 
    Remember that 4 stacks doesn't seem like much but 256 unique items is almost 
    10 shulker boxes.If a backpack is too good it could limit creativity.
</dd>
</dl>

Now your .json file should look something like this.

```json
{
  "type": "beansbackpacks:crafting",
  "material":  "minecraft:iron_ingot",
  "binder": "minecraft:phantom_membrane",
  "name": "Iron Backpack",
  "key": "iron",
  "kind": "METAL",
  "max_stacks": 7
}
```
```json
{
  "type": "beansbackpacks:smithing",
  "template": "minecraft:netherite_upgrade_smithing_template",
  "base": "beansbackpacks:metal_backpack",
  "material": "minecraft:netherite_ingot",
  "name": "Netherite Backpack",
  "key": "netherite",
  "kind": "UPGRADED",
  "max_stacks": 9
}
```

## Giving Players Recipes

Recipe's will still work whether you follow this step or not, but recipe's will not appear in the vanilla recipe book without rewarding the recipe to the player. In the file you made under `data/advancements/recipes/` you will need to create silent advancement that rewards the player with your recipe. Use misode's [Advancement Generator](https://misode.github.io/advancement/?version=1.20.2&preset=recipes/combat/iron_chestplate) to help create it. Some things to note:
- `"parent":` should always be `"minecraft:recipes/root"`
- The recipe rewarded is named according to the folder directly below `data` that the recipe you are rewarding exists in. If your top folder is `fortnite` and your recipe is named `v_bucks.json` it should look like `"fortnite:v_bucks"`


<details> 
  <summary>Here is an example of the file that rewards the player with my iron backpack recipe </summary>
   <pre>
  <code>{
  "parent": "minecraft:recipes/root",
  "criteria": {
    "has_backpack": {
      "trigger": "minecraft:inventory_changed",
      "conditions": {
        "items": [
          {
            "items": [
              "beansbackpacks:metal_backpack"
            ]
          }
        ]
      }
    },
    "has_iron": {
      "trigger": "minecraft:inventory_changed",
      "conditions": {
        "items": [
          {
            "items": [
              "minecraft:iron_ingot"
            ]
          }
        ]
      }
    },
    "has_membrane": {
      "trigger": "minecraft:inventory_changed",
      "conditions": {
        "items": [
          {
            "items": [
              "minecraft:phantom_membrane"
            ]
          }
        ]
      }
    },
    "has_the_recipe": {
      "trigger": "minecraft:recipe_unlocked",
      "conditions": {
        "recipe": "beansbackpacks:iron_backpack"
      }
    }
  },
  "requirements": [
    [
      "has_backpack",
      "has_the_recipe",
      "has_iron",
      "has_membrane"
    ]
  ],
  "rewards": {
    "recipes": [
      "beansbackpacks:iron_backpack"
    ]
  },
  "sends_telemetry_event": false
}
  </code>
</pre>
</details>

For more information read [Advancement/JSON format](https://minecraft.wiki/w/Advancement/JSON_format).

## Making Backpacks Translatable

The name provided above is only a fallback incase there is no translation provided. In the case that you want to add your own, in the lang file of the given language create the translation `"tooltip.beansbackpacks.name.key"` where `key` is the given key for the backpack. For example, If I would want to add a translation for a copper backpack in english I would write...
```
{
  "tooltip.beansbackpacks.name.copper": "Copper Backpack"
}
```


<h2> Setting Up Your Resources </h2>

If you are familiar with resource packs then this section will be a breeze. The 
`"key"` we previously declared is what the game will use to search for the Item Model 
and the Entity's Texture. 

For example if my `"key"` was `"copper"` then the file tree would look like this.

```
assets
└── beansbackpacks
    ├── models
    |   └── item
    |       └── backpack
    |           └── copper.json
    └── textures
        ├── entity
        |   └── copper.png
        └── item
            └── copper_backpack.png
```

Inside the Json file is just like any ordinary vanilla resource pack except that `layer1` never inherits any dye color. This is so the latch on the backpack item does not change color with the rest of the backpack.



![entity](https://github.com/BeansGalaxy/Beans-Backpacks-2/assets/13843299/712dc858-84b0-447f-a748-0383c745e143)
![item](https://github.com/BeansGalaxy/Beans-Backpacks-2/assets/13843299/6cb366c6-21a6-4ae5-a0e9-262d13ecccfc) <br>
These are template textures if you would like to start from scratch, and [HERE](https://github.com/BeansGalaxy/Beans-Backpacks-2/tree/20.1/common/src/main/resources/assets/beansbackpacks/textures)
are the textures for the backpacks already in the game.
