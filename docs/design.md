# Chipgrove design notes

Status as of the prototype (2026-10-15). Exact numbers live in `data/chipgrove-data.xlsx`.

## Core rules

- **Grid and parts.** Parts are tetromino-like shapes placed on a grid. Ports sit on specific cells: solid circles are outputs, dashed circles are inputs, double squares are storage slots.
- **Connections.**
  - An output port touching a matching input port feeds it directly.
  - Otherwise a tube is drawn from an output to an input.
  - Tubes may not cross. Relay poles merge and split lines of one material.
- **Miners** must sit within 2 cells of their field.
  - Puzzles: speed is fixed per material.
  - Big map: speed grows with how many field cells are in reach.
- **Factories** wait for their full recipe, then produce one item.
- **Storage** slots take the material of the first thing connected to them, hold 50 items, and act as both input and output. An empty, unconnected slot forgets its material.

## Material chains

| Chain | Flow |
|---|---|
| Bits | bit → BYTE LATCH (8) → byte |
| Music | note → SUSTAIN (2) → long note; long note ×2 + byte → SID 6581 → SID tune |
| Pixels | pixel ×8 + byte → CHAR GEN → char; pixel ×21 + byte ×3 → SPRITE GEN → sprite |
| Chars | char ×4 → PETSCII ART → PETSCII art |
| Sprites | sprite ×4 → ANIMATOR → animated sprite; SPRITE DIGGER mines sprites directly (expensive) |
| Colour | colour ×2 + char → COLOR RAM → multicolour char; colour ×3 + sprite → MULTICOLOR → multicolour sprite |

Fields: Binary Forest (bits), Music Grove (notes), Pixel Quarry (pixels, sprites), Palette Lake (colours).

## Puzzle mode

- **Solving:** a level is solved when every user input has received at least one item. User amounts are ignored; factory amounts still apply.
- **Tubes:** at most 3. Using 0 is HARDCORE, 1–2 NORMAL, 3 CASUAL.
- **Score:**
  - +1 per working part (relays excluded)
  - +5 per spared tube
  - +1 per spared relay
  - +10 for a layout different from the designer's saved solution
- **Stars:** ★★★ with no tubes, ★★ with 1–2, ★ with 3. The level card shows how many tubes the designer's solution used, so players know whether three stars are possible.
- **Hints:** a part with an unconnected port is dimmed, and that port shows a pulsing `!`.

## Big map

- **Map:** 32×32, panned with the middle mouse button, by dragging empty ground or with a finger; zoomed with the wheel or a pinch.
- **Drawer:**
  - drag a part out to buy it;
  - drag a part back, or right-click it, to sell it for half price.
- **Tubes:** $100 each; $50 back when one is removed.
- **Orders** pay per item delivered, show FULL! when complete, then leave. New materials unlock as total earnings grow.

## Look

Target: `docs/concept-art.png`. So far: grass ground with field patches that have rims, parts drawn in 2.5D (front and side walls, lit roof, ground shadow, factory windows, chip legs on users), a spinning drill on miners, a smoking chimney on working factories, a status LED, thick glowing tubes with a flowing core and couplings, glowing items, production sparks, a confetti burst when a puzzle is solved, and a vignette on the puzzle board.

- Miner drills sit in the top-right corner of a free cell so the part label stays readable; status LEDs are round with a glow; byte tubes are bright glass with a blue flow line.
- Optional CRT look (scanlines, vignette, slight flicker) behind the CRT button, saved per browser.

- Puzzle HUD above the board: one chip per material the level's parts make (count since the board changed, rate per minute over the last 15 s, flashes on each new item); on the right one chip per machine with a fill bar and ✓ when fed, the tube count and the stars the current tube count would earn (dim until solved).

- Colours: a dark moss-and-forest palette replaced the C64 purple/blue frame; the money panel has a gold edge and gold figures.
- Side panel is shorter: one line of tube limit and stars (designer and yours), one line per part.
- Big map: a dense forest beyond the map edge, scattered bushes, rocks, flowers and mushrooms on free grass (decoration only, hidden under parts), and a 128 px minimap in the top-right corner showing fields, parts, tubes and the view; tap it to jump there.

- Living fields: binary digits trickle down the Binary Forest, notes float up from the Music Grove, the Palette Lake sparkles and ripples, the Pixel Quarry glints.
- Every miner has a small robot that shuttles between the machine and the nearest field cell it works, carrying a cube of the output colour on the way back; it stops when the miner is full.
- Machines (users) have a little screen that comes alive while fed: a C64 READY screen for CPU and char machines, a bouncing sprite for sprite machines (raster bars for the demo scene), PETSCII blocks for the BBS and art disk, level meters for sound machines.
- Day and night on the big map: one day is 240 s of game time (day, orange dusk, night, dawn). At night the map darkens and tubes, items, factory and machine windows and LEDs glow, and fireflies drift over the grass. The money panel shows a sun or moon.

## Sound

- **Clock:** every production event lands on a 16th-note grid at 120 BPM.
- **Miners** tick the rhythm with a fixed pitch per part.
- **Factories:**
  - SUSTAIN and SID play an 8-note tune, with harmony lines for the second and third copy;
  - byte latches hold a background pad;
  - sprite factories play a long wobble that filters every other sound until the next sprite.
- **Progression:** a shared 4-bar chord progression keeps everything in key.

- Mix: every voice goes through the shared wobble filter into a bus that ducks on each kick, then a compressor. A send feeds a dotted-eighth ping-pong delay and a short generated room reverb.
- Groove: the more parts are producing (last 4 s), the more joins in — 1 part: kick on quarters; 2: hats on eighths; 4: a syncopated pulse bass following the chord progression; 6: clap on 2 and 4 plus an open hat.
- SID-style pulse waves (saw minus delayed saw) with pulse-width sweeps for bit, byte, PETSCII and multicolor sounds; the byte-latch pad uses slow PWM.
- Each puzzle level has its own key and tempo (108–130 BPM); the big map plays in C at 120.
- Solving a level plays a rising arpeggio and one chord stab per star.
- Volume slider next to the sound button (saved).

## Roadmap ideas

1. **Circuit traces.** Material transport laid cell by cell at 90° and 45°, without crossings except at vias. Tubes become the expensive last resort.
2. **Machine puzzle sets.** Separate campaigns with their own parts whitelist:
   - PET: bits, bytes, pixels, chars, PETSCII;
   - C64: adds sound, sprites, colour;
   - Amiga: adds samples and MOD music, bitplanes.
3. **Leaks and bugs (big map).**
   - **Leaks:** a part with a full output buffer and nothing taking from it leaks small critters: pixels, notes, bytes, chars. They wander the gaps between cells and fade out.
   - **Monsters:** two of the same kind meet and merge into a bigger one: a glitch, a monster, a distorted note, a glitched char. Monsters occasionally chew on parts and tubes.
   - **Fighting back:** a click kills one. Dragging one to empty ground could pop it into a new resource patch.
4. **Field depletion.** Fields slowly run dry, pushing expansion, which pairs with fog of war and unlockable map chunks.
5. **Two-sided boards.** Vias as holes where goods drop through to the reverse side, which has its own layout and its own parts.

## Balance

Since 2026-12-25 every factory earns more than its inputs are worth on the big map: char 4, sprite 12, PETSCII art 22, animated sprite 70, multicolor sprite 20 (were 1, 7, 3, 40, 14), and the sprite digger costs $220 (was $150) because sprites are worth more. The byte latch has the thinnest margin (+$0.40 per byte) and is the next thing to watch.
