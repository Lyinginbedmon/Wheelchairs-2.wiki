# Open Wheelchair Inventory

**Default value**: C

If a wheelchair is equipped with an enabling upgrade (specifically the Storage, Placer, or Handles upgrades), or the player is looking at a walker with a chest, this key allows them to open the corresponding inventory screen. This is unlike the inventory screens of other vehicles, as it allows the user to retain access to their own inventory screen, including its crafting grid.

# Toggle dismount locking

**Default value**: X

Dismount locking is a special feature that is not unique to wheelchairs. A client-side config determines its default state (ON or OFF), and whilst turned on will prevent the player from dismounting their vehicle when sneaking as they otherwise would. This allows for shift+rclick interacts to be performed without leaving the vehicle, as well as to avoid falling off of ledges in the case of wheelchairs. The state of this feature is announced to the client in chat whenever it is changed as well as when the player first logs in to a given world, and is not persistent.