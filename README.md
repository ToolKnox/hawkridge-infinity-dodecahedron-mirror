# Infinity Mirror Dodecahedron with 510 Addressable LEDs

![Photo of the finished infinity mirror dodecahedron on its stand, lit up: the LED edges repeat into an endless lattice inside the mirror faces](images/cover.jpg)

A dodecahedron infinity mirror you can print and build at home. Thirty printed struts carry 510 WS2812B LEDs, twelve acrylic panels with one-way mirror film close the faces, and the light bounces between them into an endless tunnel in every direction. A printed control box with an Arduino Mega runs seven patterns (static colour, sparkle, comets, fireworks, marquee, a PacMan chase and a festive twinkle), with dials for brightness, saturation, hue and speed and two buttons for pattern and colour mode.

Remix of [Infinity Mirror Dodecahedron](https://www.instructables.com/Infinity-Dodecahedron-Mirror/) by MarcoGhelfino, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The sketch the guide flashes is `firmware/Infinity_Mirror_Dodecahedron/Infinity_Mirror_Dodecahedron.ino`, adapted from the author's sketch. It compiles for the Arduino Mega 2560 (Arduino AVR core 1.8.8, FastLED 3.9.4, OneButton 2.6.1), but Hawkridge has not yet run it on a physical build. The 11 print files are in `print-files/`. The original files are in `source/upstream/`: the STL files, the print list and the original sketch in `files/`, and the author's step photos in `images/`.

A dodecahedron has 12 pentagon faces and 30 edges. In this build every edge is a printed strut carrying 17 WS2812B LEDs (510 in total), and every face is a clear acrylic panel with one-way mirror film on its inner face. The light bounces between the panels, so you look into an endless lit lattice. An Arduino Mega in a printed control box drives the LEDs. Four dials set brightness, saturation, hue and speed; two buttons step through seven patterns and two colour modes.

The original build ran from a 5 V 30 A open-frame mains supply. This version uses a 5 V 6 A plug-in adapter and a panel DC jack, so you never wire mains. The sketch limits the LEDs to 4.5 A: patterns with few lit LEDs run at full brightness, and bright full-colour fills are dimmed automatically to stay inside the adapter rating.

### What you need

Every part is on the Bill of Material. In short: an Arduino Mega 2560, four 1 m WS2812B strips at 144 LEDs/m (12 mm wide), a 5 V 6 A adapter with a 5.5 x 2.1 mm plug and a matching panel jack, two of the 12 mm push buttons, four B10K dials with knobs, a 1000 uF capacitor, a 330 ohm resistor, a 3-pin waterproof plug, 20, 22 and 26 AWG wire, heat shrink, twelve 3 mm clear acrylic sheets, a roll of one-way mirror window film, M3 x 16, M3 x 8 and M5 x 90 screws with M5 nuts, PETG and matte PLA filament, super glue and solder.

Tools: soldering iron, wire stripper, multimeter, hex keys (2.5 mm and 4 mm), a step drill bit, flush cutters or a craft knife, and a jigsaw (or a fine-tooth hand saw) for the acrylic.

### 1. Flash the sketch

Use the sketch in the firmware folder of this repository: firmware/Infinity_Mirror_Dodecahedron/Infinity_Mirror_Dodecahedron.ino. It is the author's sketch with four small changes: the 4.5 A LED limit, buttons wired to GND, a working speed dial and one debug print removed. The original sketch is kept unchanged next to the print files.

1. Install the Arduino IDE 2 and, in the Library Manager, install FastLED and OneButton (tested with FastLED 3.9.4 and OneButton 2.6.1).
2. Open the sketch, select Tools > Board > Arduino Mega or Mega 2560, processor ATmega2560, and the Mega's port.
3. Upload. Flash the Mega now, before it is wired: later, when the LEDs are connected, take the red 5 V wire off the Mega while the USB cable is plugged in.

If you use a different adapter, set MAX_LED_MA near the top of the sketch to at least 1000 mA below the adapter rating (5 V 6 A gives 4500).

### 2. Print the parts

PETG for the struts (they get soldered on), matte PLA for everything you see from outside. Struts print flat with no supports. Their ends have small sacrificial plates that stop warping; cut them off after printing and sand the ends flat. Reference settings: 0.2 mm layers, 3 perimeters, 15 % infill. Use a finer layer height for the caps and covers.

| File | Print | Material |
|---|---|---|
| Strut.stl | 27 | PETG |
| Strut Input.stl | 3 | PETG |
| Cap.stl | 19 | matte PLA |
| Cap Input.stl | 1 | matte PLA |
| Cover.stl | 30 | matte PLA |
| Control Box Base.stl | 1 | matte PLA |
| Control Box Middle.stl | 1 | matte PLA |
| Control Box Lid.stl | 1 | matte PLA |
| Wire Clip.stl | 1 | matte PLA |
| Stand.stl | 1 | matte PLA |
| Stencil.stl | 1 | any |

The control box was designed around the original open-frame supply; with the plug-in adapter the base stays empty apart from the DC jack, and the four supply screw holes in its floor are not used.

Print one or two struts first and check that a 12 mm strip lies flat on the inner face before printing the rest. Print the Stand with supports.

### 3. Assemble the frame

1. Cut about 60 pins, each 10 mm long, from 1.75 mm filament.
2. Start at the input corner with the three Strut Input pieces: their ends have the centre hole the power lead runs through. Glue one pin into the side hole at one end of each strut, then glue the three ends together in one go. A corner must always be glued as a set of three; if you glue two ends first, the third will not fit.
3. Add two struts to each free end, always gluing a whole corner at once with pins, and work around the shape. Shorten the pins slightly for the last corners if they get in the way.
4. Before gluing each corner, run an M3 x 16 screw once into each of the three cap holes of the strut ends with the 2.5 mm hex key, then take it out. The screws cut their own thread in the 2.2 mm holes; doing it now, while the parts are loose, is easier than later.

### 4. Cut the mirror panels

You need 12 pentagons with a 135 mm edge (218 x 208 mm), cut from 3 mm clear acrylic, one per 12 x 12 in sheet, then covered on one face with one-way mirror window film. This is the film method from the original article. Two-way mirror acrylic in 3 mm is hard to buy; the 1 mm sheets sold for infinity mirrors are too thin for the 3 mm ledges in the struts.

1. Leave the protective film on the acrylic while you cut.
2. Lay the printed stencil on the sheet and trace the pentagon with a marker.
3. Cut with a jigsaw at its slowest speed and a fine blade, or with a fine-tooth hand saw. Fast cutting melts the acrylic.
4. Sand the edges flat with coarse paper. They need to be flat, not polished.
5. Peel the protective film from one face, wipe it clean and apply the mirror film to that face: spray the face and the film's adhesive side with soapy water, lay the film on, squeeze the water out from the centre with a plastic card, and trim the film to the pentagon edge with a sharp knife once dry. Mark the film side; it faces into the dodecahedron.

Dust under the film shows as bright spots, so work in a clean room and apply the film the same day you wipe the panel.

### 5. Prepare the LED strips

1. Cut the strips into 30 pieces of 17 LEDs. Cut after the 17th LED, right up against the 18th, so the whole solder pad stays on your piece. Then cut the 18th LED off the strip before you count the next 17. You lose one LED per piece but keep full solder pads at both ends. Four 1 m strips give 32 pieces.
2. Tape the pieces down and tin all six pads of each piece (5 V, data, GND at both ends) with a small bead of solder.
3. Note the data arrows. Data must flow away from the input corner along the path in the LED map ([`images/led-map.jpg`](images/led-map.jpg) in this repository). The path cannot cover all 30 edges in one line, so it jumps back nine times: at those edges a data wire runs back under the strip through the small tunnel in the strut.

### 6. Make the power lead

1. Cut red and black 20 AWG wire and a 26 AWG data wire to the lead length you want (about 2 m). Twist the three wires together with a drill for a neat, strong lead, and slide the braided sleeve over it if you use one.
2. Fit the 3-pin waterproof connector about 20 cm from the box end, so the dodecahedron can be unplugged.
3. At the dodecahedron end, solder three short 22 AWG tails to the red wire and three to the black wire, and cover the joints with heat shrink. Push the lead through the centre hole of the input corner.

### 7. Fit and wire the LEDs

Work one corner at a time and test often. Most failed builds have a 5 V to GND bridge or a data wire on the wrong pad.

1. Glue the first strips around the input corner with three dabs of super glue under each, data arrows pointing away from the corner.
2. Solder the three red tails to the 5 V pads and the three black tails to the GND pads of the three strips at the input corner. Solder the data wire to the data-in pad of the first strip.
3. At every corner, join all three 5 V pads together and all three GND pads together with two small wishbone-shaped 22 AWG links. Put heat shrink over the middle of each link before you fit it, because the links cross. Glue all three strips of a corner in place before linking, even when the data path reaches the third strip later.
4. Join data out to data in along the LED map. Before gluing a strip that has a data jump, solder a long 26 AWG wire to its data-out end, fold it back, and push it through the strut tunnel so it comes out at the input end of the strip, ready for the next strip.
5. The last strip in the data path only needs its 5 V and GND joined.
6. After each corner, measure between 5 V and GND with the multimeter. It must not read a short (near 0 ohm). Keep cut wire offcuts away from the frame.

Keep the iron tip off the LEDs and do not hold heat on a pad longer than needed, or you damage the LED next to it or melt the strut. Scratch a pad lightly with a knife if solder will not take.

### 8. Build the control box

1. Mark a spot on the end wall of the base opposite the round cable hole, at mid-height. Open it with the step drill to 11 mm, the panel hole of a DC-099 jack, and check the fit before going larger. Fit the jack with its nut.
2. Screw the Mega onto the six bosses of the box middle with M3 x 8 screws (use the bosses that line up with your board).
3. Fit the four dials in the 7 mm holes of the lid and the push buttons in the 12 mm holes. The sketch uses two buttons; the remaining holes can take spare buttons from the pack for a finished look (they stay unwired).
4. Pass the LED lead through the round 7 mm hole in the base and clamp it with the Wire Clip and two M3 x 16 screws, so a tug on the lead does not reach the solder joints.

### 9. Wire the box

| From | To | Note |
|---|---|---|
| DC jack centre (+) | 5 V of the LED lead (red) | check the adapter polarity with the multimeter first |
| DC jack sleeve (-) | GND of the LED lead (black) | |
| 1000 uF capacitor | across LED lead 5 V and GND | stripe (minus) to GND |
| LED lead 5 V | Mega 5V pin | red jumper; take it off while USB is plugged in |
| LED lead GND | Mega GND pin | always connected |
| Mega D3 | 330 ohm resistor, then LED data wire | resistor close to the Mega |
| Mega D5 | pattern button, other leg to GND | |
| Mega D4 | colour button, other leg to GND | |
| Brightness dial wiper | Mega A12 | outer legs to 5V and GND |
| Saturation dial wiper | Mega A13 | outer legs to 5V and GND |
| Speed dial wiper | Mega A14 | outer legs to 5V and GND |
| Hue dial wiper | Mega A15 | outer legs to 5V and GND |

Wire all four dials the same way round, so turning clockwise raises the value on each. Stack the base, middle and lid, drop an M5 nut into each hex pocket under the base corners and clamp the box with four M5 x 90 screws from the top. Stick felt pads under the base.

### 10. Fit the mirrors

Work in a clean, dust-free room and wipe each panel before it goes in.

1. Peel the remaining protective film and press the three panels around the input corner into the frame, film side facing in.
2. Hold them with the Cap Input end cap and three M3 x 16 screws.
3. Work around the shape, fitting panels and a Cap with three screws at each corner. Clip a Cover over each strut between the caps.
4. Set the dodecahedron on the stand.

### 11. First power-up

1. With the adapter unplugged, measure between the jack's centre and sleeve: no short.
2. Turn the brightness dial to minimum, plug in the adapter, then turn the brightness up slowly.
3. The sketch starts in the festive twinkle pattern. The pattern button steps through static colour, sparkle, comets, fireworks, marquee, PacMan and twinkle. The colour button switches between dial colour (hue and saturation dials) and a slowly cycling rainbow.
4. Feel the adapter and the lead after ten minutes of a bright pattern. Warm is fine; hot means a poor joint or a short.

### Troubleshooting

- Nothing lights: check the 5 V and GND joints at the input corner and the data wire on the data-in pad of the first strip, not data-out.
- LEDs light up to a point and stop or flicker beyond it: the data joint at that strip is bad, or that strip faces the wrong way. Follow the LED map.
- Random colours or flicker everywhere: check the shared GND between the Mega and the lead, and that the 330 ohm resistor is in the data line.
- A button does nothing or the pattern changes by itself: the button must connect its pin to GND (not 5 V) with this sketch.
- Colours dim when many LEDs are on: that is the 4.5 A limit working. Raise MAX_LED_MA only with a larger adapter and jack.
- The speed dial seems to do little in some patterns: it adds up to 31 ms per frame, which is most visible in comets, PacMan and marquee.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-infinity-dodecahedron-mirror/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=infinity-dodecahedron-mirror)
- [Bill of Material (PDF)](docs/Infinity%20Mirror%20Dodecahedron%20with%20510%20Addressable%20LEDs%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Infinity%20Mirror%20Dodecahedron%20with%20510%20Addressable%20LEDs%20-%20Build%20Guide.pdf)

## Repository contents

- `firmware/` - the Arduino sketch the guide flashes (`Infinity_Mirror_Dodecahedron/`), adapted from the author's sketch, CC BY-NC-SA 4.0.
- `print-files/` - the 11 print files (STL): strut and input strut, end cap and input end cap, cover plate, control box base, middle and lid, wire clip, stand and the pentagon stencil, unchanged from the original (the control box parts are named `Power Supply Base/Mid/Top` in the original).
- `source/upstream/` - the files attached to the original Instructable (`Instructables, published 2022-03-27, last modified 2023-04-07`): the STL files (including three older intro revisions of the caps and cover), `Print List.txt` and the original sketch in `files/`, and the author's step photos in `images/`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and the licence record.
- `images/` - cover image and the LED data-path map.

## Credits and license

Original design, files and photos: MarcoGhelfino, Infinity Mirror Dodecahedron - https://www.instructables.com/Infinity-Dodecahedron-Mirror/ (`Instructables, published 2022-03-27, last modified 2023-04-07`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, Infinity Mirror Dodecahedron, with its print files, sketch and photos, was published by MarcoGhelfino under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt` and `docs/upstream-instructable.json`). This remix, including the adapted sketch in `firmware/`, is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms.

Changes in this repository: the 5 V 30 A open-frame mains supply replaced by a 5 V 6 A plug-in adapter and a panel DC jack, so no mains wiring is needed; the sketch adapted with a 4.5 A LED current limit, buttons wired to GND, a working speed dial and one debug print removed; a Bill of Material with US-available parts and every screw size on its own row; screw lengths read from the print files; and a rewritten build guide. Print files unchanged (control box parts renamed in `print-files/`).
