# Other mods support
Depending on what other Mods add and how it is added some things are automatically compatible with Villager Industries
## Whats supported without help
### Mining
All Blocks which are listed under the Neoforgetag "ores" will be automatically mined in a Mineshaft
### Crafting
If Sticks are needed a Blacksmith will use any Planks under the Neoforgetag "planks" for those sticks
### Smelting
Villager can use any burnable fuel for their furnaces
### Food
Villager can eat any food which a player can also eat
### Entities
Any Monster-Class Entity will automatically target Villager and Guards will attack this entity as well
### Druid
The Druid will increase the Age of a crop if its a cropblock or if it has the Tag sapling an can be bonemealed
## Difference Addon & Support
### Support with help
Anything else will be able to support with custom recipes more on that in the [Recipe](https://github.com/Poseidonianer/Villager-Industries/wiki/Modpacks-&-Other-Mod-support#General-recipes)
### Addon
An addon will provide support for all added things from another mod like ores or trees. But it will also include other professions or new workstations for existing professions. A good and planed Example would be Mekanism. While you can add Support for a miner to mine osmium and Smelt it and maybe also a blacksmith to craft osmium gear. The Villagers cant do much else with it. So an addon will add a new Profession which could for example use the enrichment chamber or the metallurgic infuser.
# Modpacks
For Modpacks its often needed to change recipes (and also add support). All Villagerbehaviors are based on these recipes. In the following will be an explanation on what is in each recipe and what it is for.
## General recipes
All custom recipes include the following 4 things:

```JSON
"type": "villager_industries:[RecipeName]"
"food": [FoodCost]
"level": [NeededLevel]
"xp": [XPReward]
```

### [RecipeName]
Each custom Recipe has a name so that Minecraft knows what recipe it is
### [FoodCost]
The amount how much food it takes the villager to do that action. The DataType is a Double (e.g. 1.4, 0.5)
### [NeededLevel]
Which Level the Villager needs to do this recipe. The DataType is an Intager (e.g.-1,-2,0,1,2...)
### [XPReward]
The amount of profession experience the villager get at the end of the task. The DataType is again a Double
## Examples of Each non Crafting Recipe Type
Here recipes can just be added without any other conditions and the items will be correctly Villageritems
### BuildMine Recipe
```JSON
{
  "type": "villager_industries:build_mine",
  "food": 0.4,
  "ingredient": {
    "item": "minecraft:cobblestone"
  },
  "level": 1,
  "result": {
    "count": 1,
    "id": "minecraft:cobblestone"
  },
  "xp": 0.2
}
```

Allows the Miner to place Cobblestone as ground if the Mineshaft has either Air or a Fluid is there instead of a solid block
### ExtendMine
```JSON
{
  "type": "villager_industries:extend_mine",
  "food": 0.4,
  "ingredient": {
    "tag": "villager_industries:overworld_base_stone"
  },
  "level": 1,
  "result": {
    "count": 1,
    "id": "minecraft:cobblestone"
  },
  "xp": 0.1
}
```

Tells the Miner which Blocks can be expected when Mining in a Mineshaft (not ores). So its possible that a miner lvl 1 could only mine Stone and needs to be lvl 5 to mine granite.

### ReplantTree (Comming Soon)
```JSON
{
  "type": "villager_industries:lumber_sapling",
  "food_destroy": 0.01,
  "food_replant": 0.5,
  "ingredient": {
    "item": "minecraft:oak_log"
  },
  "level": 0,
  "result": {
    "count": 1,
    "id": "minecraft:oak_sapling"
  },
  "xp_destroy": 0.02,
  "xp_replant": 0.2
}
```

Tells the Lumberjack which Logs should be replaced with which Saplings (The Lumber only Mines Logs if it knows which Sapling to place). The Specialty here is that food_destroy and xp_destroy will be the cost & rewards per Log-Block destroyed and food_replant and xp_replant will be given when the sapling is placed

### Butchering (Comming Soon)
```JSON
{
  "type": "villager_industries:butchering",
  "entity": "minecraft:cow",
  "food": 0.1,
  "level": 0,
  "xp": 0.2
}
```
The Entity has to be an Animal

### DruidRefill (Comming Soon
```JSON
{
  "type": "villager_industries:druid_refill",
  "food": 0.3,
  "level": 0,
  "result": {
    "count": 1,
    "id": "minecraft:stone"
  },
  "weight": 65,
  "xp": 0.1
}
```

The Result needs to be an Item which is also a Block. Weight determins how often the block is placed. All weights of all recipes will be added up an then you have a chance of weight / allweights to place that block.
## Examples of Crafting Recipes
Here Recipes have requirments and need two recipes to account for Villager-Items
### CookCraft (Normal)
```JSON
{
  "type": "villager_industries:cook_craft",
  "food": 0.3,
  "input": [
    {
      "item": "minecraft:wheat"
    },
    {
      "item": "minecraft:wheat"
    },
    {
      "item": "minecraft:wheat"
    }
  ],
  "level": 1,
  "prio": 50,
  "remaining": 10,
  "result": {
    "count": 1,
    "id": "minecraft:bread"
  },
  "xp": 0.5
}
```

This recipes is the normal Recipe for a Player to craft Bread (with the adds for XP and food Cost for the Villager). It also has a Prio Intager value which is the factor to decide which recipe is crafted first.

### CookCraft (VillagerItem)
```JSON
{
  "type": "villager_industries:cook_craft",
  "food": 0.3,
  "input": [
    {
      "type": "neoforge:components",
      "components": {
        "villager_industries:villager_item": true
      },
      "items": "minecraft:wheat",
      "strict": true
    },
    {
      "type": "neoforge:components",
      "components": {
        "villager_industries:villager_item": true
      },
      "items": "minecraft:wheat",
      "strict": true
    },
    {
      "type": "neoforge:components",
      "components": {
        "villager_industries:villager_item": true
      },
      "items": "minecraft:wheat",
      "strict": true
    }
  ],
  "level": 1,
  "prio": 25,
  "remaining": 10,
  "result": {
    "components": {
      "villager_industries:villager_item": true
    },
    "count": 1,
    "id": "minecraft:bread"
  },
  "xp": 0.5
}
```

The only difference to the is that the Items have now a Component which marks them as Villager Item and that the Prio is smaller then in the Normal one. This is especially important because otherwise its random / not predicatable which recipe (normal / villageritem) will be used and then Villager-Items become normal Items.

### CookSmelt (normal)
```JSON
{
  "type": "villager_industries:cook_smelt",
  "food": 0.3,
  "input": {
    "item": "minecraft:mutton"
  },
  "level": 1,
  "prio": 60,
  "remaining": 16,
  "result": {
    "count": 1,
    "id": "minecraft:cooked_mutton"
  },
  "xp": 5.0
}
```
This recipe tells the Cook the if mutton is put into the Furnace it will make cooked_mutton. If there is no Recipe to actually cook it in a Furnace the Cook will not put it in the Furnace and instead just craft it like its a crafting recipe.

### CookSmelt (VillagerItem)
```JSON
{
  "type": "villager_industries:cook_smelt",
  "food": 0.3,
  "input": {
    "type": "neoforge:components",
    "components": {
      "villager_industries:villager_item": true
    },
    "items": "minecraft:mutton",
    "strict": true
  },
  "level": 1,
  "prio": 30,
  "remaining": 16,
  "result": {
    "components": {
      "villager_industries:villager_item": true
    },
    "count": 1,
    "id": "minecraft:cooked_mutton"
  },
  "xp": 5.0
}
```
Again also just Custom Components. But if the Cook puts the Mutton as a Villager Item into the furnace it will just make a Normal Cooked_Mutton. For that there are two ways to fix it. 
1. Override the normal recipe so it doesn't accept Villageritems for the recipe then the Cook will craft it like there is no Cooking recipe
2. Make a Smelting Recipe. In Theory a Player could also put in the Villager Mutton and cook it to get Villager Cooked_Mutton. But if a Player tries to take it out of the Oven it becomes a normal one.
```JSON
{
  "type": "minecraft:smelting",
  "category": "food",
  "cookingtime": 200,
  "experience": 0.35,
  "ingredient": {
    "type": "neoforge:intersection",
    "children": [
      {
        "item": "minecraft:mutton"
      },
      {
        "type": "neoforgetektopia:only_data",
        "predicate": {
          "villager_industries:villager_item": true
        }
      }
    ]
  },
  "result": {
    "components": {
      "villager_industries:villager_item": true
    },
    "count": 1,
    "id": "minecraft:cooked_mutton"
  }
}
```
Here is an Example of the second option. Its just a custom Vanilla Smelting Recipe with the Components

### SmithSmith (Normal)
```JSON
{
  "type": "villager_industries:smith_smith",
  "food": 0.3,
  "input": [
    {
      "tag": "minecraft:planks"
    },
    {
      "tag": "minecraft:planks"
    }
  ],
  "level": 1,
  "prio": 50,
  "remaining": 10,
  "result": {
    "count": 4,
    "id": "minecraft:stick"
  },
  "xp": 0.5
}
```
Its just the same as [CookCraft(Normal)](https://github.com/Poseidonianer/Villager-Industries/wiki/Modpacks-&-Other-Mod-support#cookcraft-normal) but for Smiths and its made on the Anvil

### SmithSmith (Villageritem)
```JSON
{
  "type": "villager_industries:smith_smith",
  "food": 0.3,
  "input": [
    {
      "type": "neoforge:intersection",
      "children": [
        {
          "tag": "minecraft:planks"
        },
        {
          "type": "neoforgetektopia:only_data",
          "predicate": {
            "villager_industries:villager_item": true
          }
        }
      ]
    },
    {
      "type": "neoforge:intersection",
      "children": [
        {
          "tag": "minecraft:planks"
        },
        {
          "type": "neoforgetektopia:only_data",
          "predicate": {
            "villager_industries:villager_item": true
          }
        }
      ]
    }
  ],
  "level": 1,
  "prio": 25,
  "remaining": 10,
  "result": {
    "components": {
      "villager_industries:villager_item": true
    },
    "count": 4,
    "id": "minecraft:stick"
  },
  "xp": 0.5
}
```
Again Similar to [CookCraft(VillagerItems)](https://github.com/Poseidonianer/Villager-Industries/wiki/Modpacks-&-Other-Mod-support#cookcraft-villageritem)

### SmithSmelt (Normal)
```JSON
{
  "type": "villager_industries:smith_smelt",
  "food": 0.3,
  "input": {
    "type": "neoforge:components",
    "components": {
      "villager_industries:villager_item": true
    },
    "items": "minecraft:raw_copper",
    "strict": true
  },
  "level": 1,
  "prio": 30,
  "remaining": 16,
  "result": {
    "count": 1,
    "id": "minecraft:copper_ingot"
  },
  "xp": 5.0
}
```
Similar to [CookSmelt(Normal)](https://github.com/Poseidonianer/Villager-Industries/wiki/Modpacks-&-Other-Mod-support#cooksmelt-normal)

### SmithSmelt (VillagerItems)
```JSON
{
  "type": "villager_industries:smith_smelt",
  "food": 0.3,
  "input": {
    "type": "neoforge:components",
    "components": {
      "villager_industries:villager_item": true
    },
    "items": "minecraft:raw_copper",
    "strict": true
  },
  "level": 1,
  "prio": 30,
  "remaining": 16,
  "result": {
    "components": {
      "villager_industries:villager_item": true
    },
    "count": 1,
    "id": "minecraft:copper_ingot"
  },
  "xp": 5.0
}
```
Same as [CookSmelt(VillagerItem)](https://github.com/Poseidonianer/Villager-Industries/wiki/Modpacks-&-Other-Mod-support#cooksmelt-villageritem)