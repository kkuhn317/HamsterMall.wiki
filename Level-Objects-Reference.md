# Level Objects Reference

Complete reference of all level-specific objects, entities, and collision events in Hamsterball. This page was compiled by decompiling every level init function and collision handler in the game binary.

## How Level-Specific Objects Work

The game has two types of level-specific code:

1. **Level init functions** (`Scene_LoadLevel*`) — These run when a level loads. They scan the MESHWORLD ref points and meshbuffer names for specific object names, then create game entities from them (e.g. Magnifier, Vacuum, Sawblade, Rotator).

2. **Per-level collision handlers** — Each level has its own collision dispatch function that checks for specific event names BEFORE the global `DispatchCollisionEvents`. If a level doesn't have its own handler, only global events work.

This means: **if you replace a level file, you get that level's object support.** A vacuum object placed in the Beginner Race won't work because Beginner's init function doesn't look for `VAC-IN`.

## Global Objects (All Levels)

These are spawned by `Board_Setup` and work on every level:

| Ref Point | Description |
|---|---|
| `START1-1` through `START4-1` | Player start positions |
| `START-DEBUG` | Debug start (single player only, overrides normal start) |
| `SAFESPOT` / `SAFEPOS` | Respawn checkpoint (single point) |
| `BADBALL` | Enemy 8-ball. Tags: `<CHASE>`, `<HOME>`, `<SIZE>`, `<SPINDISTANCE>` |
| `MOUSETRAP` | Mouse trap obstacle |
| `SECRET` | Secret area trigger |
| `UNLOCKSECRET` | Unlocks a secret arena |
| `FLAG01`–`FLAG18` | Decorative flags |
| `SMALLFLAG` | Small decorative flag |
| `BRIDGE` | Bridge object |

## Global Collision Events (All Levels)

These are checked by the global `DispatchCollisionEvents` and work on every level:

| Event | Type | Effect |
|---|---|---|
| `E:LIMIT` | Invisible | Kill plane — ball breaks, respawns at nearest safe spot |
| `E:BREAK` | Invisible | Shatters the ball |
| `E:JUMP` | Invisible | Launches ball upward, 200ms dizzy immunity |
| `E:DROPIN` | Invisible | Drop-in sound |
| `E:PIPEBONK` | Invisible | Pipe bonk sound, 100ms dizzy immunity |
| `E:POPOUT` | Invisible | Pop-out sound, 100ms dizzy immunity |
| `E:ZOOP` | Invisible | Zoop sound |
| `E:NODIZZY` | Invisible | Dizzy immunity. XML: `<TIME>ms</TIME>` |
| `E:ACTION` | Invisible | Custom action. XML: `<SCORE>`, `<ONCE>TRUE</ONCE>` |
| `E:TRAJECTORY` | Invisible | Trajectory modifier. XML: `<X>`, `<Y>`, `<Z>` |
| `E:SAFESWITCH` | Invisible | Switches ball to safe state. Suffix: `(name)` |
| `N:GOAL` | Visible | Goal trigger |
| `N:TARPIT` | Visible | Tar pit — stops ball |
| `N:NOCONTROL` | Visible | Removes player control briefly |
| `N:MOUSETRAP` | Visible | Triggers mouse trap collision |
| `N:GLASS` | Visible | Glass rendering (alpha test) |
| `N:SECRET` | Visible | Marks secret as found |
| `N:UNLOCKSECRET` | Visible | Unlocks secret arena |

## Level-Specific Objects by Level

### Warm-Up (Level1)

No level-specific objects. Only global events.

### Beginner (LevelCascade)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Bumper | `N:BUMPER1`–`N:BUMPER8` | Visible | Bounces ball. Numbered 1–8. |
| Sawblade alert | `E:ALERTSAW1` | Invisible | Alerts sawblade 1 (Pipsqueak+ difficulty) |
| Sawblade alert | `E:ALERTSAW2` | Invisible | Alerts sawblade 2 (Pipsqueak+ difficulty) |
| Branch path | `E:BRANCH(A)` | Invisible | Branch path A — teleports ball (Pipsqueak+ difficulty) |
| Branch path | `E:BRANCH(B)` | Invisible | Branch path B — teleports ball, faster (Pipsqueak+ difficulty) |
| Spinny | `N:SPINNY` | Visible | Adds ball to rotator |
| Sawteeth | `N:SAWTEETH` | Visible | Pushes ball with trajectory force |

**Ref points used:** `SAWBLADE`, `E:BRANCH-POS01` through `E:BRANCH-POS05`, `E:BRANCH-VECTOR01` through `E:BRANCH-VECTOR05`, `SPINNY`

### Intermediate (Level2)

No level-specific objects. Only global events. (Simple level — just loads and plays.)

### Dizzy (Level3)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Swirl | `N:SWIRL` | Visible | Activates swirl — sets ball flag |
| Water wheel | `N:WATERWHEEL` | Visible | Sets ball flag for water wheel interaction |
| Wheel embed | `N:WHEELEMBED` | Visible | Transforms ball position relative to wheel center, removes control briefly |
| Tar bubble | `TarBubble` | Ref point | Tar bubble entity (collected during level load) |

**Ref points used:** `SWIRL`, `TIPPER`

### Tower (Level4)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Catapult | `E:CATAPULTBOTTOM` | Invisible | Launches ball via catapult (1000ms no-control) |
| Trapdoor | `N:TRAPDOOR` | Visible | Activates matching trapdoor |
| Trapdoor open | `E:OPENSESAME` | Invisible | Opens all trapdoors |
| Mace | `N:MACE` | Visible | Ball breaks if mace is active and not already triggered |
| Mace trigger | `E:MACETRIGGER` | Invisible | Activates all maces |
| Bite | `E:BITE` | Invisible | Resets a counter and sets timer |

**Ref points used:** `CATAPULT`, `TRAPDOOR`, `MACE`, `TURRET`

### Expert (Level5)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Bonk hammer call | `E:CALLHAMMER` | Invisible | Summons Bonk popup (Pipsqueak+ difficulty) |
| Hammer chase | `E:HAMMERCHASE` | Invisible | Starts hammer chase (Pipsqueak+ difficulty) |
| Sawblade alert 1 | `E:ALERTSAW1` | Invisible | Alerts sawblade 1 (Pipsqueak+ difficulty) |
| Sawblade alert 2 | `E:ALERTSAW2` | Invisible | Alerts sawblade 2 (Pipsqueak+ difficulty) |
| Sawblade activate 1 | `E:ACTIVATESAW1` | Invisible | Activates sawblade 1 (Pipsqueak+ difficulty) |
| Sawblade activate 2 | `E:ACTIVATESAW2` | Invisible | Activates sawblade 2 (Pipsqueak+ difficulty) |
| Alert judges | `E:ALERTJUDGES` | Invisible | Resets all judges |
| Score display | `E:SCORE` (prefix) | Invisible | Sets score display time. Suffix: number |
| Bell | `E:BELL` (prefix) | Invisible | Rings bell, awards 500ms extra time (once per player) |
| Jump | `E:JUMP` | Invisible | Jump pad (same as global, but handled locally too) |

**Ref points used:** `BONKBASH`, `BONKPOPUP`, `SAWBLADE`, `JUDGE`, `BELL`

### Odd (Level6)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Gravity change | `E:GRAVITY` | Invisible | Changes ball gravity. XML: `<TYPE>NORMAL</TYPE>`, `<TYPE>X</TYPE>`, or `<TYPE>Z</TYPE>` |
| Jump pipe 1 | `N:JUMPFIRST` | Visible | Teleports ball to `JUMPPIPE1` position |
| Jump pipe 2 | `N:JUMPSECOND` | Visible | Teleports ball to `JUMPPIPE2` position |
| Shrink | `E:SHRINK` | Invisible | Shrinks ball, moves to `SHRINKCENTER` |
| Grow sound | `E:GROWSOUND` | Invisible | Plays grow sound (cooldown) |
| Grow | `E:GROW` | Invisible | Grows ball back |
| Drop lift | `E:DROPLIFT` | Invisible | Drops a lift object |
| Pipe random | `E:PIPERANDOM` | Invisible | Random pipe teleport — sends ball to `PIPERANDOM1` or `PIPERANDOM2` |
| Directional kill | `E:LIMIT` | Invisible | Kill plane (only kills if gravity is normal) |
| X-gravity kill | `E:LIMITX` | Invisible | Kill plane (only kills if gravity is X-tilted) |
| Z-gravity kill | `E:LIMITZ` | Invisible | Kill plane (only kills if gravity is Z-flat) |
| Pipe 1 kill | `E:LIMITPIPE1` | Invisible | Kill plane (only kills if ball used pipe 1) |
| Pipe 2 kill | `E:LIMITPIPE2` | Invisible | Kill plane (only kills if ball used pipe 2) |
| Swallow | `E:SWALLOW` | Invisible | Sets swallow flag on ball |

**Ref points used:** `LAUNCH01`, `LAUNCH02`, `LAUNCH03`, `LAUNCHPOINT`, `JUMPPIPE1`, `JUMPPIPE2`, `SHRINKCENTER`, `PIPERANDOM1`, `PIPERANDOM2`, `CHROMESHADOW`

### Toob (Level8)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Bumper | `N:BUMPER1`–`N:BUMPER8` | Visible | Bounces ball. Numbered 1–8. |
| Spinny | `N:SPINNY` | Visible | Adds ball to rotator |
| Sawteeth | `N:SAWTEETH` | Visible | Pushes ball with trajectory force |
| Sawblade alert | `E:ALERTSAW1` | Invisible | Alerts sawblade (Pipsqueak+ difficulty) |
| Sawblade alert | `E:ALERTSAW2` | Invisible | Alerts sawblade 2 (Pipsqueak+ difficulty) |
| Branch path | `E:BRANCH(A)` | Invisible | Branch path A (Pipsqueak+ difficulty) |
| Branch path | `E:BRANCH(B)` | Invisible | Branch path B, faster (Pipsqueak+ difficulty) |

**Ref points used:** `SAWBLADE`, `SPINNY`, `BLOCKDAWG1`, `BLOCKDAWG2`, `BLOCKDAWG3`

### Up (LevelUp)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Vacuum | `VAC-IN` | Ref point | Vacuum intake point. Paired with `VAC-OUT` and `VAC-VEC` ref points |
| Vacuum popout | `E:VACPOPOUT` | Invisible | Resizes ball, plays pop-out sound |
| Low inertia | `E:HELPINERTIA` | Invisible | Reduces ball inertia (easier control) |
| High inertia | `E:UNHELPINERTIA` | Invisible | Restores normal ball inertia |
| Speed cylinder | `N:SPEEDCYLINDER` | Visible | Plays collision sound |
| Extra time | `N:EXTRATIME` | Visible | Awards 500ms extra time (once per player) |

**Ref points used:** `VAC-IN`, `VAC-OUT`, `VAC-VEC`, `TIMEBUTTON`

### Sky (Level9)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Magnifying glass | `MAGNIFYER` | Ref point | Spawns magnifying glass entity (Pipsqueak+ difficulty) |
| Pillar | `PILLAR` | Ref point | Sky pillar object (collected during level load) |
| Cloudscape | `CLOUDSCAPE` | Ref point | Cloudscape reference point |

**Note:** Sky also modifies the camera projection (narrower FOV).

### Wobbly (Level7)

No level-specific objects. Only global events.

### Neon (LevelDark)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Pegs | `E:PEGS` | Invisible | Increments peg counter (once per ball) |
| No pegs | `E:NOPEGS` | Invisible | Decrements peg counter (once per ball) |
| Trap pop | `E:TRAPPOP` | Invisible | Starts trap sound (Pipsqueak+ difficulty) |
| Heat on | `E:HEATON` | Invisible | Adds ball to pendulum heat list (Pipsqueak+ difficulty) |
| Heat off | `E:HEATOFF` | Invisible | Removes ball from heat list (Pipsqueak+ difficulty) |
| Kill plane | `E:LIMIT` | Invisible | Kill plane (also removes from heat list, Pipsqueak+ difficulty) |

**Note:** Neon also creates player light objects (SceneObject) that follow each player.

### Glass (LevelGlass)

No level-specific collision events. Level init marks all balls with a flag (likely glass-related rendering). Only global events.

### Master (Level10)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Bumper | `N:BUMPER1`–`N:BUMPER4` | Visible | Bounces ball. Numbered 1–4 (fewer than Beginner/Toob). |
| Tar bubble | `TarBubble` | Ref point | Tar bubble entity (same as Dizzy) |

**Note:** Master also removes rotators on Pipsqueak difficulty and has special logic for `TarBubble` objects.

### Impossible (LevelImpossible)

| Object/Event | Name | Type | Effect |
|---|---|---|---|
| Rotator | `ROTATOR` | Ref point | Swirl rotator entity |
| On rotator | `N:ONROTATOR` | Visible | Collision with rotator surface |
| Pendulum | `PENDULUM` | Ref point | Pendulum entity |
| Looper | `LOOPER` | Ref point | Looper entity |
| Big gear | `BIGGEAR` | Ref point | Big gear entity |
| On gear | `N:ONGEAR` | Visible | Collision with gear surface |
| Gear | `GEAR` | Ref point | Regular gear entity |

**Ref points used:** `ROTATER`, `ROTATOR`, `PENDULUM`, `LOOPER`, `BIGGEAR`, `GEAR`

## Arena Levels

Arena levels use a shared collision handler (`HandleArenaCollisionEvents`) plus their own init functions. Arena-specific objects:

| Arena | Objects Supported |
|---|---|
| Arena-WarmUp | No special objects |
| Arena-Beginner | Bumpers (`N:BUMPER1`+) |
| Arena-Intermediate | No special objects |
| Arena-Dizzy | No special objects |
| Arena-Tower | No special objects |
| Arena-Expert | No special objects |
| Arena-Odd | No special objects |
| Arena-Toob | Bumpers (`N:BUMPER1`+) |
| Arena-Up | No special objects |
| Arena-Sky | No special objects |
| Arena-Wobbly | No special objects |
| Arena-Master | No special objects |
| Arena-Glass | No special objects |
| Arena-Impossible | No special objects |
| Arena-Neon | No special objects |

## Level File Names

Use these names when replacing level files in the Hamsterball `levels/` folder:

| Race | File Name |
|---|---|
| Warm-Up | `level1` |
| Beginner | `levelcascade` |
| Intermediate | `level2` |
| Dizzy | `level3` |
| Tower | `level4` |
| Expert | `level5` |
| Odd | `level6` |
| Wobbly | `level7` |
| Toob | `level8` |
| Sky | `level9` |
| Master | `level10` |
| Neon | `leveldark` |
| Glass | `levelglass` |
| Up | `levelup` |
| Impossible | `levelimpossible` |

## Summary Table

Quick reference for which objects work on which levels:

| Object | Levels |
|---|---|
| BadBall (8-ball) | All levels |
| MouseTrap | All levels |
| Bumper | Beginner, Toob, Master, Arena-Beginner, Arena-Toob |
| Swirl | Dizzy |
| TarBubble | Dizzy, Master |
| Tipper | Dizzy |
| Catapult | Tower |
| Trapdoor | Tower |
| Mace | Tower |
| Turret | Tower |
| Bonk (Hammer) | Expert |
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
| Pillar | Sky |
| Cloudscape | Sky |
| Rotator | Impossible |
| Pendulum | Impossible, Neon (heat system) |
| Looper | Impossible |
| BigGear / Gear | Impossible |
| Gravity change | Odd |
| Shrink/Grow | Odd |
| Pipe random | Odd |
| Launch points | Odd |
| ChromShadow | Odd |
| Pegs system | Neon |
| Glass ball flag | Glass |
