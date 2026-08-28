# Recovery Compass and Item Recovery

## Compass delivery

After the owner respawns from a protected death, the add-on creates a native `minecraft:recovery_compass`, renames it **Soulbound Recovery Compass**, and binds it to one grave. If it cannot be delivered immediately, the grave remains saved and delivery is retried on a later spawn rather than abandoning the inventory.

The compass lore identifies:

- Grave owner
- Death day
- Grave dimension
- Private grave and compass binding

## Guidance

Hold the compass in the selected hotbar slot. The action bar reports:

- Cardinal or diagonal horizontal direction
- Horizontal distance
- Whether the grave is above or below
- A cross-dimension warning when applicable
- Remaining Timed Soulbinding window
- Infinity for an untimed grave
- `EXPIRED` after a timed window lapses

Timer urgency is green above five minutes, amber within five minutes, and red within one minute.

## Excavation

The skeleton is intentionally buried. Return to the tombstone and dig through the coarse dirt covering the center burial line. The owner and operators may excavate the plot while the bound marker, sign, and grave data remain protected.

![An excavated Soulbound grave showing the prone skeleton that securely holds the player's stored inventory.](https://raw.githubusercontent.com/CharlesJGantt/Andys-Soulbound-Graves/main/images/exposed-remains.jpg)

_Dig through the grave plot to expose the prone skeleton—the remains are the protected inventory storage, not the tombstone._

## Restore the inventory

1. Expose the skeleton enough to interact with it.
2. Put that grave's Soulbound Recovery Compass in the main hand.
3. Interact with the remains.
4. If warned that the inventory is too full, clear enough space and try again.

The add-on verifies the owner and immutable compass/grave binding. A stolen or unrelated compass cannot open the grave.

Restoration favors original inventory positions. It refuses an unsafe overflow instead of dumping valuable possessions into the world. The compass is consumed and the record becomes recovered only after the full restoration succeeds.

## What returns

- Stored main inventory stacks
- Armor and equipment captured by the death transaction
- Off-hand contents
- The Soulbound Rune with one fewer use
- Custom names, lore, durability, and other supported ItemStack data retained by storage

Experience does not return from the skeleton.

## Expired remains

An expired grave still retains its inventory record. Hold a Wither Rose and interact with the skeleton to consume one rose and reanimate the Soulbinding. Then hold the matching compass and interact again to recover normally.

## After recovery

The physical grave follows the world's configured post-recovery mode: memorial, remove, permanent, or timed memorial. A recovered grave no longer contains bound possessions.
