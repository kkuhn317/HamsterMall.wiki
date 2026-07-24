# Event Reference

This page lists all name prefixes, collision events, and entity types you can use when making levels.

## Name Prefixes

Add these to the start of a mesh object's name in Blender to change how the game renders it.

| Prefix | Effect |
|---|---|
| (none) | Normal geometry — standard rendering and collision |
| `O:` | Translucent — rendered with alpha blending (for glass, water surfaces, etc.) |
| `T:` | Decal — rendered as a flat decal on top of other geometry |
| `N:` | Named event — visible geometry that also has a collision event (see below). `N:GLASS` specifically enables glass/alpha-test rendering. |
| `E:` | Event — invisible trigger zone. The mesh itself is not rendered, but the ball triggers an event when it touches it. |

### Name Modifiers

Append these in parentheses to any mesh name:

| Modifier | Effect |
|---|---|
| `(NOSHADOW)` | Disables shadow casting for this mesh |
| `(WANTZ)` | Enables Z-buffer writing for this mesh |

Example: `WALLS(NOSHADOW)` = normal geometry that doesn't cast shadows.

> **Note:** Original game levels sometimes use an `S:` prefix (e.g. `S:WALLS`), but the game does not check for `S:` at all. It has no effect and can be omitted.

## E: Events (Invisible Triggers)

These are placed on mesh planes that the ball passes through. The mesh is invisible in-game. The blue side (normal) of the plane should face the direction the ball approaches from.

### No parameters

| Name | Effect |
|---|---|
| `E:LIMIT` | Kill plane — the ball breaks and respawns at the nearest safe spot |
| `E:BREAK` | Shatters the ball |
| `E:JUMP` | Launches the ball upward |
| `E:DROPIN` | Plays a drop-in sound |
| `E:PIPEBONK` | Plays a pipe bonk sound, grants brief dizzy immunity |
| `E:POPOUT` | Plays a pop-out sound, grants brief dizzy immunity |
| `E:ZOOP` | Plays a zoop sound |

### With XML parameters

Add XML tags to the name to set parameters:

| Name | Parameters | Example |
|---|---|---|
| `E:NODIZZY` | `<TIME>ms</TIME>` — duration of dizzy immunity | `E:NODIZZY <TIME>2000</TIME>` |
| `E:ACTION` | `<SCORE>value</SCORE>` — points awarded. `<ONCE>TRUE</ONCE>` — only triggers once. | `E:ACTION <SCORE>500</SCORE> <ONCE>TRUE</ONCE>` |
| `E:TRAJECTORY` | `<X>`, `<Y>`, `<Z>` — direction vector to modify ball trajectory | `E:TRAJECTORY <X>1.0</X> <Y>0.0</Y> <Z>0.5</Z>` |
| `E:SAFESWITCH` | `(name)` — suffix for switch identification | `E:SAFESWITCH(door1)` |

## N: Events (Visible Geometry with Collision)

These are visible mesh objects that also trigger an event when the ball touches them.

### Always available (work on all levels)

| Name | Effect |
|---|---|
| `N:GOAL` | Triggers the goal — finishes the race, records time |
| `N:TARPIT` | Tar pit — stops the ball completely |
| `N:NOCONTROL` | Removes player control briefly |
| `N:MOUSETRAP` | Triggers a mouse trap |
| `N:GLASS` | Glass — rendered with alpha testing, ball collides with it |
| `N:SECRET` | Marks a secret as found |
| `N:UNLOCKSECRET` | Unlocks a secret arena |

### Level-specific (only work on certain levels)

These events depend on which level slot you replace. Each level has its own collision handler that only checks for specific events.

| Name | Effect | Works on |
|---|---|---|
| `N:BUMPER1` | Bumper — bounces the ball away | Beginner (LevelCascade), Intermediate (Level2), Master (Level10), Arena-Beginner, Arena-Toob |

**Bumper numbering:** Use `N:BUMPER1`, `N:BUMPER2`, etc. The maximum number depends on the level's original bumper count. `N:BUMPER1` is always safe.

If an event doesn't work, try replacing a different level slot. See [Getting Started](Getting-Started) for the full list of level file names.

## Entity Ref Points

These are empty objects placed in the scene to spawn game entities. They are NOT collision events — they are spawn points read from the ref points section of the MESHWORLD file.

| Name | Description |
|---|---|
| `START1-1` | Player 1 start position |
| `START2-1` | Player 2 start position |
| `START3-1` | Player 3 start position |
| `START4-1` | Player 4 start position |
| `START-DEBUG` | Debug start position — in single player, the ball spawns here instead of the normal start. Useful for testing specific sections of a level. |
| `SAFESPOT` | Respawn checkpoint — single point where the ball respawns after breaking or falling off. The game finds the nearest one to the ball's last grounded position that is higher than the ball. |
| `SAFEPOS` | Alternative name for SAFESPOT (both work) |
| `BADBALL` | Enemy 8-ball. Works on all levels. Optional tags: `<CHASE>1</CHASE>`, `<HOME>x y z</HOME>`, `<SIZE>float</SIZE>`, `<SPINDISTANCE>float</SPINDISTANCE>` |
| `MOUSETRAP` | Mouse trap obstacle. Works on all levels. |
| `SECRET` | Secret area trigger |
| `UNLOCKSECRET` | Unlocks a secret arena |
| `FLAG01`–`FLAG18` | Decorative flags |
| `SMALLFLAG` | Small decorative flag |
| `BRIDGE` | Bridge object |
| `PLATFORM` | Platform entity |
| `ROTATER` | Swirl rotator (Impossible/Dizzy) |

## XML Tag Format

Some events support inline XML tags for parameters. These are added directly to the mesh object name in Blender.

Format: `EVENTNAME <TAGNAME>value</TAGNAME> <TAGNAME2>value2</TAGNAME2>`

The entire string (including tags) is stored as the meshbuffer name in the MESHWORLD file. HamsterMall preserves it through the glTF round-trip.

## Camera Objects

| Name | Description |
|---|---|
| `C:CameraLocus` | Camera path — either a tilted mesh or a parent of numbered child empties (`01`, `02`, `03`, etc.) |

If no camera path is present, the camera follows the player from behind (like 2-player mode).
