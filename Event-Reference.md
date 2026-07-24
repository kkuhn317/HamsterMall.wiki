# Event Reference

This page lists all event name prefixes and collision events the game recognizes in MESHWORLD meshbuffer names and ref point names.

## Meshbuffer Name Prefixes

These prefixes are checked by the game when loading the MESHWORLD file. They set render flags on the meshbuffer.

| Prefix | Field Set | Effect |
|---|---|---|
| `O:` | +0x862 | Translucent rendering (alpha blend) |
| `T:` | +0x85F | Decal rendering |
| `N:GLASS` | +0x218 | Glass rendering (alpha test) |
| `E:` | +0x863 | Event trigger (invisible geometry) |
| `(NOSHADOW)` | +0x85E | Disables shadow casting |
| `(WANTZ)` | +0x861 | Enables Z-buffer writing |

These can be combined. For example: `WALLS(NOSHADOW)` renders as normal geometry without shadows.

> **Note:** Original game levels sometimes use an `S:` prefix (e.g. `S:WALLS`), but the game does not check for `S:` at all. It has no effect and can be omitted.

## Collision Events (Global)

These events are checked in `DispatchCollisionEvents` (0x0040C5D0) and work on ALL levels. They are triggered when the ball touches a meshbuffer with the matching name.

### Exact Match Events

The game uses `__stricmp` (case-insensitive exact match) for these. The name must match exactly (Blender suffixes like `.001` are stripped by HamsterMall during export).

| Event Name | Effect |
|---|---|
| `E:LIMIT` | Kill plane. Respawns ball at last checkpoint. Sets ball+0x1DA=0, ball+0x2E9=1. |
| `E:BREAK` | Shatters the ball (calls vtable[8]). |
| `E:JUMP` | Launches ball upward. Sets vertical velocity, grants 200ms dizzy immunity. |
| `N:GOAL` | Triggers goal reached. Plays "Goal!" music, records finish time. |
| `N:WATER` | Water zone. Slows ball, sets water flag. |
| `N:TARPIT` | Tar pit. Stops ball completely, plays tar sound. |
| `N:NOCONTROL` | Removes player control for 10 frames. |
| `N:MOUSETRAP` | Mouse trap collision. Plays sound and triggers trap. |

### Prefix Match Events

These use `__strnicmp` (case-insensitive prefix match), so additional text after the prefix is allowed.

| Event Prefix | Min Length | Effect |
|---|---|---|
| `N:SECRET` | 8 | Marks a secret as found via `Rotator_MarkTriggered`. |
| `N:UNLOCKSECRET` | 14 | Unlocks a secret arena via `CheckArenaUnlock`. |
| `E:NODIZZY` | 9 | Grants temporary dizzy immunity. Reads `<TIME>ms</TIME>` XML tag for duration. |
| `E:SAFESWITCH` | 12 | Switches ball to safe state. Reads `(text)` suffix for switch name. |
| `E:ACTION` | 8 | Custom action. Reads `<ONCE>TRUE</ONCE>` and `<SCORE>value</SCORE>` XML tags. |
| `E:TRAJECTORY` | 12 | Modifies ball trajectory. Reads `<X>`, `<Y>`, `<Z>` XML tags for direction vector. |
| `E:DROPIN` | 7 | Drop-in sound trigger. Checks trajectory vector magnitude before playing. |
| `E:PIPEBONK` | 9 | Pipe bonk sound. Plays directional sound, 100ms dizzy immunity. |
| `E:POPOUT` | 7 | Pop-out sound. Plays sound channel, 100ms dizzy immunity. |
| `E:ZOOP` | 6 | Zoop sound. Plays sound channel. |

## Per-Level Events

Some events are level-specific. Each level's collision handler (vtable[29]) checks for its own set of events BEFORE calling the global `DispatchCollisionEvents`. This means:

- An event that works on one level may not work on another
- The original level file determines which events are available
- If you replace a level file, you get that level's event set

### Known Level-Specific Events

| Level | Exclusive Events |
|---|---|
| Beginner (LevelCascade) | `N:BUMPER1` through `N:BUMPER4` |
| Toob (Level8) | `N:BUMPER1` through `N:BUMPER5` |
| Tower (Level4) | Bridge, Tipper, Turret objects |
| Dizzy (Level3) | Swirl rotators |
| Impossible (LevelImpossible) | Rotators, Pendulums, Loopers, Gears |

### Bumper Numbering

`N:BUMPER` uses a `%d` format string, so it must be numbered: `N:BUMPER1`, `N:BUMPER2`, etc. The maximum number depends on the level's original bumper count. `N:BUMPER1` is always safe.

## Ref Point Types (Section 1)

These are entity spawn points, not collision events. They are read from Section 1 of the MESHWORLD file.

| Name | Description |
|---|---|
| `START1-1` | Player 1 start (numbering: player-difficulty) |
| `START2-1` | Player 2 start |
| `START3-1` | Player 3 start |
| `START4-1` | Player 4 start |
| `SAFESPOT` | Respawn checkpoint |
| `BADBALL` | Enemy ball (8-ball). Supports `<CHASE>`, `<HOME>`, `<SIZE>`, `<SPINDISTANCE>` tags |
| `MOUSETRAP` | Mouse trap obstacle |
| `SECRET` | Secret area trigger |
| `UNLOCKSECRET` | Secret arena unlock |
| `FLAG01`-`FLAG18` | Decorative flags |
| `SMALLFLAG` | Small decorative flag |
| `BRIDGE` | Bridge object |
| `PLATFORM` | Platform entity |
| `SAFESPOT` | Safe respawn point |
| `ROTATER` | Swirl rotator (Impossible/Dizzy) |

## XML Tag Format

Some events support inline XML tags for parameters. These are parsed from the meshbuffer name string using `MWParser_ReadTag`.

Format: `E:EVENTNAME <TAGNAME>value</TAGNAME> <TAGNAME2>value2</TAGNAME2>`

Example: `E:NODIZZY <TIME>2000</TIME>`
Example: `E:ACTION <SCORE>500</SCORE> <ONCE>TRUE</ONCE>`
Example: `E:TRAJECTORY <X>1.0</X> <Y>0.0</Y> <Z>0.5</Z>`

The entire string (including tags) is stored as the meshbuffer name in the MESHWORLD file.
