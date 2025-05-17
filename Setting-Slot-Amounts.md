There're various way to change slot amounts both statically and dynamically.

### Changing Default Slot Amount
If you want to change default slot amounts of player you need to put .json file in config (`config/baubles/entities/minecraft/player.json`)
Here's an example:
```
{
   "baubles:amulet": 1,
   "baubles:ring": 2,
   "baubles:charm": 4,
   "body": 2, # Yes, you can omit namespace if the namespace is baubles.
}
```
This example sets players starting slots to an amulet, a ring, 4 charm and 2 body slots.

NOTE: Considering custom bauble types are called `bauble:<name>` you can omit namespace from them too.

NOTE 2: You can get bauble type ids [here](https://github.com/CaliforniaDemise/Bubbles/wiki/Modifying-and-Creating-Bauble-Types#default-types).

NOTE 3: As of right now you can't change Bauble amounts of entities, it's an unfinished feature which will likely get implemented in 2.4.7 or 2.4.8.

### Dynamically Changing Slots
You can change them with commands or CraftTweaker or GroovyScript. Be sure to not change slot amounts in stuffs that can be repeated, like tick events or right click events. Use GameStages, advancement event or anything that only happens once.

#### Command
`/baubles slots grow/shrink/set <player> <bauble type> <amount>`
grow increments, shrink decrements and set sets the slot amount of the given type.

To reset slots to default you can use `/baubles slots reset <player>`

#### Other
For GrS and CrT support please see their respective page.