# Tamed Phantoms

**[English](README.md)** · **[Русский](README.ru.md)**

A **Minecraft 1.21.1** mod for NeoForge and Fabric: tame phantoms, ride them with a saddle, sit them, leash them, and release them. The NeoForge build uses [Kotlin for Forge](https://modrinth.com/mod/kotlin-for-forge). The Fabric build uses [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin). Install one loader, not both.

The UI and in-game guidebook are available in English and Russian.

## Downloads

Jars live on [GitHub Releases](https://github.com/Nergan/tamedphantoms-mod/releases/latest). A push to `main` updates one GitHub Release page per Minecraft version and loader. Each page includes `all-jars.zip`.

Download one set and put those files in the `mods` folder.

### NeoForge

| File                               | Required | What it is                                                                      |
| ---------------------------------- | -------- | ------------------------------------------------------------------------------- |
| `tamedphantoms-neoforge-1.21.1-1.0.41.jar` | Yes | this mod, NeoForge 1.21.1 |
| `kotlinforforge-5.8.0-all.jar`     | Yes      | [Kotlin for Forge](https://modrinth.com/mod/kotlin-for-forge)                   |
| `Patchouli-1.21.1-93-NEOFORGE.jar` | No       | [Patchouli](https://modrinth.com/mod/patchouli), only if you want the guidebook |

### Fabric

| File                                      | Required | What it is                                                                                         |
| ----------------------------------------- | -------- | -------------------------------------------------------------------------------------------------- |
| `tamedphantoms-fabric-1.21.1-1.0.41.jar` | Yes | this mod, Fabric 1.21.1 |
| `fabric-api-0.116.17+1.21.1.jar`          | Yes      | [Fabric API](https://modrinth.com/mod/fabric-api)                                                  |
| `fabric-language-kotlin-1.13.2+kotlin.2.1.20.jar` | Yes | [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin)                    |
| `cloth-config-15.0.140-fabric.jar`        | Yes      | [Cloth Config](https://modrinth.com/mod/cloth-config), the config screen                           |
| `modmenu-11.0.4.jar`                      | No       | [Mod Menu](https://modrinth.com/mod/modmenu), the button that opens that screen                    |
| `placeholder-api-2.4.2+1.21.jar`          | No       | [Text Placeholder API](https://modrinth.com/mod/placeholder-api), required by Mod Menu             |
| `Patchouli-1.21.1-93-FABRIC.jar`          | No       | [Patchouli](https://modrinth.com/mod/patchouli), only if you want the guidebook                    |

The release workflow builds both jars and fetches the companion jars from Modrinth. GitHub shows a SHA-256 digest next to each file on the release page. Do not install `*-sources.jar`.

## Features

- **Taming.** Right-click a wild phantom with the tame item (cookie by default). The phantom grows larger and darker, and its eyes glow green. While you hold the tame item, wild phantoms approach you and will not attack.
- **Eyes.** Wild phantoms have blood-red eyes. Tamed phantoms have bright green eyes. Released phantoms have bright yellow eyes. During self-defense the eyes turn red again.
- **Following.** A tamed phantom stays near its owner like a normal pet. If you teleport far enough that its chunk unloads, it follows to a clear spot beside you: not inside a wall, lava, fire, or a cactus. A phantom you told to sit stays where you left it. The client settings section *Where are my phantoms* lists each of yours: its name if you named it, sitting or moving, coordinates you can copy, dye from the color addon, and whether glow ink made it shine.
- **Sit.** Right-click (crouch first if it has a saddle). The phantom flips, falls, and stays put. It takes no fall damage. You cannot sit it while riding, and you cannot mount a sitting phantom.
- **Saddle and flight.** The owner equips a saddle and mounts. Movement uses the usual walk keys; jump climbs; Left Control descends. Keys can be remapped. Night vision is granted while flying. A second player can sit behind; the owner always takes the front seat, even if the other player climbed on first. While you ride, your hunger stays in its usual slot on the right of the bottom row, and the phantom's hearts sit one row above it. A teleport while riding, such as /tp, moves you and the phantom together, and you stay in the saddle. A portal carries you out of the other side still sitting on the phantom. Leaving the world while riding takes the phantom with you, even if another player is sitting behind, and that passenger, if there is one, gets Slow Falling and Fire Resistance for five minutes. The owner does not. Looking at the phantom with Jade shows the owner's name, the same way it does for other pets. More than eight blocks above the surface, the first Shift only warns both riders; a second press within a second dismounts. Remove the saddle with shears.
- **Healing.** Anyone can feed a tamed phantom ordinary food. If it is hurt and the owner or another player holds that food nearby — anything except a poisonous potato or the release item — the phantom stops, turns its head toward them, and nods. At full health it does not nod. A poisonous potato or the release item still makes it stop, turn its head toward them, and shake; only the owner can give those, and someone else's click also puffs angry villager particles. The motion stops as soon as the item leaves their hands. Food held by a rider of that phantom does not count, and a phantom that already has a rider does not stop. The food's own effects apply too: poison food poisons, a golden apple regenerates, and a chorus fruit teleports the phantom. Glow berries add eight seconds of glowing. A stew leaves the bowl in the hand, and a honey bottle leaves the bottle. Milk clears every effect and leaves the bucket; the phantom nods at milk even at full health. Hunger inverts the controls while it lasts. Speed, slowness, jump boost, levitation, slow falling, and dolphin's grace change the flight. Flying out of lava makes it shake off lava sparks.
- **Self-defense.** If the phantom is hit, it attacks the attacker for about ten seconds — including the owner. Duration is configurable. Each hit heals the phantom for the damage it dealt. While it is defending, Tamed Phantoms: Scream can cry once that cry is ready.
- **Pack.** Phantoms stand together against a player. Anger a released phantom for any reason, and every released phantom within 32 blocks joins in. Anger someone's tamed phantom, even your own, and all of that owner's phantoms turn on you.
- **Scream.** The cry is the separate addon Tamed Phantoms: Scream. Without it this mod never screams: not from the key, not in self-defense, not in play, and not under a full moon. The Scream key stays here, because the zoom out of a loop, the folded dash, and a charged barrel roll use it. A press those maneuvers do not take is handed to the addon. At ordinary cruise one press is the folded dash, when the server leaves that dash on. While that dash lasts, another press restores its speed and is not the cry.
- **Flight.** The phantom keeps its speed: climbing spends it, diving builds it, and wingbeats push only up to cruising speed. Without forward it glides, slowly losing height and speed, until it hovers; back brakes harder. Flying into or out of a cloud puffs steam off the phantom and plays a soft wool sound. The body banks into turns, and a sharp turn at speed bleeds a little speed. A dive without forward folds the wings back like a falcon's, and the extra speed lasts a few seconds after leveling out. Wing sweep, the tail, and an elytra-like wind sound follow the speed; the wind fades out smoothly. On the ground the phantom walks on its wings, and in water it swims with ray-like strokes. Folded wings leave the trail at the tail tip: bubbles underwater, fire motes in lava, and, when the body is dyed, the same colored dust as in the air.
- **Maneuvers.** Double-tap Dead Loop (Space by default) while flying fast enough: the phantom flies a whole loop. Too slow, and it stalls before the top and drops its nose. Double-tap Barrel Roll Left or Barrel Roll Right (A and D by default) for a quick barrel roll that also slips aside, when the server turns Barrel roll on. It is off by default, so that double tap does nothing until then. When it is on, the same double tap works underwater and in lava. These keys are in the controls menu. In third person the camera follows part of a climb or dive and all of a loop.
- **Zoom out of a loop (1.21.1).** Once a loop points the nose straight down, the hotbar shows a hint. Press Scream (R by default) then, and the phantom pulls out of the loop straight up instead of leveling off: it folds its wings as in a dive, a gust of wind bursts around it, and it shoots upward until the speed runs out, then flies on as usual. The loop still counts. Any other press is left for Tamed Phantoms: Scream, and it cries only when that addon is installed. The server option `zoom_boost` sets the kick: `8.0` is usual, up to `64` starts faster, and the climb lasts the same time at every setting. `0` turns it off.
- **Folded dash.** Fly straight at ordinary cruise, as fast as the phantom goes without a boost, and press Scream once. There is no hotbar hint. The phantom dashes, and the speed it is given at the start of that move is remembered. The dash does not go above it. Started straight, that speed is four times cruise (`dash_multiplier` is a multiplier, not a flat bonus). Started while descending, two more cruise speeds are added (`dash_dive_extra`), so six. Holding descend later does not raise it. The wings fold the same way as in a swift stoop, when only descend is held, and open in proportion as the phantom slows back toward an ordinary cruise. Another press of the scream key during the dash, including right after it starts, puts the speed back on that remembered number at once and does not go past it. Climbing spends the dash (`dash_climb_drain`, 1.5 cruise speeds a second). When the speed is back to an ordinary cruise the wings open and the dash ends. On a level dash the phantom sinks very slightly (`dash_sink`, 0.3 blocks a second) and the nose stays level. Climb, and that sink stops. Starting the dash pops the same wind burst as the climb out of a loop. Braking hard, for example with back, snaps the folded wings open, and that opening is the same wide wind poof as braking a charged barrel. Underwater and in lava the phantom still swims, only as fast as water and lava already allow, and the wings still show that speed. The dash starts only near ordinary cruise (`dash_entry`, 0.92), not out of a stoop. `dash` turns the move off. It is on by default.
- **Charged barrel roll.** This move is off unless the server turns `barrel_boost` on, and the barrel roll itself is off unless `barrel_roll` is on. Both are off by default. With the charge off, a barrel roll only spins: no hint and no speed. Either switch can be combined with the folded dash. During a barrel roll the scream key charges the turn: once on the first turn, twice on the second, three times on the third, and so on. Enough presses add speed (`roll_boost_step`, usually `0.25`), pop a small air burst at the tail with the same sound as the climb out of a loop, only quieter, and start the next turn shorter than the last (`roll_boost_spin`). Presses past the quota add nothing. Too few, and the charge ends; speed already gained stays. The key letter in the prompt flashes light green. The cap is `roll_boost_limit` (`2.0`, from `0` to `8`; `0` still disables the charge when `barrel_boost` is on. Ordinary rolls happen only when `barrel_roll` is on). At the cap the phantom can still roll, but R no longer charges it. The wings fold with the bonus, underwater as well, and also when the phantom drops on descend alone. Climbing in air spends the bonus (`roll_boost_climb_drain`, `0.2` per two seconds), descending in air builds it at the same rate, and in ordinary flight it also fades by about `0.1` every two seconds. During a loop, the zoom out of one, underwater, and in lava it does not fade on its own and climbing does not spend it. A crash or a hard stop in water or lava clears the bonus when the phantom leaves the liquid, and speed returns to an ordinary cruise. Hovering, reversing, or strafing without forward clears it at once. The bonus itself leaves no lasting trail. A barrel roll can also start during the climb out of a loop: if the charge starts then, that chain's cap is one higher, and the first time it is filled grants Lord of the Western Winds. Hitting a wall, the ground, or a ceiling at the maximum blows away anyone nearby who is not behind a block, farther when the impact is faster. Braking from any speed bonus, for example by pressing back, stops the phantom sharply. A wide cloud of wind puffs (`poof`) appears a little ahead of it, below the body, about three times as far as before. It reaches farther when the phantom was faster, fades with distance, pushes away from the phantom more than it lifts, and puts out fire, campfires, and any burning entity it reaches across that wider area. Hitting a surface still uses the impact burst. The rider and passengers are not blown.
- **First person (1.21.1).** You sit on the phantom's back instead of hovering above it: when it climbs, dives, or banks, your eyes turn with the body around its center. Your view keeps the horizon level while the phantom tilts less than `camera_horizon_hold` (30° by default). Past that, the phantom turns your view with it, so a loop or a barrel roll carries you along, and the view levels out smoothly afterwards. `0` fixes the view to the phantom; `camera_smoothing` sets how soft it is. The crosshair aims where the camera looks.
- **Cruise.** Double-tap forward while flying: the phantom flies on by itself and still turns with the camera. Any movement key, jump, descend, or Shift hands control back. Both changes are shown above the hotbar.
- **Immortal phantoms.** With the server option `immortal_phantoms` on, the advancement Lord of the Western Winds makes that phantom glow permanently and unable to die. The advancement itself is granted even when the option is off. It is on by default. While it is off, phantoms that are already immortal become ordinary tamed phantoms and their immortal glow goes away. The change applies without a restart. An ordinary dead loop grants nothing by itself.
- **Leash.** A tamed phantom can be leashed and unleashed with an empty hand. Click a fence to tie it: every phantom on your lead within 12 blocks is tied, a sitting one too. A click that lands on the phantom with the fence right behind it also ties it. A released phantom drifts aside and snaps the lead.
- **Behavior.** A tamed phantom keeps a comfortable distance from its owner, neither far away nor in your face, and sometimes plays around them. A released phantom has its own temperament and flies loops, rolls, wingovers, and stoops. It reacts to terrain, biome, time of day, moon phase, and weather. Like a dolphin, it comes to play with players: it flies alongside and a little ahead of someone who is running or flying, circles someone who stands still, swoops past, and shows off tricks. Now and then, when Tamed Phantoms: Scream is installed, it screams at a mob nearby just to watch it run; that cry does not blind. After leaving water a phantom shakes itself dry, but not in rain; in snowfall or in a desert it shakes as usual.
- **Stats.** Tamed and released phantoms have 40 health, 12 attack damage, and fly faster than a vanilla phantom (1.25 times by default, the server option `flight_speed`). They do not burn in sunlight and do not drown. On death they drop 1–12 phantom membranes.
- **Repel.** Wild phantoms fear tamed and released ones (64 blocks by default): they drop their target, climb away, and circle somewhere else instead of swooping at players nearby.
- **Obstacles.** Wild, tamed, and released phantoms steer around trunks, cacti, and other narrow obstacles, and they climb away from lava, fire, magma, campfires, cobwebs, berry bushes, and wither roses. A ridden phantom still follows the rider.
- **Release.** Right-click with the release item (poisonous potato by default). Ownership ends, the saddle drops, and the eyes turn yellow. A released phantom can be tamed again.
- **Potions.** A drinkable potion, right-clicked on a tamed phantom, applies that potion and returns the bottle. Splash and lingering potions are thrown, not poured. Instant Health angers that one phantom and grants *What Is This Filth?!* Instant Harm heals it and grants *Nasty Healing*. Weakness only reduces its attack, the same way it does for you. A potion of Fire Resistance, drinkable or splash, gives Resistance for the same time and the same strength, because the phantom does not burn. Night Vision inverts the colors of anyone riding that phantom for the potion's duration and grants *Sensory Overload*. The night vision from riding itself does not invert the picture.
- **Advancements.** “Winged Companion” for taming, “No Longer Responsible” for releasing, the secret “Lord of the Western Winds” for filling a barrel-roll bonus during the climb out of a loop, the secret “Okay, now I'm a ray” for giving a tamed phantom Water Breathing, plus *What Is This Filth?!*, *Nasty Healing*, and *Sensory Overload* for the three potion exceptions. “Winged Beast” and the secret “Sick Moon” belong to Tamed Phantoms: Scream.
- **Other mods.** If another mod replaces the phantom model, animation, texture, or sound, that replacement stays on wild phantoms. A tamed phantom and a released one keep the model, animation, and sounds this mod uses when it is the only phantom mod. Shift and right-click still toggles sit after a finished dead loop, even when another mod also takes a right-click on the mob.
- **Guidebook (optional).** With [Patchouli](https://modrinth.com/mod/patchouli) on 1.21.1 or [Modonomicon](https://modrinth.com/mod/modonomicon) on 26.3 (Patchouli has no 26.3 build), the first join into a world gives *Phantom Taming Guide* once per player; death and respawn do not give a second copy. Craft it with a book and a phantom membrane. Without a book mod the rest of the mod works as usual.
- **Addons.** [Tamed Phantoms Colors](https://modrinth.com/project/tamed-phantoms-colors) dyes tamed phantoms and their saddles and makes them glow. Tamed Phantoms: Scream is the cry.

## Requirements

| Component        | Version                                     |
| ---------------- | ------------------------------------------- |
| Minecraft        | 1.21.1                                      |
| NeoForge         | 21.1.209 (any 21.1.x should work)           |
| Kotlin for Forge | 5.8.0, **NeoForge** build                   |
| Fabric Loader    | 0.16.10 or newer                            |
| Fabric API       | 0.116.17+1.21.1                             |
| Fabric Language Kotlin | 1.13.2+kotlin.2.1.20                  |
| Cloth Config     | 15.0.140, Fabric build                      |
| Java             | 21                                          |
| Patchouli        | any 1.21.1 build for the same loader, only if you want the book |

## Installation

NeoForge:

1. Install NeoForge 1.21.1.
2. Download the NeoForge jars from [the latest Release](https://github.com/Nergan/tamedphantoms-mod/releases/latest).
3. Put `tamedphantoms-neoforge-1.21.1-1.0.41.jar` and `kotlinforforge-5.8.0-all.jar` in `mods`.
4. Optionally add `Patchouli-1.21.1-93-NEOFORGE.jar` from the same release.

Fabric:

1. Install Fabric Loader 0.16.10 or newer for Minecraft 1.21.1. Loader 0.19.x is fine. Do not look for loader version 0.100.3: that number is not a loader.
2. Download the Fabric jars from the same release. The release replaces its file list on each push, so old names such as `tamedphantoms-1.0.0.jar` and `tamedphantoms-fabric-1.0.0.jar` are not part of the current set.
3. Put all of these in `mods`: `tamedphantoms-fabric-1.21.1-1.0.41.jar`, `fabric-api-0.116.17+1.21.1.jar`, `fabric-language-kotlin-1.13.2+kotlin.2.1.20.jar`, and `cloth-config-15.0.140-fabric.jar`.
4. Optionally add Mod Menu, Placeholder API, and `Patchouli-1.21.1-93-FABRIC.jar`.

If the game says Patchouli requires **fabric** 0.100.3 or that Tamed Phantoms requires **fabric-api**, the `fabric-api-0.116.17+1.21.1.jar` file is missing. Fabric API’s id is `fabric-api`, and it also provides the id `fabric`. That is the jar from this release, not a newer Fabric Loader.

The mod is required on both client and server. Companion mods can also be installed from Modrinth; the Fabric version there is `1.0.41-fabric`.

## Flight controls

Options → Controls → Tamed Phantoms.

| Action                | Default       |
| --------------------- | ------------- |
| Forward, back, strafe | movement keys |
| Ascend                | Space         |
| Descend               | Left Control  |
| Scream                | R             |
| Cruise                | double-tap forward |
| Dead loop             | double-tap Space at speed |
| Barrel roll left      | double-tap A  |
| Barrel roll right     | double-tap D  |

Descend is not bound to Shift on purpose: while riding, Shift dismounts.

Only the owner in the front seat can steer.

## Configuration

NeoForge: Mods → Tamed Phantoms → Config.

Fabric, with Mod Menu: Mods → Tamed Phantoms → the configure button. On a remote server the world rules are read-only. Without Mod Menu, edit the toml files below.

World file: `saves/<world>/serverconfig/tamedphantoms-server.toml`.

Dedicated server: `world/serverconfig/tamedphantoms-server.toml`. This is a `SERVER` config: the server owns the values and syncs them to clients.

Fabric keeps a template at `config/tamedphantoms-server.toml`. A new world copies it into `serverconfig` when that file is not there yet. On a remote server the client receives these values from the server.

| Option              | Default                      | Meaning                                     |
| ------------------- | ---------------------------- | ------------------------------------------- |
| `tame_item`         | `minecraft:cookie`           | taming item                                 |
| `release_item`      | `minecraft:poisonous_potato` | release item                                |
| `tame_chance`       | `1.0`                        | chance to tame per attempt                  |
| `repel_radius`      | `64.0`                       | radius that pushes wild phantoms away       |
| `defend_time_ticks`      | `200`                        | self-defense duration (20 ticks = 1 second) |
| `phantom_size`           | `4`                          | vanilla size of tamed and released phantoms |
| `immortal_phantoms`      | `true`                       | Lord of the Western Winds makes the phantom immortal; off also takes immortality away |
| `flight_speed`           | `1.25`                       | flight speed of tamed and released phantoms relative to a wild one, from 0.25 to 16 |
| `zoom_boost`             | `8.0`                        | kick out of a loop, 0 to 64: higher starts faster, the climb takes the same time; `0` turns it off |
| `roll_boost_limit`       | `2.0`                        | cap of the charged barrel-roll bonus, 0 to 8; `0` still disables the charge when `barrel_boost` is on |
| `roll_boost_step`        | `0.25`                       | speed added by one full charged turn, 0 to 2 |
| `roll_boost_climb_drain` | `0.2`                        | bonus spent by climbing in air over two seconds, 0 to 4 |
| `roll_boost_spin`        | `0.85`                       | how much shorter the next turn is, 0.5 to 1 |
| `roll_boost_min_ticks`   | `6`                          | shortest turn in ticks, 2 to 16 |
| `barrel_roll`            | `false`                      | double-tap left or right starts a barrel roll |
| `barrel_boost`           | `false`                      | the scream key charges a barrel roll |
| `dash`                   | `true`                       | folded dash from one press at ordinary cruise |
| `dash_multiplier`        | `4.0`                        | straight folded dash, times cruise, from 1 to 16 |
| `dash_dive_extra`        | `2.0`                        | extra cruise speeds while descending, from 0 to 16 |
| `dash_climb_drain`       | `1.5`                        | cruise speeds a climb spends per second, from 0 to 16 |
| `dash_sink`              | `0.3`                        | blocks per second a level dash sinks, from 0 to 4 |
| `dash_entry`             | `0.92`                       | share of cruise that can start the dash, from 0.5 to 1 |
| `insomnia_days`          | `1`                          | days awake before vanilla phantoms can spawn |
| `phantom_group_multiplier` | `2.0`                      | how many times a vanilla phantom group is multiplied |

Client config: `config/tamedphantoms-client.toml` (or Mods → Config in single-player).

| Parameter            | Default | Meaning                             |
| -------------------- | ------- | ----------------------------------- |
| `tamed_sound_volume` | `0.5`   | tamed phantom volume on this client |
| `owned_flight_speed` | `1.25`  | flight speed of your own tamed phantoms; it can only go below the server `flight_speed` |
| `camera_horizon_hold` | `30`   | first person: up to this tilt of the phantom, in degrees, your view keeps the horizon level; `0` fixes the view to the phantom (1.21.1) |
| `camera_smoothing`   | `25`    | first person: how softly the view follows the phantom and levels out, 0 to 100 (1.21.1) |

The client config also has the section *Where are my phantoms*. In a world it lists your phantoms, with coordinates you can copy.

An invalid item id falls back to the default and a warning is written to the log.

## API for addons

`com.tamedphantoms.mod.api.TamedPhantomsApi` runs on the server:

- `registerInteraction` gets a right-click on a tamed or released phantom before the built-in actions, with the clicked part (`BODY` or `SADDLE`). Return `null` to pass.
- `registerReleaseListener` is called when a phantom is released, while the saddle is still on.
- `registerRiderTool` names items that also work from the saddle. A rider cannot target their own mount, so a right-click in the air with such an item goes to `registerInteraction` as a click on the part of the phantom the rider looks at. Register it on both sides: the client decides whether to send the click.
- `registerCry` receives the spare scream-key press, each server tick, a charged barrel-roll burst, and the phantom's saved cry string. With no listener the parent never cries. The API stays in this mod: it names `TamedPhantomEntity`, and a third jar would not help.

The phantom keeps and syncs its look itself: `bodyDye` and `saddleDye` (a `DyeColor` id or `NO_DYE`), `luminous`, `startShake(style)`, and `provokeBy(player)`. A removed saddle loses its dye.

## License

The code is [MPL-2.0](LICENSE). Vanilla Minecraft textures are not shipped: eye and body recoloring is computed on the client from the installed game.
