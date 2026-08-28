# World Settings and Timed Soulbinding

## Open the settings

An operator must hold any Soulbound Rune in the main hand, crouch, and use it. This opens **Soulbound Graves — World Settings** without commands, cheats, or experimental pack-setting APIs.

![The in-game Soulbound Graves world settings form, showing Timed Soulbinding, timer mode, post-recovery behavior, and memorial duration controls.](https://raw.githubusercontent.com/CharlesJGantt/Andys-Soulbound-Graves/main/images/world-settings.jpg)

_Operators configure timers and post-recovery grave behavior through an in-game form—no commands or experimental pack settings required._

## Defaults

| Setting | Default |
| --- | --- |
| Timed Soulbinding | Off |
| Timer mode | Owner online only |
| Post-recovery grave | Memorial |
| Timed memorial duration | 60 minutes |
| Recovery safety | Owner-bound |
| Navigation | Recovery Compass guidance |

The form records owner-recovery and coordinate-visibility preferences. Version 0.1.31 continues to enforce owner-bound recovery and compass-based navigation; retain those defaults for the initial release.

## Timed Soulbinding

When disabled, all protected graves remain recoverable indefinitely.

When enabled, the rune tier defines the new grave's window:

- Tier I: 20 minutes
- Tier II: 40 minutes
- Tier III: 60 minutes
- Tier IV: unlimited

The window is frozen into the grave record at creation. Later setting changes do not shorten an existing grave.

## Timer modes

### Owner online only

The timer accumulates only while that grave's owner is present. Closing the game or leaving the server does not consume the window. This is the default and safest timed mode.

### Whenever the world runs

The timer derives from world-running time. On a continuously running server, it can advance while the owner is offline.

## Warnings and expiry

The owner receives warnings around five minutes and one minute remaining. The held compass also displays the remaining time with escalating color.

Expiry does not erase items and does not remove the grave. It changes the remains to an expired state and pauses normal compass recovery.

## Wither Rose reanimation

1. Obtain a Wither Rose.
2. Return to and expose the expired skeleton.
3. Hold the Wither Rose and interact with the remains.
4. One rose is consumed and the Soulbinding is reactivated.
5. Hold the matching compass and interact again.

## Post-recovery configuration

Choose memorial, immediate removal, permanent, or timed memorial. The timed memorial slider accepts 5 to 1,440 minutes in five-minute steps.
