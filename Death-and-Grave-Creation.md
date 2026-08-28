# Death and Grave Creation

## The protected transaction

A qualifying death follows a safety-first sequence:

1. The add-on confirms a usable rune was observed in the off-hand immediately before death.
2. It records the owner, death location, dimension, day, rune tier, and inventory-slot plan.
3. It correlates the item entities produced by that specific death.
4. It chooses a valid nearby grave orientation and environment treatment.
5. It stages every captured item inside the grave-remains inventory.
6. It verifies the staged stacks against the captured drops.
7. It removes the correlated loose drops.
8. It spends one rune use and stores the updated rune with the possessions.
9. It commits the physical grave and queues its Recovery Compass.

The design avoids sweeping up unrelated nearby ground items. A failure should leave recoverable evidence rather than pretending an incomplete grave succeeded.

## Physical layout

The canonical grave is a rotating 1 × 3 burial plot:

- Tombstone and Soul Lantern at the head
- Skeleton skull nearest the tombstone
- Skeleton feet toward the protected sign
- Coarse dirt above the burial chamber
- Floor beneath the remains
- Flowers or dimension-appropriate flora beside the plot where valid

The body begins buried one block below the plot. The tombstone is the marker; the remains entity is the storage.

## Multiple deaths

Each protected death receives its own grave ID, stored record, and compass binding. A newer grave does not overwrite an older unrecovered grave. The current record limit is 64 active graves per owner.

Keep multiple compasses organized by reading their owner, death day, and binding lore.

## Environment behavior

### Overworld

The add-on uses ordinary flowers and an oak sign when placement permits.

### Nether

Fungi or mushrooms replace flowers and a crimson sign replaces oak so the dressing fits the dimension and avoids flammable wood.

### End

The marker remains recognizable, but no flowers are placed.

### Submerged deaths

The add-on searches downward for a suitable floor, places the grave on the bed, omits flowers, and creates a dry sealed burial chamber around the skeleton.

### Lava deaths

Only Tier IV qualifies. The grave builds a solid dimension-appropriate vault—stone in the Overworld, netherrack in the Nether, or end stone in the End—then carves the burial space back out. Tiers I–III follow vanilla loss in lava.

### Void deaths

Void deaths are deliberately refused. Items disappear before a dependable physical transaction can finish, so the add-on reports ordinary vanilla loss instead of promising unreliable protection.

## Experience

The grave stores inventory ItemStacks, armor, and off-hand contents. Experience is not stored and follows normal Minecraft death behavior.
