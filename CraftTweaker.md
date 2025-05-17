### IEntityLivingBase Expansions
- `IEntityLivingBase#getBaublesItem(int slotIndex)` - Returns the ItemStack that's in baubles slot. Either an ItemStack with IBauble or null.
- `IEntityLivingBase#setBaublesItem(int slotIndex, IItemStack stack)` - Sets the ItemStack in that slot. Given stack needs to be a bauble item. Returns true if it succeeds
- `IEntityLivingBase#insertBaublesItem(IItemStack stack)` - Tries to insert the stack to player. It's akin to shift-right clicking item into a baubles slot. Returns the remaining stack that's not inserted. Can be the same stack or ItemStack#EMPTY.

NOTE: As of right now none of these would do anything if the entity is not a player.

### IPlayer Expansions
- `IPlayer#growBaubleSlot(string type, int amount)` - Grows bauble slots of type with the given amount.
- `IPlayer#shrinkBaubleSlot(string type, int amount)` - Shrinks bauble slots of type with the given amount.
- `IPlayer#setBaubleSlot(string type, int amount)` - Sets bauble slots of type specifically to given amount.
- `IPlayer#resetBaubleSlots()` - Sets bauble slots to default.

Note: type is something like `baubles:ring`

### IItemStack Expansions
- `IItemStack#getBaubleType()` - Returns the registry id of the bauble type or null if the stack isn't bauble.