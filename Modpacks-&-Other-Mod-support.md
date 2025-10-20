# Other Mod Support
Sadly all other Modsupport has to be through [Recipe](https://github.com/Poseidonianer/Villager-Industries/wiki/Modpacks-&-Other-Mod-support#General-recipes)
### Excetion
The guard attacks every monster because every monster wants to attack villagers
## Support mod / datapack
A support mod will only change / add recipes so the normal professions can use additions from other mods
## Addon
An addon will provide support for all added things from another mod like ores or trees. But it will also include other professions or new workstations for existing professions. A good and planed Example would be Mekanism. While you can add Support for a miner to mine osmium and Smelt it and maybe also a blacksmith to craft osmium gear. The Villagers cant do much else with it. So an addon will add a new Profession which could for example use the enrichment chamber or the metallurgic infuser.
# Modpacks
For Modpacks it's often needed to change recipes (and also add support). All Villagerbehaviors are based on these recipes. In the following will be an explanation on what is in each recipe and what it is for.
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
Which Level the Villager needs to do this recipe. The DataType is an Integer (e.g.-1,-2,0,1,2...)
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
  "xp": 0.1
}
```

Tells the Miner which Blocks can be expected when Mining in a Mineshaft (not ores). So it's possible that a miner lvl 1 could only mine Stone and needs to be lvl 5 to mine granite.

### ReplantTree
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

### Butchering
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

### DruidRefill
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
The Result needs to be an Item which is also a Block. Weight determines how often the block is placed. All weights of all recipes will be added up, and then you have a chance of weight / all-weights to place that block.

### FarmerTilt
```JSON
{
  "type": "villager_industries:farmer_tilt",
  "food": 0.3,
  "ingredient": {
    "item": "minecraft:dirt"
  },
  "level": 0,
  "xp": 0.4
}
```
The Ingredient needs to be a Block which has a defined action for a hoe

### FarmerHarvestReplant
```JSON
{
  "type": "villager_industries:farmer_harvest_replant",
  "food_destroy": 0.3,
  "food_replant": 0.5,
  "ingredient": {
    "item": "minecraft:wheat_seeds"
  },
  "level": 0,
  "result": {
    "count": 1,
    "id": "minecraft:wheat_seeds"
  },
  "xp_destroy": 0.2,
  "xp_replant": 0.2
}
```
The Ingredient has to be the Block which is broken and the result is the block that will be placed there after new farmland is made

### RancherCatch
```JSON
{
  "type": "villager_industries:rancher_catch",
  "entity": "minecraft:cow",
  "food": 0.1,
  "level": 0,
  "xp": 0.2
}

```

Similar to [Butchering](https://github.com/Poseidonianer/Villager-Industries/wiki/Modpacks-&-Other-Mod-support#butchering) but for Catching the animals

### RachnerBreed
```JSON
{
  "type": "villager_industries:rancher_breed",
  "entity": "minecraft:cow",
  "food": 0.1,
  "level": 0,
  "result": {
    "tag": "minecraft:cow_food"
  },
  "xp": 0.2
}
```
The entity has to be an animal and the result is an Ingredient for the Item which is used to breed an animal of that type

### DruidBoneMeal

```JSON
{
  "type": "villager_industries:druid_bone_meal",
  "food": 0.2,
  "ingredient": {
    "item": "minecraft:wheat_seeds"
  },
  "level": 0,
  "xp": 0.5
}
```
Tells the Druid which bonemealable Blocks he should bonemeal

### MineOre
```JSON
{
  "type": "villager_industries:mine_ore",
  "food": 0.5,
  "ingredient": {
    "tag": "minecraft:iron_ores"
  },
  "level": 0,
  "xp": 0.3
}
```
Tells the miner and the mineshaft which blocks qualify as ores

### GuardKill
```JSON
{
  "type": "villager_industries:guard_kill",
  "food": 0.1,
  "ingredient": "minecraft:zombie",
  "kill": 6.0,
  "xp": 3.0
}
```
Determinds whether a guard should get xp from a mob kill. If nonne is set the guard will still attack but won#t recive xp from it

## Examples of Crafting Recipes
Here Recipes have requirements and need two recipes to account for Villager-Items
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

This recipe is the normal Recipe for a Player to craft Bread (with the adds for XP and food Cost for the Villager). It also has a Prio Integer value which is the factor to decide which recipe is crafted first.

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

The only difference to the is that the Items have now a Component which marks them as Villager Item and that the Prio is smaller than in the Normal one. This is especially important because otherwise its random / not predicatable which recipe (normal / villageritem) will be used and then Villager-Items become normal Items.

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
This recipe tells the Cook if mutton is put into the Furnace it will make cooked_mutton. If there is no Recipe to actually cook it in a Furnace the Cook will not put it in the Furnace and instead just craft it like it's a crafting recipe.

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
Here is an Example of the second option. It's just a custom Vanilla Smelting Recipe with the Components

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
It's just the same as [CookCraft(Normal)](https://github.com/Poseidonianer/Villager-Industries/wiki/Modpacks-&-Other-Mod-support#cookcraft-normal) but for Smiths and its made on the Anvil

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