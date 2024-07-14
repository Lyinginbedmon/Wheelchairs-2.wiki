Chairspace is an extradimensional storage utility used by Wheelchairs to hold entities in stasis until they are permitted to be returned to the world, usually in direct relation to an owner. One owner can have any number of entities in Chairspace at once, with discrete conditions and consequences for their respawning.

Most often entities are only stored in Chairspace for a brief instance, such as the time between the start and end of a teleport event, but other occasions can store them for longer. There is no limit to how long an entity can be stored in Chairspace and entities within do not have to be respawned in the same position or dimension from which they left. Some amount of movement is expected, in fact.

As the name suggests, Chairspace is used most commonly by wheelchairs, but is also used by walkers. Wheelchairs will store themselves when the owner dies, enters Spectator mode, or teleports. Walkers will store themselves when their user dies, enters Spectator mode, teleports, or logs out.

If an entity has an inventory when stored due to owner death, it is usually dropped on the ground where it disappeared. The exception to this is if the keepInventory game rule has been enabled.

# Conditions
Entities are stored in Chairspace under a certain condition, which determines when they are respawned.
* on_respawn 

Triggered when the owner respawns from death or using an End Portal.
* on_login

Triggered when the owner logs back into the world.
* on_finish_teleport

Triggered when the owner completes a teleport, either via an Ender Pearl or using an End Gateway.
* on_stop_flying

Triggered when the owner stops flying, usually by landing.

# Flags
Flags define an additional process to apply to the respawned entity, usually to restore the condition it had before it was stored.

* MOUNT

Attaches the owner to the entity, as long as they do not already have a vehicle.
* PARENT

Binds the entity to the owner, provided the entity is a [Parented Entity](https://github.com/Lyinginbedmon/Wheelchairs-2/wiki/Parented-Entities).
