<h1 align="center">Furnace Protocol</h1>

<p align="center">
  <b>Arena first-person shooter with bot and online team deathmatch, real ballistics and destructible cover, built in Godot 4.</b><br/>
  Godot 4.3 (Forward+) · GDScript · ENet networking · Blender Python asset pipeline · Godot shading language
</p>

<p align="center">
  <img src="docs/06_firefight.jpg" alt="Team deathmatch on the Twin Forts map: bots fighting across the field between the two forts" />
</p>

> **Note:** this repository is a project showcase. It holds screenshots, architecture and technical notes only. The source code is private and is available on request for interviews.

---

## What it is

A fast arena FPS with two ways to play:

- **Survival.** Five escalating waves and a three-phase boss, or Endless mode.
- **Team deathmatch.** 5 v 5, 7 v 7 or three teams of four, against bots or online with friends. One player hosts, the others join by address. No account and no paid server are needed.

There are three maps:
- **Facility:** an underground bunker.
- **Old Factory.**
- **Twin Forts:** two walled forts facing each other across a channel, with raising bridges, iron gates and watchtowers.

| | |
|---|---|
| **Gunplay** | Eight weapons: M4, LMG, shotgun, charge-up railgun and minigun, plus the MP7, X4 pistol and RPG-7 that enemies drop. Each has fire modes and swappable optics, barrels and ammo types. The ammo count shows on a small seven-segment LCD set into each gun. Weapons foul and jam, and holding R cleans them |
| **Ballistics** | Every round is a real projectile with its own muzzle velocity, air drag and drop. Rounds go through soft cover (plaster, crates, timber, thin steel) depending on the material, how thick it is along the shot and the ammo type, and come out slower and weaker |
| **Movement** | Double jump, dash charges, momentum slide, lean around corners. P switches to an over-the-shoulder third-person camera |
| **Bot AI** | Bots see (range, field of view, line of sight), hear gunfire, remember for a while and call out targets to teammates. They take cover, crouch behind waist-high walls and pop up to shoot, take turns laying down suppressive fire, throw grenades at hidden targets and fall back when hurt. Three difficulty levels |
| **Team Commander** | One Commander per side, taken with K or given to a bot. The Commander has more health, is worth 3 points to the side that kills it, escorts form around it, and teammates can respawn beside it when it is safe |
| **Online** | Host-authoritative ENet. Up to 14 players with bots filling empty seats. The host runs the match phases (warmup → prepare → live), score, bots, gates and the Commander role |
| **Destruction & hazards** | Breakable walls shatter into physical debris and the navmesh is rebaked so enemies take the new routes. Explosive and toxic barrels, gas vents with a gas-mask view, gates that rockets can destroy |
| **Boss** | The Arena Warden: a rechargeable shield with a generator weak spot, sweeping lasers, rocket barrages, minions and three phases |
| **UI** | Tactical HUD (compass, minimap, waypoints, tick-per-round ammo), full menus with Options (graphics, sound, controls, accessibility) |

## Screenshots

| | |
|---|---|
| ![Title screen](docs/01_title.jpg) | ![Twin Forts from the air](docs/02_twin_forts.jpg) |
| **Title menu:** Twin Forts orbits behind the menu | **Twin Forts:** two forts, the channel, bridges, windmills, sculpted hills |
| ![First person](docs/08_first_person.jpg) | ![Explosion](docs/09_explosion.jpg) |
| **Facility:** M4 with red dot, tactical HUD | **Explosion:** flipbook fireball, physical debris |
| ![Bots behind cover](docs/05_bots_cover.jpg) | ![Raising bridge](docs/04_bridge.jpg) |
| **Bots crouch behind waist-high cover** and pop up to shoot | **Bascule bridges** tilt up every half minute (they wait while someone crosses) |
| ![Fort gate](docs/03_fort_gate.jpg) | ![Iron gate](docs/07_iron_gate.jpg) |
| **Fort gate** with banners made in code | **Iron gates:** open and close with H; two rockets destroy one |
| ![Gas mask](docs/10_gas_mask.jpg) | ![Prepare for battle](docs/11_prepare.jpg) |
| **Gas mask view:** rubber, eye slits, lens blur | **Match flow:** warmup, frozen countdown, then live |
| ![Old Factory](docs/12_old_factory.jpg) | ![Warden boss](docs/13_warden_boss.jpg) |
| **Old Factory** with toxic drums and supply crates | **Arena Warden** boss fight with the minigun |

**Team Commanders:** one per side, in the team's colour. The cap, the mirror sunglasses, the armband and the shoulder boards were all modelled with Blender Python scripts, fitted to measurements taken on a 3D scan.

![Commanders](docs/14_commanders.jpg)

**Commander in play:** the HUD star with the distance to your Commander, the K prompt, the choice of respawn point while down, and playing as the Commander in third person.

![Commander HUD](docs/15_commander_hud.jpg)

**Third person:** standing, firing, crouched, left shoulder, aiming (back to first person), and Twin Forts.

![Third person](docs/16_third_person.jpg)

**Weapons:** every viewmodel from the hip and aimed down the sights.

![Weapons](docs/17_weapons.jpg)

**Menus:** title, Survival setup, Options and the pause menu with the key list.

![Menus](docs/18_menus.jpg)

## Architecture

```mermaid
flowchart LR
    subgraph Autoloads["Global services (autoloads)"]
        G["Game<br/>state, stats, input map,<br/>physics layers, explosions"]
        N["Net<br/>ENet host / join,<br/>puppets, RPCs"]
        S["Sfx<br/>synthesised + recorded audio,<br/>3D playback"]
        F["Fx<br/>shared meshes and materials,<br/>particles, debris"]
        O["Options<br/>settings, apply / revert"]
    end

    M["main.gd<br/>state flow, world (re)build,<br/>test and screenshot modes"]

    subgraph World
        A["Arena builders<br/>Facility · Old Factory · Twin Forts<br/>navmesh, spawn validation"]
        WD["Wave director<br/>(Survival)"]
        TD["Team director<br/>slots, phases, score,<br/>Commander role"]
        OBJ["Gates · bridges · barrels<br/>hazards · crates · breakables"]
    end

    subgraph Actors
        P["Player<br/>controller, weapon rig,<br/>first/third person"]
        E["Enemy base (40 Hz AI step)<br/>Rusher · Trooper · Heavy · Warden"]
        B["Team bot<br/>perception, memory,<br/>team call-outs"]
        BU["Bullets<br/>ballistics, penetration"]
    end

    UI["HUD · menus · overlays"]

    M --> A & WD & TD & UI
    WD --> E
    TD --> B
    B -. extends .-> E
    P --> BU
    E --> BU
    BU --> OBJ
    TD <--> N
    P --> G
    E --> G
    A --> OBJ
```

**Online model**

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Host
    C->>H: join (ENet, UDP 7777)
    H-->>C: match settings, team picker
    C->>H: chosen team
    H-->>C: begin match, phase, gates, Commanders
    loop 20 times a second
        C->>H: own player state (position, aim, weapon, crouch)
        H-->>C: host player and all bots (+ Commander list)
    end
    C->>H: hit on a host bot / own death (points)
    H-->>C: score, phase changes, gate states, "Commander down"
```

Each machine simulates its own player and shows everyone else as puppets. The host owns the bots, the score, the match phases, the doors and the Commander role. A hit on a puppet is sent to whichever machine owns that fighter.

**Asset pipeline**

```mermaid
flowchart LR
    SRC["Sources<br/>CC0 / CC BY models, scans,<br/>concept images, recordings"] --> BL["Python scripts for Blender<br/>(23 tools, run headless)"]
    BL --> GLB["glb models, baked low-poly meshes,<br/>textures, flipbooks, trimmed audio"]
    GLB --> GD["Godot import<br/>(mipmaps, VRAM compression)"]
    CODE["GDScript builders"] --> GD
    GD --> GAME["Maps, props, characters at runtime"]
```

Every model, texture and sound the project makes itself can be regenerated from a script: terrain, fort props, the tent and storehouse and barracks (modelled from concept images), banners, the explosion flipbook, trimmed weapon sounds and footsteps, and the Commander's rig, sunglasses and cap.

### Design decisions

- **Everything is built in code.** Maps are assembled from code with imported pieces placed by script. The Facility's geometry, the HUD, the menus, most enemies and part of the audio are generated, so the whole game is reviewable in diffs and reproducible.
- **One skeleton contract for every character.** Characters from different sources are driven through the same thirteen named bones. The walk cycle, firing stance, crouch and two-handed weapon hold are computed in code, so a new character only has to name its bones, and characters can be swapped while the game is running (a bot becoming its side's Commander changes model and health on the spot).
- **Host authority where it matters, local authority where it feels better.** Your own movement and aim never wait for the network. Score, bots and shared world state are decided in one place.
- **Tests drive the real game.** There are no mocks: the self-test starts real matches, moves the player, fires real weapons and checks the outcome.

## Engineering highlights

- **Ballistics with penetration.** Rounds are simulated as projectiles with drag and gravity at 120 physics ticks per second. When a round hits soft cover, its exit point and the thickness along the shot are measured, and penetration depends on the material and the ammo. Bots fire the same bullets, so their spread was recalibrated with a benchmark that measures damage per difficulty against the old projectile model.
- **Bot perception instead of omniscience.** Bots keep a memory of what they saw, heard and were told by teammates, with timestamps. The target choice weighs distance, how fresh the information is, line of sight, recent hits and the target's health; enemy Commanders are a priority. They react with a short delay and their aim settles as they track a target.
- **Procedural character posing.** Bones are posed in a normalised character space. Arms use a two-bone IK reach so both hands stay on any of the weapons, the crouch lowers the hitboxes and the line of sight with the legs, and the pose is refreshed 45 times a second to keep the cost down.
- **Third person without breaking aim.** The shoulder camera pulls in before walls. Every frame the first-person eye is turned onto the point under the crosshair, so shots land where the screen centre points. Aiming down the sights glides back into first person.
- **Performance work, measured.**
  - Enemy AI steps at 40 Hz.
  - Idle bodies skip physics.
  - Heavy imported meshes are baked to low-poly copies; the red dot sight went from 311k to about 11k triangles.
  - The explosion crater was baked from about 2,100 draw calls to one, which took the first grenade from 43 to 195 fps.
  - Enabling mipmaps on the terrain and wall textures took the title-screen backdrop from 82 to about 205 fps.
- **Spawn safety.** Every spawn and respawn point is checked with a capsule against world geometry, on the floor rather than on the navmesh, which floats up to half a metre above it. A benchmark samples hundreds of spawns per map.
- **A scanned character, re-rigged by script.** A purchased 3D scan (about 1 million triangles) was reduced to 45k triangles and auto-skinned with capsule-distance weights. A Blender script then gives it a spine, chest, neck and head. The sunglasses and cap are modelled procedurally from measurements taken on the scan. The cap's lettering is font geometry, cut into small pieces and shrink-wrapped onto the curved crown, and its cloth takes each team's colour at runtime.
- **Audio.** The first sounds were synthesised from oscillators, filtered noise and envelopes on a worker thread at start-up. Recorded weapon shots, reloads and footsteps were added later, played in 3D with per-surface footstep sets.

## Testing and tooling

| Tool | What it does |
|---|---|
| **Headless self-test** | Plays the real game end to end: movement, every weapon and gadget, hazards, every enemy type, the boss, wave flow, team matches, the Commander rules, third person, menus. 205 checks, exits non-zero on any failure |
| **Two-process network test** | A host and a client on localhost play a match: joining, puppets, hits, score, match phases, gates and the Commander role. 13 checks on each side |
| **Screenshot modes** | Contact sheets of viewmodels, characters, menus, maps and staged showcase scenes, rendered with the real renderer, for visual review |
| **Benchmarks** | fps, draw calls and triangles per scenario and map, explosion cost, spawn sampling, bot aim calibration |

## Performance

Measured with the built-in benchmark on a laptop with a GTX 1650 (4 GB), a Ryzen 5 3550H and 16 GB RAM, running on mains power:

| Scene | fps |
|---|---|
| Facility, 7 v 7 team deathmatch | ~144 |
| Twin Forts, 7 v 7 team deathmatch | ~127 |
| Old Factory | ~94 |
| Title menu with Twin Forts orbiting behind | ~205 |

## Tech stack

| Layer | Technologies |
|---|---|
| Engine | Godot 4.3, Forward+ renderer, GDScript, NavigationServer, built-in physics at 120 ticks per second |
| Networking | Godot high-level multiplayer over ENet (UDP), host-authoritative RPCs |
| Rendering | Custom shaders (ground with grass/mud/rock blending from vertex colours and registered mud areas, world-space box mapping), flipbook explosions, VRAM-compressed mipmapped textures |
| Content pipeline | Blender 4.2 headless Python scripts (modelling, rigging, skinning, decimation, texture painting, audio trimming) |
| Testing | Headless end-to-end self-test, two-process network test, screenshot contact sheets, benchmarks |

Size: about 16,200 lines of GDScript (about 3,400 of them tests), about 3,400 lines of Python in Blender tools, and 2 shaders. 53 commits between 16 and 28 November 2026.

## Changelog

Newest first.

### 2026-11-28
- **Team Commander:** one per side, taken with K or the pause menu, or given to a bot when nobody takes it. Worth 3 points, more health, escorts, and a respawn option beside the Commander. Synchronised online.
- **The Commander's look:** a 3D scan re-rigged by script and 1.97 m tall, with procedural shield sunglasses and an embroidered SRBIJA cap in the team colour.
- **Third person** on P with crosshair-accurate aim.

### 2026-11-24
- Menus and Options rebuilt (graphics, sound, controls, accessibility); Twin Forts orbits behind the title.
- Facility restyled as an underground bunker with neon accents.
- Seven-segment LCD ammo counter on every weapon; HUD ammo shown as one tick per round.

### 2026-11-23
- Filmed fireball and smoke flipbook for all explosions.
- Pavilion tent, timber storehouse and half-timbered barracks modelled from concept images.
- Showcase screenshot mode.

### 2026-11-19
- True ballistics and penetration for every round.
- Bot difficulty levels and a perception-based brain (sight, hearing, memory, call-outs); bots crouch behind cover.
- Recorded bot weapon sounds and footsteps; Serbian castle banners.

### 2026-11-18
- Match flow: warmup, frozen countdown, live.
- Recorded weapon audio and filmed muzzle flashes.
- Iron gates that open, close and can be destroyed, synchronised online.

### 2026-11-17
- Team deathmatch with bots, online host/join over ENet, three-team mode.
- Imported character models driven by a shared code rig; weapon drops and swapping.
- Twin Forts map with sculpted terrain, a shared ground shader, bridges, docks, hazards and a gas mask.
- 40 Hz enemy updates, baked low-poly meshes, benchmark and bake tools.

### 2026-11-16
- **First version:** procedural arena FPS with waves, enemies, the Warden boss, imported weapon viewmodels.

## How it was built

Solo project. I set the game design, chose the features, supplied the concepts and the scan, and tested the game. The implementation was written together with an AI pair programmer (Claude Code).

## Credits

Third-party assets seen in the screenshots, used under their authors' licences:

- **Sketchfab (CC BY 4.0):**
  - M4 weapon pack by [BarcodeGames](https://sketchfab.com/barcodegames).
  - LMG, minigun and terrorist by [DJMaesen](https://sketchfab.com/bumstrum); also the shotgun, under CC BY-NC 4.0.
  - MP7A1, RPG-7 and Xiri X4 by [TheParaziT](https://sketchfab.com/TheParaziT).
  - WW2 Prison Guard by [tnnv](https://sketchfab.com/tnnv).
  - Security Guard by [Q.SARDOR](https://sketchfab.com/qsardor57913).
  - Red dot sight by [Cinnamine3D](https://sketchfab.com/LordCinn).
  - Ground crack by [paulyang](https://sketchfab.com/PaulYang).
  - Elm trees by [LordSamueliSolo](https://sketchfab.com/LadyLionStudios).
  - Ruin wall by [Naira](https://sketchfab.com/naira001).
  - Rocks by [Alex791](https://sketchfab.com/alexcarralero791).
- **Sketchfab Standard licence:** old factory by [dasy444](https://sketchfab.com/dasy444).
- **[Poly Haven](https://polyhaven.com) (CC0):** the modular fort kit, iron gate, crates, barrels, propane tank, pier, furniture, gas mask, medical box, and all ground, wall and Facility textures.
- **Fanix Studio:** Underground Facility Props (free sample).
- **[Freesound](https://freesound.org):**
  - Weapon recordings by AniCator, mnslugger20, SoundFX.studio, SamsterBirdies, GFL7, yzhamua, ChrisButler99, SuperPhat, Jarusca and serøutōnin--deprivəd.
  - Footsteps by Svarov, isalreky and LUISCAVAR.
- **[FootageCrate](https://footagecrate.com):** muzzle flash frames.
- **Explosion flipbook:** made from a video generated with Google Gemini.

The Commander is a 3D scan of a real person, used with permission. The fort props, the tent, the storehouse, the barracks, the terrain, the banners, the sunglasses and the cap are original work made for this project.

---

© Furnace Protocol. All rights reserved. The screenshots and text in this repository may not be reused without permission.
