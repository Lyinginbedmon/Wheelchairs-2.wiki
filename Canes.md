![A player with a dark oak cane with a skeleton skull handle](https://github.com/Lyinginbedmon/Wheelchairs-2/assets/7865059/7bb39c54-44e6-42ac-aca4-156481365400)

Canes are very similar to crutches, in that they are cosmetic items with adjustments to biped animation and are preserved when the owner dies. They have a wide variety of primary materials as well as handles, perfect for accessorising.

# Crafting
![Crafting of an oak cane with a bone handle](https://github.com/Lyinginbedmon/Wheelchairs-2/assets/7865059/29922dec-6861-42d7-8935-1521db6d5c7a)

Canes are crafted using a stick, a stripped log of any vanilla type, and an appropriate handle ingredient.

Currently-available handle options:
* Buttons of all vanilla wood types
* Bone
* Iron, copper, or gold ingots
* Skeleton or Wither Skeleton skulls

The exact recipe for what items result in what handle can be modified with a recipe datapack like any other. The arrangement of the cane crafting recipe cannot be changed, but the log ingredient can be altered similarly.

# Sword canes

A cane with the Hollowed enchantment can be used to store an item to retrieve at a later point by shift+right-clicking the cane itself. This is done by crafting the cane together with the desired item, as long as the item meets the conditions set by the server config (see below). When a stored item is retrieved, it replaces the cane in your held item slot, and the cane is placed either in the opposite hand or in your inventory if necessary.

The server config provides the following possible settings for what can go inside a cane, in the SwordCaneFilter entry:
* ENCHANT (default) - Only items with the Slim enchantment, which is only applicable to swords and incurs a -2 damage penalty
* ALLOW_LIST - Only items with the `cane_filter` item tag (which includes all vanilla swords by default)
* DENY_LIST - Only items without the `cane_filter` item tag