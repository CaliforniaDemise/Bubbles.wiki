They're stuffs like body, ring, charm or whatever.

As of right now, you can't do jack shit about bauble types because they don't have anything you can modify to begin with.
Though you can turn non-bauble items into bauble, or change bauble type of items, and add custom bauble types.

### Custom Bauble Items
Let's say for example you want to make Dirt Block, Stone and all items in gemDiamond and ingotGold ore dictionary a charm,
You will need to create .json file into `config/baubles/types/baubles/charm.json`. And inside that file you need to write:
```
{
   "items": [ "minecraft:dirt", "minecraft:stone" ],
   "ores": [ "gemDiamond, "ingotGold" ]
}
```
Also if item has functionality which does stuff every tick when it's in inventory, armor or on your hand you can set it to do it in baubles inventory too. If item does it when it's in armor slot `modid:item#A`, or when it's in inventory `moid:item#I`, or when it's in your inventory or hand `modid:item#P`. You can stack them like `modid:item#AIP`.

That's basically it. You can do `minecraft:coal:1` for specific metadata and use `*` to specify all items with that registry name too, by default it only sets to item with metadata of 0 and no, it doesn't support NBTs.
If you want to change it to anything other than `baubles:charm`, you can just do `config/baubles/types/<modid>/<name>.json`.
For other types, look below.

### Custom Slots
You just need to create a file in `config/baubles/types/custom/<name>.json`. `name` can be anything in ASCII really.
There isn't much difference except you can set sorting order with "order" key like `order: 100`. By default it's zero which means all custom ones will be on top of the default ones and they will sort based by the registration order. For example to create a slot that's called amonga, you need to create a json file named `amonga.json` which is like this:
```
{
   "order": 31,
   "items": [ "minecraft:mob_spawner", "minecraft:structure_void" ],
   "ores": [ "plankWood", "logWood" ]
}
```
And then you need to set localization key .lang file inside resource pack, though I suggest resource loader or GroovyScript resources.

`baubles.type.amonga=Amonga`

It needs texture too, the files path should be: `baubles/textures/gui/slots/amonga.png`

### Default Types
Here you can see the list of default bauble types.
```
Name      Registry Id       Order
Amulet  | baubles:amulet  | 100
Ring    | baubles:ring    | 200
Belt    | baubles:belt    | 300
Trinket | baubles:trinket | 400
Head    | baubles:head    | 500
Body    | baubles:body    | 600
Charm   | baubles:charm   | 700
```