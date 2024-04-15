If a mod add custom trims or materials and they are not yet supported by my mod, you can add them through a resource pack by following the steps below.

## Templates

**1. Find The Mods Textures** <br>
You can access any mod's textures by opening the mod's .jar file using winrar or 7zip or from their github typically under `src/main/resources`. From there the trim's textures are typically stored under `assets/[namespace]/textures/trims/models/armor`. 

**2. Creating Your Resource Pack** <br>
Copy the file path `assets/[namespace]/textures/trims` from your mod. It is important that the file `[namespace]` has the same name from the mod we are creating textures for. Inside of `/trims` create the folder `backpacks`. This is where we will add our backpack textures

**3. Creating your Textures** <br>
The textures for the trims use a gray palette that later gets swapped out with the trim's material. When creating your texture only use values from [this color palette](https://github.com/BeansGalaxy/Beans-Backpacks-2/blob/20.1/assets/resources/textures/trim_palette.png). You can also look at my [backpack textures for vanilla trims](https://github.com/BeansGalaxy/Beans-Backpacks-2/tree/20.1/common/src/main/resources/assets/minecraft/textures/trims/backpacks) for an example. You also can use the [template backpack texture](https://github.com/BeansGalaxy/Beans-Backpacks-2/blob/20.1/assets/resources/textures/entity.png) as a guide for texturing. 

**4. Naming your texture** <br>
Name the backpack texture the same as the trim's texture you're referencing. For example, Alex's Caves' Polarity trim texture & path is [`assets/alexscaves/textures/trims/models/armor/polarity.png`](https://github.com/AlexModGuy/AlexsCaves/tree/main/src/main/resources/assets/alexscaves/textures/trims/models/armor) so the backpack texture & path should be [`assets/alexscaves/textures/trims/backpacks/polarity.png`](https://github.com/BeansGalaxy/Beans-Backpacks-2/tree/20.1/common/src/main/resources/assets/alexscaves/textures/trims/backpacks).

Now reload your resource pack and your trim should be in game!

## Materials

Materials are registered very different than trims, start by creating the file `armor_trims.json` in the file path `assets/minecraft/atlases`. I'll first show you what the `armor_trims.json` file looks like if I was adding the material from the [Pig Steel mod](https://modrinth.com/mod/pigsteel-fabric), then break down what to change to add your own.

```json
 {
  "sources": [
    {
      "type": "paletted_permutations",
      "textures": [
        "beansbackpacks:trims/trim_button_default",
        "beansbackpacks/trims"
      ],
      "palette_key": "trims/color_palettes/trim_palette",
      "permutations": {
        "pigsteel": "pigsteel:trims/color_palettes/pigsteel"
      }
    }
  ]
}
```

`type`, `textures` & `palette_key` should stay unchanged unless you know what you are doing!

<dl>
<code>"textures"</code>
<dd>
     Declares the path to the trim pattern textures. Beans' Backpacks will automatically add the trims declared with the above method without needing to write them here as long as textures include <code>beansbackpacks/trims</code>. <br> If you have read and are familiar with <a href="https://github.com/BeansGalaxy/Beans-Backpacks-2/wiki/Custom-Backpacks--20.1%E2%80%900.19%E2%80%90v2">Creating Backpacks</a>, <code>beansbackpacks:trims/trim_button_default</code> will register this material to be useable as a button.
</dd>
<code>"permutations"</code>
<dd>
     Here is where you find your mod's color palette for the material. The file path for Pig Steel's color palette is <code>assets/pigsteel/textures/trims/color_palettes/pigsteel.png</code>. If you have access to the mod's assets files, find their <code>armor_trims.json</code> file and you may copy their <code>"permutations"</code> entry.
</dd>
</dl>