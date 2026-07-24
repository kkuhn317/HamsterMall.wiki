# Event & Object Reference

Complete reference of all name prefixes, collision events, entities, and level-specific objects in Hamsterball. Compiled by decompiling every level init function and collision handler in the game binary.

## Name Prefixes

Add these to the start of a mesh object's name in Blender to change how the game renders it.

| Prefix | Effect |
|---|---|
| (none) | Normal geometry — standard rendering and collision |
| `O:` | Translucent — rendered with alpha blending |
| `T:` | Decal — rendered as a flat decal on top of other geometry |
| `N:` | Named event — visible geometry that also has a collision event. `N:GLASS` specifically enables glass/alpha-test rendering. |
| `E:` | Event — invisible trigger zone (no visible geometry) |

### Name Modifiers

Append these in parentheses to any mesh name:

| Modifier | Effect |
|---|---|
| `(NOSHADOW)` | Disables shadow casting for this mesh |
| `(WANTZ)` | Enables Z-buffer writing for this mesh |

Example: `WALLS(NOSHADOW)` = normal geometry that doesn't cast shadows.

> **Note:** Original game levels sometimes use an `S:` prefix (e.g. `S:WALLS`), but the game does not check for `S:` at all. It has no effect and can be omitted.

## Global Collision Events (All Levels)

These are checked by the game's global `DispatchCollisionEvents` and work on every level.

### E: Events (Invisible Triggers)

Place these on mesh planes. The mesh is invisible in-game. The blue side (normal) should face the direction the ball approaches from.

#### No parameters

| Name | Effect |
|---|---|
| `E:LIMIT` | Kill plane — ball breaks, respawns at nearest safe spot |
| `E:BREAK` | Shatters the ball |
| `E:JUMP` | Launches the ball upward |
| `E:DROPIN` | Plays a drop-in sound |
| `E:PIPEBONK` | Plays a pipe bonk sound, brief dizzy immunity |
| `E:POPOUT` | Plays a pop-out sound, brief dizzy immunity |
| `E:ZOOP` | Plays a zoop sound |

#### With XML parameters

Add XML tags to the name to set parameters:

| Name | Parameters | Example |
|---|---|---|
| `E:NODIZZY` | `<TIME>ms</TIME>` — duration of dizzy immunity | `E:NODIZZY <TIME>2000</TIME>` |
| `E:ACTION` | `<SCORE>value</SCORE>` — points awarded. `<ONCE>TRUE</ONCE>` — only triggers once. | `E:ACTION <SCORE>500</SCORE> <ONCE>TRUE</ONCE>` |
| `E:TRAJECTORY` | `<X>`, `<Y>`, `<Z>` — direction vector | `E:TRAJECTORY <X>1.0</X> <Y>0.0</Y> <Z>0.5</Z>` |
| `E:SAFESWITCH` | `(name)` — suffix for switch identification | `E:SAFESWITCH(door1)` |

### N: Events (Visible Geometry with Collision)

These are visible mesh objects that also trigger an event when the ball touches them.

| Name | Effect |
|---|---|
| `N:GOAL` | Triggers the goal — finishes the race, records time |
| `N:TARPIT` | Tar pit — stops the ball completely |
| `N:NOCONTROL` | Removes player control briefly |
| `N:MOUSETRAP` | Triggers a mouse trap |
| `N:GLASS` | Glass — rendered with alpha testing, ball collides with it |
| `N:SECRET` | Marks a secret as found |
| `N:UNLOCKSECRET` | Unlocks a secret arena |

## Global Ref Points (All Levels)

These are empty objects placed in the scene to spawn game entities. They work on every level.

| Name | Description |
|---|---|
| `START1-1` through `START4-1` | Player start positions |
| `START-DEBUG` | Debug start — in single player, ball spawns here instead of the normal start. Useful for testing. |
| `SAFESPOT` / `SAFEPOS` | Respawn checkpoint — single point where the ball respawns after breaking or falling off |
| `BADBALL` | Enemy 8-ball. Tags: `<CHASE>1</CHASE>`, `<HOME>x y z</HOME>`, `<SIZE>float</SIZE>`, `<SPINDISTANCE>float</SPINDISTANCE>` |
| `MOUSETRAP` | Mouse trap obstacle |
| `SECRET` | Secret area trigger |
| `UNLOCKSECRET` | Unlocks a secret arena |
| `FLAG01`–`FLAG18` | Decorative flags |
| `SMALLFLAG` | Small decorative flag |
| `BRIDGE` | Bridge object |

## Camera Objects

| Name | Description |
|---|---|
| `C:CameraLocus` | Camera path — either a tilted mesh or a parent of numbered child empties (`01`, `02`, `03`, etc.) |

If no camera path is present, the camera follows the player from behind.

## XML Tag Format

Some events support inline XML tags for parameters. These are added directly to the mesh object name in Blender.

Format: `EVENTNAME <TAGNAME>value</TAGNAME> <TAGNAME2>value2</TAGNAME2>`

The entire string (including tags) is stored as the meshbuffer name in the MESHWORLD file. HamsterMall preserves it through the glTF round-trip.

## Level-Specific Objects

The game has two types of level-specific code:

1. **Level init functions** — Run when a level loads. They scan the MESHWORLD ref points and meshbuffer names for specific object names, then create game entities from them.
2. **Per-level collision handlers** — Each level has its own collision dispatch that checks for specific event names before the global handler.

This means: **if you replace a level file, you get that level's object support.** A vacuum object placed in the Beginner Race won't work because Beginner's init function doesn't look for `VAC-IN`.

Levels are listed in game order:

### Warm-Up (level1)

No level-specific objects. Only global events.

### Beginner (levelcascade)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Bumper | `N:BUMPER1`–`N:BUMPER8` | Visible | Bounces ball. Numbered 1–8. |
| Sawblade alert | `E:ALERTSAW1` | Invisible | Alerts sawblade 1 |
| Sawblade alert | `E:ALERTSAW2` | Invisible | Alerts sawblade 2 |
| Branch path | `E:BRANCH(A)` | Invisible | Branch path A — teleports ball |
| Branch path | `E:BRANCH(B)` | Invisible | Branch path B — teleports ball, faster |
| Spinny | `N:SPINNY` | Visible | Adds ball to rotator |
| Sawteeth | `N:SAWTEETH` | Visible | Pushes ball with trajectory force |

Ref points: `SAWBLADE`, `SPINNY`, `E:BRANCH-POS01`–`E:BRANCH-POS05`, `E:BRANCH-VECTOR01`–`E:BRANCH-VECTOR05`

### Intermediate (level2)

No level-specific objects. Only global events.

### Dizzy (level3)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Swirl | `N:SWIRL` | Visible | Activates swirl |
| Water wheel | `N:WATERWHEEL` | Visible | Sets ball flag for water wheel interaction |
| Wheel embed | `N:WHEELEMBED` | Visible | Transforms ball position relative to wheel center |
| Tar bubble | `TarBubble` | Ref point | Tar bubble entity |

Ref points: `SWIRL`, `TIPPER`

### Tower (level4)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Catapult | `E:CATAPULTBOTTOM` | Invisible | Launches ball via catapult |
| Trapdoor | `N:TRAPDOOR` | Visible | Activates matching trapdoor |
| Trapdoor open | `E:OPENSESAME` | Invisible | Opens all trapdoors |
| Mace | `N:MACE` | Visible | Ball breaks if mace is active |
| Mace trigger | `E:MACETRIGGER` | Invisible | Activates all maces |
| Bite | `E:BITE` | Invisible | Resets a counter and sets timer |

Ref points: `CATAPULT`, `TRAPDOOR`, `MACE`, `TURRET`

### Up (levelup)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Vacuum | `VAC-IN` | Ref point | Vacuum intake. Paired with `VAC-OUT` and `VAC-VEC` ref points |
| Vacuum popout | `E:VACPOPOUT` | Invisible | Resizes ball, plays pop-out sound |
| Low inertia | `E:HELPINERTIA` | Invisible | Reduces ball inertia (easier control) |
| High inertia | `E:UNHELPINERTIA` | Invisible | Restores normal ball inertia |
| Speed cylinder | `N:SPEEDCYLINDER` | Visible | Plays collision sound |
| Extra time | `N:EXTRATIME` | Visible | Awards 500ms extra time (once per player) |

Ref points: `VAC-IN`, `VAC-OUT`, `VAC-VEC`, `TIMEBUTTON`

### Neon (leveldark)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Pegs | `E:PEGS` | Invisible | Increments peg counter (once per ball) |
| No pegs | `E:NOPEGS` | Invisible | Decrements peg counter (once per ball) |
| Trap pop | `E:TRAPPOP` | Invisible | Starts trap sound |
| Heat on | `E:HEATON` | Invisible | Adds ball to pendulum heat list |
| Heat off | `E:HEATOFF` | Invisible | Removes ball from heat list |
| Kill plane | `E:LIMIT` | Invisible | Kill plane (also removes from heat list) |

Neon also creates player light objects that follow each player.

### Expert (level5)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Bonk hammer call | `E:CALLHAMMER` | Invisible | Summons Bonk popup |
| Hammer chase | `E:HAMMERCHASE` | Invisible | Starts hammer chase |
| Sawblade alert 1 | `E:ALERTSAW1` | Invisible | Alerts sawblade 1 |
| Sawblade alert 2 | `E:ALERTSAW2` | Invisible | Alerts sawblade 2 |
| Sawblade activate 1 | `E:ACTIVATESAW1` | Invisible | Activates sawblade 1 |
| Sawblade activate 2 | `E:ACTIVATESAW2` | Invisible | Activates sawblade 2 |
| Alert judges | `E:ALERTJUDGES` | Invisible | Resets all judges |
| Score display | `E:SCORE` (prefix) | Invisible | Sets score display time. Suffix: number |
| Bell | `E:BELL` (prefix) | Invisible | Rings bell, awards 500ms extra time (once per player) |

Ref points: `BONKBASH`, `BONKPOPUP`, `SAWBLADE`, `JUDGE`, `BELL`

### Odd (level6)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Gravity change | `E:GRAVITY` | Invisible | Changes ball gravity. XML: `<TYPE>NORMAL</TYPE>`, `<TYPE>X</TYPE>`, or `<TYPE>Z</TYPE>` |
| Jump pipe 1 | `N:JUMPFIRST` | Visible | Teleports ball to `JUMPPIPE1` position |
| Jump pipe 2 | `N:JUMPSECOND` | Visible | Teleports ball to `JUMPPIPE2` position |
| Shrink | `E:SHRINK` | Invisible | Shrinks ball, moves to `SHRINKCENTER` |
| Grow sound | `E:GROWSOUND` | Invisible | Plays grow sound |
| Grow | `E:GROW` | Invisible | Grows ball back |
| Drop lift | `E:DROPLIFT` | Invisible | Drops a lift object |
| Pipe random | `E:PIPERANDOM` | Invisible | Random pipe teleport — sends ball to `PIPERANDOM1` or `PIPERANDOM2` |
| Directional kill | `E:LIMIT` | Invisible | Kill plane (only kills if gravity is normal) |
| X-gravity kill | `E:LIMITX` | Invisible | Kill plane (only kills if gravity is X-tilted) |
| Z-gravity kill | `E:LIMITZ` | Invisible | Kill plane (only kills if gravity is Z-flat) |
| Pipe 1 kill | `E:LIMITPIPE1` | Invisible | Kill plane (only kills if ball used pipe 1) |
| Pipe 2 kill | `E:LIMITPIPE2` | Invisible | Kill plane (only kills if ball used pipe 2) |
| Swallow | `E:SWALLOW` | Invisible | Sets swallow flag on ball |

Ref points: `LAUNCH01`, `LAUNCH02`, `LAUNCH03`, `LAUNCHPOINT`, `JUMPPIPE1`, `JUMPPIPE2`, `SHRINKCENTER`, `PIPERANDOM1`, `PIPERANDOM2`, `CHROMESHADOW`

### Wobbly (level7)

No level-specific objects. Only global events.

### Toob (level8)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Bumper | `N:BUMPER1`–`N:BUMPER8` | Visible | Bounces ball. Numbered 1–8. |
| Spinny | `N:SPINNY` | Visible | Adds ball to rotator |
| Sawteeth | `N:SAWTEETH` | Visible | Pushes ball with trajectory force |
| Sawblade alert | `E:ALERTSAW1` | Invisible | Alerts sawblade 1 |
| Sawblade alert | `E:ALERTSAW2` | Invisible | Alerts sawblade 2 |
| Branch path | `E:BRANCH(A)` | Invisible | Branch path A |
| Branch path | `E:BRANCH(B)` | Invisible | Branch path B, faster |

Ref points: `SAWBLADE`, `SPINNY`, `BLOCKDAWG1`, `BLOCKDAWG2`, `BLOCKDAWG3`

### Glass (levelglass)

No level-specific collision events. Level init marks all balls with a flag (glass-related rendering). Only global events.

### Sky (level9)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Magnifying glass | `MAGNIFYER` | Ref point | Spawns magnifying glass entity |
| Pillar | `PILLAR` | Ref point | Sky pillar object |
| Cloudscape | `CLOUDSCAPE` | Ref point | Cloudscape reference point |

Sky also modifies the camera projection (narrower FOV).

### Master (level10)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Bumper | `N:BUMPER1`–`N:BUMPER4` | Visible | Bounces ball. Numbered 1–4 (fewer than Beginner/Toob). |
| Tar bubble | `TarBubble` | Ref point | Tar bubble entity |

Master also removes rotators on easy difficulty.

### Impossible (levelimpossible)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Rotator | `ROTATOR` | Ref point | Swirl rotator entity |
| On rotator | `N:ONROTATOR` | Visible | Collision with rotator surface |
| Pendulum | `PENDULUM` | Ref point | Pendulum entity |
| Looper | `LOOPER` | Ref point | Looper entity |
| Big gear | `BIGGEAR` | Ref point | Big gear entity |
| On gear | `N:ONGEAR` | Visible | Collision with gear surface |
| Gear | `GEAR` | Ref point | Regular gear entity |

Ref points: `ROTATER`, `ROTATOR`, `PENDULUM`, `LOOPER`, `BIGGEAR`, `GEAR`

## Arena Levels

All arenas share a common collision handler that supports these events on every arena:

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Spinner | `N:SPINNER` | Visible | Adds ball to spinner rotator |
| Bumper | `N:BUMPER1`+ | Visible | Bounces ball (only on Arena-Beginner and Arena-Toob which collect them) |
| Launch | `E:LAUNCH` | Invisible | Launches ball to `LAUNCHPOINT` position, creates score particles |
| Bonk hammer | `E:CALLHAMMER` | Invisible | Summons Bonk popup |
| Hammer chase | `E:HAMMERCHASE` | Invisible | Starts hammer chase |
| Catapult | `E:CATAPULTBOTTOM` | Invisible | Launches ball via catapult |

### Arena-specific objects (from init functions):

| Arena | Extra Objects |
|---|---|
| Arena-WarmUp | None |
| Arena-Beginner | Bumpers (`N:BUMPER1`–`N:BUMPER4`) |
| Arena-Intermediate | None |
| Arena-Dizzy | Swirl mesh (loads `Level3-Swirl`) |
| Arena-Tower | None (but shared handler supports catapult) |
| Arena-Expert | None (but shared handler supports Bonk hammer) |
| Arena-Odd | None (but shared handler supports launch) |
| Arena-Toob | Bumpers (`N:BUMPER1`–`N:BUMPER5`) |
| Arena-Up | None |
| Arena-Sky | Pillars (`PILLAR`) |
| Arena-Wobbly | None |
| Arena-Master | None |
| Arena-Glass | None |
| Arena-Impossible | None |
| Arena-Neon | Player light objects |

Note: The shared arena collision handler supports Bonk hammer, catapult, and launch events on ALL arenas — even if the arena's init function doesn't explicitly set up those objects. If the ref points exist in the MESHWORLD file, the collision events will fire.

## Level File Names

| Race | File Name |
|---|---|
| Warm-Up | `level1` |
| Beginner | `levelcascade` |
| Intermediate | `level2` |
| Dizzy | `level3` |
| Tower | `level4` |
| Up | `levelup` |
| Neon | `leveldark` |
| Expert | `level5` |
| Odd | `level6` |
| Wobbly | `level7` |
| Toob | `level8` |
| Glass | `levelglass` |
| Sky | `level9` |
| Master | `level10` |
| Impossible | `levelimpossible` |

## Summary Table

Quick reference for which objects work on which levels:

| Object | Levels |
|---|---|
| BadBall (8-ball) | All levels |
| MouseTrap | All levels |
| Bumper | Beginner, Toob, Master, Arena-Beginner, Arena-Toob |
| Swirl | Dizzy, Arena-Dizzy |
| TarBubble | Dizzy, Master |
| Tipper | Dizzy |
| Catapult | Tower, all arenas |
| Trapdoor | Tower |
| Mace | Tower |
| Turret | Tower |
| Bonk (Hammer) | Expert, all arenas |
| Sawblade | Beginner, Expert |
| Judge | Expert |
| Bell | Expert |
| Branch path | Beginner, Toob |
| Spinny | Beginner, Toob |
| Sawteeth | Beginner, Toob |
| BlockDawg | Toob |
| Vacuum | Up |
| SpeedCylinder | Up |
| TimeButton | Up |
| Magnifying glass | Sky |
| Pillar | Sky, Arena-Sky |
| Cloudscape | Sky |
| Rotator | Impossible |
| Pendulum | Impossible, Neon (heat system) |
| Looper | Impossible |
| BigGear / Gear | Impossible |
| Gravity change | Odd |
| Shrink/Grow | Odd |
| Pipe random | Odd |
| Launch points | Odd, all arenas |
| ChromShadow | Odd |
| Pegs system | Neon |
| Glass ball flag | Glass |
| Spinner | All arenas |
