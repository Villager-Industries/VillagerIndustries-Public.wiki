# Overview

Villagers are assigned professions through tokens that can be bought from the merchant in your town hall. Once you've bought one, right-click a villager (preferably a nomad) with it in your hand, and they will turn into that profession. All professions need storage to function, and many also require specific tools (detailed below) to do their jobs. When your village is first starting out, you will have to provide the latter yourself. As you get more and more jobs, though, you can establish production chains for your villagers to produce food and tools without any extra input needed from the player.

It is heavily recommended that you start with the lower-level jobs (farmers, lumberjacks, miners) first before moving on to more advanced ones, so that your village can sustain itself. You don't want to spend all your time mining for your blacksmith, you should be spending it building your village. There's no restrictions on what jobs you get first, though.

# Profession Info
Descriptions, mechanics, and interactions of all the jobs can be found below.

Due to the mod's early state, some professions have a "(WIP)" tag. This means they have not been implemented in the game yet, and will be added in future updates!

# Laborer jobs
This category of jobs provides the base resources for all other jobs to use. Many other jobs cannot function without them, and they are the backbone of your village.

## Farmer

<img width="200" height="200" alt="farmer_token" src="https://github.com/user-attachments/assets/b83a4c22-6ad9-4b02-a002-891efa216a95" />

Farmers are the backbone of your village's food production, and your villagers will likely starve without them. They will automatically harvest crops, re-till damaged soil, then replant the seeds they gathered for the next harvest.

Tasks:
* Re-till dirt into farmland
* Harvest fully-grown crops (Currently they can only harvest basic crops. In the future, however, they will be able to harvest sugarcane, melons, pumpkins, cocoa beans, and possibly some modded crops.)
* Plant seeds (Note: Villagers will only replant pre-existing crops, and will not plant seeds on empty farmland!)

Provides for:
* Chef (Provides raw food for the chef to cook)
* Rancher (Provides food for breeding livestock)
* Librarian (Not implemented yet, but in the future they will harvest sugarcane that the librarian can turn into paper and then books)

Structures needed: None (just farmland)

Tools needed:
* Hoe
* Seeds (they will get more than enough seeds by harvesting, though, so you won't have to provide any yourself except for the initial planting)

## Lumberjack

<img width="200" height="200" alt="lumber_token" src="https://github.com/user-attachments/assets/5562c1f7-d174-4dda-bd37-66ca407ed755" />

Lumberjacks are another essential job. A lot of jobs rely on them, as without wood they cannot make sticks for their tools. They are also essential for earning emeralds early-game, with their logs fetching a good price with the wandering merchant.

Tasks:
* Chop down trees (only naturally-generating ones)
* Replant saplings

Provides for: 
* Blacksmith (provides wood for sticks for making tools, and the logs can be made into charcoal to fuel the smelting of ores)
* Chef (logs can be used as a rudimentary fuel source for cooking food)

Structures needed: None (trees)

Tools needed:
* Axe
* Saplings (Similar to the farmer, they will get more than enough from chopping down trees, so you won't have to provide any.)

## Miner

<img width="200" height="200" alt="miner_token" src="https://github.com/user-attachments/assets/dcaf4ea6-733c-46a9-9446-6ebbf60dd15c" />

Miners are required for the production of tools and armor, providing the raw ores to be smelted and crafted into them. They are also useful for chefs, as the coal they get from mining is a great fuel source for the furnaces.

Tasks:
* Digs mineshaft tunnel to find ores
* Mines ores
* Builds bridges to fill in gaps in the mineshaft floor

Provides for:
* Blacksmith (provides ores to craft into tools and armor)
* Chef (provides coal to cook food)
* Enchanter (provides lapis lazuli to enchant with)

Structures needed:
* Mineshaft

Tools needed:
* Pickaxe
* Cobblestone (Like the farmer and lumberjack, they will get more than enough from digging the tunnel.)

# Artisan Jobs

These jobs take the base resources and turn them into finished products for the village to use, such as tools or food.

## Blacksmith

<img width="200" height="200" alt="smith_token" src="https://github.com/user-attachments/assets/977fab02-8b52-4293-a45f-ee50c31baf88" />

Blacksmiths are useful villagers that craft tools for most other professions. While they aren't essential for your village's survival (as you can technically craft all their tools yourself) they are needed for a self-sustaining village.

Tasks:
* Smelt raw ore into useable metals
* Smelt logs into charcoal
* Craft tools for other professions
* Craft armor for guards

Provides for:
* Farmer (produces hoe)
* Miner (produces pickaxe)
* Lumberjack (produces axe)
* Chef (produces charcoal)
* Guard (produces swords, shields, and armor)

Structures needed:
* Smithy

Tools needed:
* Ores
* Wood/sticks
* Fuel

Special mechanics:
* Blacksmith-made tools will have higher durability than player-made ones

## Chef

<img width="200" height="200" alt="chef_token" src="https://github.com/user-attachments/assets/3f1a069d-7beb-4bb4-b818-05186e64d3c3" />

Chefs are essential if you don't want unhappy or starving villagers. Chefs cook raw crops and meat into real food, making it replenish much more hunger and increase happiness instead of reducing it.

Tasks:
* Cook and craft food

Structures needed: 
* Kitchen
Tools needed:
* Any raw food

Special Mechanics:
* Food made by chefs will replenish twice the hunger compared to player-made foods. This even applies when players eat it!

## Rancher

<img width="200" height="200" alt="rancher_token" src="https://github.com/user-attachments/assets/87214bd0-e1fb-412e-9970-cc526dc8e7de" />

Ranchers are responsible for breeding animals and collecting their various products. They also catch wild animals and put them into pens.

Tasks:
* Collect wild or escaped animals and leash them into pens
* Breed animals
* Collect eggs
* Shear sheep
* Milk cows

Provides for:
* Chef (eggs and milk can be used to make certain foods)
* Butcher (breeds animals to be killed)

Structures needed: Animal pen
Tools needed:
* Lead
* Wheat/potatoes/seeds, depending on the animals in the pen
* Optionally, shears
* Optionally, buckets

## Butcher

<img width="200" height="200" alt="butcher_token" src="https://github.com/user-attachments/assets/dea1cc1b-04c0-4585-9819-93974fdf352f" />

Butchers kill animals and collect their meat. This is great for adding variety to your villagers' diets, which will keep them happier.

Tasks:
* Take a grown animal from a pen that has more than 6 animals, lead it to the butcher shop, and kill it

Provides for:
* Chef (gives meat to cook)
* Librarian (provides leather to make books)

Structures needed:
* Butchery

Tools needed: 
* Lead
* Fully-grown animals

# Supporter Jobs
Villagers in these professions are not essential to your village's production chains. Instead, they augment them in some way, such as by speeding up production or by protecting your villagers from harm.

## Sword Guard

<img width="200" height="200" alt="sword_guard_token" src="https://github.com/user-attachments/assets/c7a440df-c326-454f-ba6e-a4515f99ed93" />

The base guard type. If your village does not have a wall surrounding it, guards are essential for keeping your villagers out of harm's way. They will kill any entity that harms a villager, even players!

Tasks:
* Attack hostile mobs
* Attack entities that harm villagers (including players)
* Patrol between guard posts
* Practice attacks on armor stands at the Training Ground

Provides for: All villagers (protects all of them from harm)

Structures needed:
* Optionally: Training ground
* Optionally: Guard post

Tools needed:
* Sword
* Optionally, shield
* Optionally, armor

Special mechanics:
* Nocturnal (Their schedule is inverted, meaning they will wake up at night and sleep during the day)

## Archer Guard
A guard with a bow to attack at range. They function the same way as regular guards. In many cases, however, they are a lot more useful than them, as they can start damaging mobs a lot earlier while staying out of harm's way themselves.

Tasks:
* Shoot hostile mobs
* Shoot entities that harm villagers, including players
* Patrol between guard posts
* Practice shooting target blocks at the archery range

Provides for: All villagers (protects them all from harm)

Structures needed:
* Optionally, Archery Range
* Optionally, Guard post

Tools needed:
* Bow
* Arrows
* Optionally, armor

Special mechanics:
* Nocturnal (Their schedule is inverted, meaning they will wake up at night and sleep during the day)

## Cleric

<img width="200" height="200" alt="cleric_token" src="https://github.com/user-attachments/assets/d9954c21-1b0a-4c20-ba75-6d5e0241071e" />

Clerics are highly useful in combat, using their magic to rapidly heal any villager that has taken damage. However, they may also Bless regular villagers. This temporarily increases their speed, happiness, and job skill, lasting for 5 minutes. Specifically, the job skill increase is equivalent the Cleric's job level, making them very useful at increasing villager productivity.

Tasks:
* Heal injured villager
* Bless villager

Provides for:
All villagers, but especially guards (Healing and Blessing)

Structures needed: None

Tools needed: None

Special mechanics:
* Nocturnal (Their schedule is inverted, meaning they will wake up at night and sleep during the day)

## Bard (WIP)
Bards are great at keeping your villagers happy. They play great songs throughout the village, which villagers like listening to. They also serve drinks and play music in the tavern.

Tasks:
* Play music in village
* Play music in tavern (they will play next to a Note Block, if one is present)
* Serve drinks in tavern

Provides for:
* All villagers (plays music to keep them happy)

Structures needed:
* Optionally, Tavern

Tools needed:
* None

## Druid

<img width="200" height="200" alt="druid_token" src="https://github.com/user-attachments/assets/93c5d204-00b4-4a76-bc98-69255ec868c3" />

Druids are non-essential villagers that will increase the productivity of your lower-level jobs (farmers, lumberjacks, and miners). They will use their nature magic to speed up the growth of crops and trees (allowing for earlier harvests) as well as replace the stone and ores inside mineshafts (so you don't have to constantly make new ones)

Tasks:
* Speed up the growth of crops
* Speed up the growth of saplings
* Replenish mineshafts with stone and ores to mine

Provides for:
* Farmer (speeds up crop growth, allowing for earlier harvests)
* Lumberjack (speeds up tree growth, allowing for them to cut them down earlier)
* Miner (replaces mined-out space with stone and ores)

Structures needed: 
* Mineshaft
* Crops
* Trees

Tools needed: None

## Teacher (WIP)
Teachers are best used in developed villages. They will use paper, books, and words to gradually increase the intelligence of the village children throughout their day. They may even take the children on a field trip to watch the adult villagers do their jobs, giving them early experience.

Tasks:
* Answer child's question
* Teach children from textbook
* Have children do task on paper
* Lead children on field trip

Provides for:
* Child (increases intelligence)

Structures needed:
* School

Tools needed:
* Book
* Paper

## Enchanter (WIP)
Enchanters can improve the efficiency of all tool-using villagers. They will take basic gear and apply a random enchantment to it, using some lapis lazuli in the process. They may also apply enchanted books to gear if they are placed inside the village storage.

Tasks:
* Enchant item (higher level enchantments will be achieved more often if the enchanter has a higher skill level)
* Apply enchanted book to item (will determine the best enchantment and apply the book to the corresponding tool)

Provides for:
* Guards (enchants swords and armor)
* Farmer (enchants hoe with efficiency or fortune)
* Lumberjack (enchants axe with efficiency)
* Miner (enchants pickaxe with efficiency or fortune)

Structures needed:
* Library

Tools needed:
* Any tool/armor
* Lapis Lazuli
* Optionally, enchanted books

## Librarian (WIP)
Librarians fill a few niche roles in your village. They will craft paper and books, which are then used by the teacher and enchanter. They will help villagers visiting the library find a good book to read, giving a higher happiness and intelligence bonus than usual. Occasionally, they may even find a lost enchanted book hidden among the shelves. These books are from failed experiments, and contain custom enchantments that are similar to existing ones but have a unique upside and downside. The Enchanter can apply these books to gear as normal.

Tasks:
* Craft paper
* Craft books
* Help villager find book
* Search for enchanted book

Provides for:
* Teacher (books and paper for teaching)
* Enchanter (enchanted books to apply to gear)

Structures needed:
* Library
Tools needed:
* Paper
* Leather

# Miscellaneous Villagers
These types of villagers aren't professions and can't be assigned to a villager via tokens, but still serve a purpose.

## Child (WIP)
A child who was born in your village. Hopefully, they are going to school and gaining intelligence, so that they can be useful to the village once they reach adulthood.

## Nitwit (WIP)
Can only be obtained when a Child grows up. These villagers are waiting to be assigned a job, and will not produce anything. When they are assigned a job, their starting skill in that job will be equal to half of their Intelligence value, meaning it's very useful to educate your children!

## Walker
A wandering villager with no home, visiting your village and wanting to join. Maybe they were exiled from another village, or it was destroyed. You can recruit them by right clicking them with a profession token.

## Wandering Merchant
Necessary to grow your village, as they are your main source of emeralds. They will come every day with randomized trades based on what professions your villagers have.

## Village Trader
Necessary to buy all profession and structure tokens. They will just hang out in the town hall, waiting for you to trade with them.