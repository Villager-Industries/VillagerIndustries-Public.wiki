# Overview
Structures form the base of your village, and without them, no [professions](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions) can perform their work. They can be made out of any material and any shape, provided they follow the rules below. You can even place two structure doors into one building to create a structure that serves both of their functions (such as a kitchen and a butchery in the same room)

# Structure rules
All structures share a set of a few rules. If they are not followed, the structure will not function at all.
* The maximum size for a structure is 50x50x50 blocks. This means the length of the structure must not be more than 50 blocks in any direction.
* All structures (with the exception of the town hall) must be placed inside a village.
* The storage room and town hall cannot be placed inside a village that already has one.
* The structure must be fully enclosed, with no air blocks connecting it to the outside, as the code cannot tell what is inside or outside the structure if there is gaps.
* The structure door must open towards the inside of the building, because if it doesn't, the code will consider the outside of the structure to be the inside.
* Three or more structures cannot be combined into one building.
* The Kitchen and Smith cannot be combined into one building.

# How to use a Token
First, buy the structure token you want from the village trader inside your town hall.

<img width="600" height="600" alt="2025-12-08_16 11 00" src="https://github.com/user-attachments/assets/c6fda4c3-0df4-45fb-be2c-1922f34c89b5" />

Then, hold the token in your main hand and hold a regular door in your offhand. The door can be any type, and the structure door will take its appearance. Then, hold right click (or whatever your Use Item key is bound to) until the token and door disappear. The door will reappear in an empty slot, and you can then place it down in the opening into your structure. Make sure your structure follows the rules detailed above, though!

If you have misplaced a structure door, want to move it to a different room, change its appearance, etcetera, just break the door. The door and structure token will drop as items, and you can recombine and replace them as needed!

## Town Hall

The center of your village and the home of the [village trader.](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#village-trader) Nomads will also wait here while visiting the village.

Related blocks: 
* None

Related Jobs:
* [Village Trader](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#village-trader)
* [Walker](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#walker)

## Storage

The second most important structure in your village: the communal storage. Villagers will come here to store all the products of their work here, as well as take whatever food and equipment they need.

Related Blocks: 
* Chest
* Crafting table

Related jobs:
* [Any](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions)

## Bedroom

A home for one or more villagers. Here, they will rest through the night (or day, if they're nocturnal) and be safe from mobs. Villagers will be very unhappy if they do not have a bed, so bedrooms are the first step in getting your villagers happier.

Related blocks: 
* Bed
* Chair (not implemented yet: in the future, will provide a small happiness bonus from the villagers sitting down and hanging out with their roommates.)
* Chest (not implemented yet: in the future, will provide a small happiness bonus from letting villagers storing their family heirlooms and other personal belongings.)

Related Jobs:
* [Any](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions)

## Smithy

The Smith's workshop. Here, they will create charcoal, smelt ores, craft sticks, and finally craft tools and armor for all the village to use.

Related Blocks:
* Anvil
* Crafting Table
* Furnace
* Blast Furnace

Related Jobs:
* [Smith](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#smith)

## Kitchen

The Chef's workplace. Here, they will cook all kinds of foods in the furnaces and smokers, and craft other types at their crafting tables. If given the resources, they can even craft such delicacies as cookies, pumpkin pie, and cake.

Related Blocks:
* Crafting Table
* Furnace
* Smoker

Related Jobs:
* [Chef](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#chef)

## Mineshaft

A long tunnel dug by one of the village's Miners in search of resources.

Related Blocks:
* Stone
* Most ores

Related Jobs:
* [Miner](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#miner)

Special Mechanics:
* Can be longer than 50 blocks, as it expands itself

## Guard Post

A place where guards have been ordered to position themselves. This is best placed in an area where guards can both see monsters and get to them quickly.

Related Blocks:
* None

Related Jobs:
* [Sword Guard](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#sword-guard)
* [Archer Guard](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#archer-guard)

Special Mechanics:
* Has no restrictions on where it can be placed other than that it needs to be inside the village.

## Animal Pen

A place where animals are kept in captivity for breeding, butchering, and resource-collection purposes.

Related Blocks:
* Fence
* Fence Gate

Related Jobs:
* [Rancher](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#rancher)

Special Mechanics:
* Does not need to be fully enclosed like indoor structures, only needs a fence surrounding an area

## Butchery

The Butchery is where the butcher takes the animals to be killed and cut up into _fresh meat._

Related Blocks:
* Stonecutter

Related Jobs:
* [Butcher](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#butcher)

## Library (WIP)

The library serves multiple purposes. Villagers will come here to read, slightly increasing their happiness and intelligence. The Enchanter enchants gear and applies enchanted books here. The Librarian also crafts books and finds lost enchanted books.

Related Blocks:
* Bookshelf
* Enchanting Table
* Crafting Table

Related Jobs:
* [Enchanter](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#enchanter)
* [Librarian](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#librarian)
* [All](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions)

## School (WIP)

The School is where children go every day to increase their intelligence and learn new skills. Teachers will use books, paper, and hands-on experience to teach the kids to the best of their ability. Children will gain intelligence faster if bookshelves are present.

Related Blocks:
* Chair
* Lectern
* Bookshelf

Related Jobs:
* [Teacher](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#teacher)
* [Child](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#child)

## Tavern (WIP)

A place for all villagers to hang out, drink ale, and party after a long day of work.

Related Blocks:
* Note Block
* Chair

Related Jobs:
* [Bard](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#bard)
* [All](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions)

## Town Square (WIP)

The Town Square is a place for all villagers to come gossip and hang out. It is similar to the tavern, but is a lot cheaper to build, doesn't need to be indoors, and doesn't give as much happiness.

Related Blocks:
* Bell
* Chair

Related Jobs:
* [Bard](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions#bard)
* [All](https://github.com/Villager-Industries/VillagerIndustries-Public/wiki/Professions)

Special Mechanics:
* Instead of an enclosed structure area, it creates a 20x20x20 block cube where villagers will gossip in.