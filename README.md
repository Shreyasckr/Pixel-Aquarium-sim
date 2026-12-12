# Pixel Reef — a living pixel-art aquarium

One self-contained HTML file. No installs, no internet, no external files. Every sprite, sound and effect is generated in code.

## Launch

Double-click `pixel-reef.html`. It opens in any modern browser (Chrome, Edge, Firefox or Safari) and works offline. The default reef loads already populated. You can watch it without touching anything.

## Controls

| Input | Action |
|---|---|
| `1`–`7` | Fish · Bottom Life · Coral & Plants · Rocks & Decor · Food · Remove · Inspect |
| Left click | Use the selected tool (Shift+click with the Fish tool adds five) |
| Mouse wheel | Zoom toward the cursor (0.5×–3×) |
| Right drag / middle drag / Space + drag | Pan |
| Arrow keys, `+` / `-` | Pan and zoom |
| `P` | Pause / resume |
| `[` / `]` | Simulation speed 1× · 2× · 4× |
| `R` | Reset menu: default reef, empty tank, clear decorations, clear creatures |
| `S` / `L` | Save / load (browser storage) |
| `H` | Hide / show the UI |
| `F` | Photo mode (Enter saves a PNG, F or Esc exits) |
| `V` `C` `B` `X` `Q`/`E` | Variant, colour, size, flip, rotate (for the placement preview, or for the selected decoration in Inspect) |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo (placing, removing, moving and editing) |
| `Del` / `Ctrl+D` | Remove / duplicate the selection |
| `Esc` | Close a panel, cancel a drag, or deselect |

Tips:
- Sweep the cursor quickly through a school to startle it.
- Hold the cursor still in the water and the butterflyfish come to investigate.
- In Inspect mode, click a fish to see its live state, hunger and personality. You can rename it, follow it or feed it from there.
- Drag decorations to move them. A red outline means the spot is invalid.

The top-right panel holds the same actions as buttons, plus the day/night toggle, predation (off by default), sound (off by default), diagnostics, settings and help.

## Saving and loading

- **Save / Load (`S` / `L`)** stores one aquarium in the browser's local storage. Browsers handle storage for pages opened from disk differently. If storage is blocked, the app says so instead of failing silently.
- **Export** (download-arrow button) saves the aquarium as a `.json` file. This is the reliable backup.
- **Import** (upload-arrow button) loads a `.json` file. Imports are checked first:
  - Unknown species and types are skipped.
  - Numbers are clamped to the tank.
  - Missing values get sensible defaults.
  - Files from a newer version, broken JSON or non-aquarium files are rejected with a message, and nothing changes.

A save includes:
- every creature's position, species, colour, name, hunger, personality and state
- every decoration's type, variant, colour, size, rotation and flip
- the food in the water
- the time of day and all settings

## Tuning

Open the HTML file in any text editor. Everything you can tune is at the top of the `<script>`:

- **`CONFIG`** (section 1): population caps, fish movement strengths, hunger and food, bubbles, current, plant sway, day length, timestep, spatial hash cell size and performance thresholds. Each value has a comment.
- **`SPECIES`** (section 2): one entry per fish with speed, turn rate, depth band, schooling weights, flee radius, personality means, food preferences, sprite shape and colour palettes.
- **`BOTTOM_TYPES`, `JELLY_TYPE`, `DECOR_TYPES`**: creature and decoration definitions.

## What's inside

- **12 fish species**, each with its own body shape, colours and behaviour:
  - schooling neon tetras
  - darting danios
  - curious tangs and butterflyfish
  - solitary angelfish
  - clownfish that live in an anemone
  - sand gobies
  - territorial damselfish
  - pufferfish that puff up when startled
  - seahorses that eat only live food
  - grouper and barracuda, which hunt only when predation is on
- **Moon jellies**
- **Fish AI**:
  - Steering: separation, alignment, cohesion, wander, seek/arrive, threat avoidance, wall avoidance and obstacle avoidance.
  - States: CRUISE, SEEK_FOOD, EAT, FLEE, CHASE, REST, HIDE and EXPLORE.
  - Each fish has its own personality values.
  - All fish decide from the same snapshot each step, so update order doesn't bias them.
- **Food**:
  - Flakes float, then drift down. Pellets sink fast. Live brine shrimp dart away from fish.
  - Fish compete for food, and leftovers settle on the sand and decay.
  - Optional water clouding from overfeeding (off by default).
- **Bottom life**:
  - Crabs scavenge and hide under rocks.
  - The octopus jets, crawls, reaches for food with procedural arms, changes colour, hides in its den and inks when frightened.
  - Snails and starfish climb over sand, rocks and glass, cleaning up leftovers.
- **14 decoration types**, all animated where it makes sense, with placement preview, validity checks, collision shapes and hiding spots.
- **Environment**:
  - 4-minute day/night cycle with bioluminescence at night
  - parallax background layers, light rays, caustics, a moving water surface, air-stone bubbles and drifting particles
  - a changing water current
  - rare ambient events: bubble bursts, the treasure chest opening, current gusts, octopus camouflage
- **Engine**:
  - fixed 60 Hz timestep with interpolated rendering
  - spatial hash for neighbour and food queries
  - pooled particles, bubbles and food with hard caps
  - off-screen culling
  - automatic effect-quality fallback that never removes creatures

## Design notes and limitations

- **Depth**: the tank has a front-to-back depth axis. Fish, creatures and decorations are drawn in depth order, so fish can pass in front of or behind kelp and rocks. Their shadows land at the matching depth on the sand. Far-away fish get a slight water tint. They are not scaled, so the pixel size stays consistent.
- **Keys**: there are seven tool categories, so the number keys are 1–7 rather than 1–6.
- **Not implemented** (from the optional stretch list): stingrays, breeding, a full water-quality and algae system, cleaner stations and surface reflections.

## How it was tested

The file was run in headless Chrome on a 2-core cloud machine with no GPU, using scripted mouse and keyboard input:

- **Controls**: camera, every tool, undo/redo, keyboard shortcuts, the inspect panel, photo mode and sound.
- **Save/load**: browser save/load, export/import, and corrupted or future-version files.
- **Behaviour**: feeding, cursor fear, scavenging and predation. A 4-minute behaviour audit found no fish inside rocks, none outside the tank and none stuck.
- **Soak test**: 5 simulated minutes at 4× speed with heavy overfeeding. Caps held and there were no errors.
- **Errors and network**: no console errors and no network requests.

Performance at the target population (200 fish, 80 bottom creatures, 200 decorations):
- Simulation and draw calls averaged 2–4 ms of CPU time per frame.
- Headless Chrome reached 41–60 FPS on that machine, which draws in software.

It has **not** been measured on real desktop hardware. Turn on the diagnostics panel (chart button) to see FPS, frame time and entity counts on yours.
