# Grave Styles and Management

## Tombstone materials

Each grave receives one deterministic material:

- Stone
- Deepslate
- Diorite

The stepped shape carries a recessed inscription panel, small rune bands, carved `RIP`, and a Soul Lantern above it.

## Inscription palettes

Each material combines with one of eight two-color rune treatments:

- Cyan and violet
- Violet and gold
- Green and cyan
- Red and white
- Magenta and aqua
- Blue and amber
- Orange and pale cyan
- White and crimson

Three materials × eight inscription palettes produce 24 visual combinations. The runes are faintly emissive; `RIP` is deliberately non-emissive and dark enough to look etched into the stone.

## Remains appearances

The prone skeleton uses Minecraft-style proportions and may appear clean, weathered, or ancient. It lies with the skull nearest the tombstone and feet toward the sign. The variant is visual only; every version uses the same protected storage behavior.

## Standard and Vibrant Visuals

Standard graphics uses the color textures directly and keeps every grave readable. Vibrant Visuals uses the included PBR material maps to add surface depth, roughness response, and restrained rune glow. Vibrant Visuals improves the presentation but is not required for gameplay.

## Public identification

Look at a tombstone from within about six blocks to see its owner, death day, and whether possessions remain bound or were recovered. Identification is public; recovery access is not.

## Protection

- Non-owners cannot break a bound grave.
- Owners and operators may excavate the burial plot.
- The tombstone remains protected while possessions are bound.
- The foot sign cannot be edited while the grave stands.
- Remains cannot be harvested while they still contain possessions.

## Grave menu

The owner or an operator can crouch-interact with the tombstone to open the menu.

- **View Information:** owner, death day, state, ID, dimension, location, and recovery status
- **Remove Grave:** available only after possessions are recovered and the grave can be unlocked
- **Cancel:** closes without changes

![The protected Soulbound Grave management form showing the grave owner, death day, bound state, grave identity, information button, and disabled removal action.](https://raw.githubusercontent.com/CharlesJGantt/Andys-Soulbound-Graves/main/images/grave-management.jpg)

_The owner or an operator can inspect a grave, but the removal action stays locked while possessions remain bound._

Once an emptied grave is unlocked, the tombstone can be dismantled normally. Striking emptied, unlocked remains reduces them to five Bones.

## Post-recovery modes

| Mode | Result |
| --- | --- |
| Memorial | Leave the recovered marker standing; default |
| Remove | Dismantle immediately after verified recovery |
| Permanent | Leave the marker until intentionally managed |
| Timed Memorial | Leave it for the configured 5–1,440 minutes, then clear it |

Post-recovery cleanup runs only after the inventory recovery transition has been saved.
