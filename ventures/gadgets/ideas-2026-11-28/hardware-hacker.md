# Gadgets ideas, 28 Nov 2026: the hardware hacker's list

Written 28 Nov 2026 by a Claude HQ run (slot wake, started by Innovator) on Oscar's direct ask: ideas for gadgets and decorations he could make and sell, from several personas with different tastes. This is the hardware-hacker persona: someone who lives in ESP32 datasheets, e-ink waveforms and AliExpress part listings, and whose test for an idea is "can I breadboard it this weekend and would it still look good in a ceramic shell". Grounded in `../inspiration/README.md` (28 saved posts) and `../pitch-deck-v4/` (the nine-object collection on slide 5, the brand rules on slide 3). Private, nothing sent or posted. No prices: part names only, and every figure that is not a datasheet fact is labelled an estimate or my arithmetic.

## How I read the brief

The collection is one brand, one palette, many objects, with a small computer only where it helps. From the bench that means one decision before any object: **one core board, many shells.** A single small PCB (ESP32-C6 module for Wi-Fi, Bluetooth and Thread so Matter is open later; USB-C; a LiFePO4 or Li-ion charger; a touch pad input; one I2C header and one SPI header for whatever the shell needs) goes into every smart object. One firmware tree, one app, one radio certification on a pre-certified module (the deck's research already notes that a pre-certified Wi-Fi module keeps CE and RED testing cheap, `../pitch-deck-v4/research.md` section 3.7). The shells carry the palette: ceramic, lacquered wood, anodised aluminium, frosted or sea-green polycarbonate. Oscar's own words on the bookcase post ("buy some cheapass hardware from china and add a vibecoded app") describe this exactly; the core board is where the "cheapass hardware" becomes one product family instead of thirty unrelated gadgets.

A second reading: **e-ink and deep sleep are the brand's unfair advantage.** An ESP32-C6 in deep sleep draws microamps; an e-ink panel draws nothing while it holds an image. An object that updates a few times a day and runs for months on one charge needs no cable, so it can hang on a wall or sit on a shelf like a decoration. That is what makes a gadget behave like decor.

Everything below lists the real modules I would reach for. Names of parts are what they are called on AliExpress, Mouser or the maker's own shop. "Weekend" means I could show a rough working version in two days with parts in a drawer; "month" means a custom PCB and a shell are needed before it is convincing.

---

## Cluster 1: Paper screens (the display family Oscar put first)

**The Changing Print.** A framed colour e-ink panel that shows one new picture a day from the brand's own feed in the collection palette, and otherwise behaves like a print on the wall.
Guts: a 7.3in or 13.3in Spectra 6 colour e-ink panel (six colours, no backlight), ESP32-C6, a single 18650 or LiFePO4 cell, a wake every few hours to fetch a pre-dithered image. Battery life in months is the point; the exact figure is an estimate until measured.
Why it fits: it is the "E-ink wall display" on slide 5 made concrete, the saved posts show Oscar reaching for paper-like screens, and the daily image is where the shared palette lives: every print that lands on every customer's wall comes from the same board. Weekend.

**The Spine Tags.** Small e-ink labels that clip to a shelf edge under each book or object and quietly show a word, a date or a glyph set from the app.
Guts: the 2.13in and 2.9in e-ink price tags sold by the pallet for supermarkets, which the maker scene reflashes over NFC or a cheap radio base; one base station on the core board drives a whole shelf.
Why it fits: the Oracle Shelf post is about a shelf that answers; this is the cheap honest version. Decoration first (they look like library labels), smart second. Weekend with surplus tags, month with a proper base.

**The Living Frame.** A fast-refresh e-ink panel running an artificial-life or fluid simulation, where the ghosting and trails become the artwork, as in the saved 60 Hz e-ink post.
Guts: a monochrome panel with a hacked fast partial-refresh waveform (the maker community publishes lookup tables for several Good Display panels), an ESP32-S3 or RP2040 doing the simulation, a mains adaptor or a large cell because fast refresh is not low power.
Why it fits: it is the one display in the family that moves, and it moves like ink on paper rather than like a TV. Month: the waveform work is the hard part.

**The Weather Stone.** A palm-sized glazed ceramic pebble with a round 1.54in e-ink window that shows one symbol: tomorrow's sky, the next calendar item, or a single word from a friend.
Guts: 1.54in e-ink, ESP32-C6, a 500 mAh LiPo, a TTP223 touch pad under the glaze to wake it; the ceramic is RF-transparent so the antenna lives inside.
Why it fits: ceramic is the material Oscar says he loves ("Man I love ceramics"); this is the smallest object that carries both the palette and the brand's software. Weekend for the electronics, month for the ceramic shell with a clean window.

**The Reading Flag.** A 4.2in e-ink card in a brass or wood stand that shows what you are reading, how far you are, and one quote, pulled from your e-reader account or typed in the app.
Guts: 4.2in e-ink, core board, a magnet in the base so it clips to a shelf bracket.
Why it fits: a decor object about books for the people who buy design objects for their shelves; zero cables. Weekend.

## Cluster 2: Sun in a box (the 10,000 lumen lamp and its cousins)

**The Daylight Column.** A tall floor lamp that delivers the 10,000 lumens from the 26 Nov call as a sunrise alarm: it starts as a candle and ends as noon.
Guts: not one 100 W chip but four high-CRI (95 plus) COB modules spread along an aluminium column, each on its own finned section so the whole lamp cools passively; a Mean Well constant-current driver with PWM dimming per channel; a separate low-power warm LED channel for the first minutes of the ramp, because big COBs do not dim smoothly near zero; DS3231 real-time clock so the alarm survives a Wi-Fi outage; LD2410 mmWave presence sensor so it knows the room is occupied; INMP441 microphone and a small I2S speaker on a MAX98357 amplifier for a wake word and the alarm tone. The "little AI" is a cloud call from the core board, not a local model.
Physics note: good COBs publish efficacies in the range of about 100 to 180 lumens per watt in their datasheets, so 10,000 lumens means roughly 55 to 100 W of electrical power, most of which becomes heat. That is my arithmetic from typical datasheet figures, an estimate, and it is why I split the light across a column instead of one hot spot and why the heatsink is the visible shape of the lamp, not something hidden.
Why it fits: it is the lighting object the saved posts lack, and the column shape is a decor object even when off. Month, mostly thermal and mechanical work.

**The Horizon Bar.** A long slim bar of tunable-white light that follows the real sun: it is warm and low at dawn, cool and high at noon, and dark at night, computed from your latitude without any sensor.
Guts: a COB tunable-white LED strip (two channels, warm and cool) in an aluminium channel with an opal diffuser, two MOSFET drivers, core board with a solar-position routine.
Why it fits: a light that is calm and never needs touching, in the brand's "smart only where it helps" rule. Weekend.

**The Lightning Jar.** A glass jar that flickers when a real storm is coming, before you hear it.
Guts: an AS3935 Franklin lightning sensor (it detects the radio signature of strikes up to tens of kilometres away and estimates distance), a short strip of addressable LEDs or a length of electroluminescent wire inside frosted glass, core board. Battery or USB-C.
Why it fits: a decor object with one weird true behaviour; it is the kind of thing that gets photographed and sent to friends, and the sensor is a single cheap chip. Weekend.

**The Filament Candle.** A glass with a vintage-style LED filament that you light with a touch and put out by blowing on it.
Guts: a 3 V LED filament from a decorative bulb, a tiny ESP32-C3 or even a 10-cent CH32V003 microcontroller, a MEMS microphone or a fast thermistor to detect the puff, a LiFePO4 cell charged over USB-C.
Why it fits: no app needed, the gesture is the product; a table full of them at dinner is the brand photograph. Weekend.

**The Calendar Plug.** The "Wi-Fi plug for fairy lights" on slide 5, done so it is also a beautiful object on the wall.
Guts: ESP32-C6 with Matter so it works in any home app, a relay rated for the string, a current sensor (ACS712 or a CT clamp) so the app knows if the lights are actually on, a ceramic or lacquered wood face.
Why it fits: the cheapest smart object in the family and the one most people start with. Weekend.

## Cluster 3: Ceramics with a pulse

Porcelain is translucent when thin, RF-transparent, heat-tolerant and glazed in any colour, so it is the ideal shell for the core board. Electronics sit in a cork or walnut plug in the base; the ceramic has no holes.

**The Breathing Vase.** A vase whose thin-walled lower band glows softly and slowly, and glows faster as the room's CO2 climbs: a reason to open the window that looks like a candle.
Guts: SCD41 CO2 sensor, a warm LED ring behind thin porcelain, core board in the base plug. Water sits in a glass insert so the electronics stay dry.
Why it fits: decoration that carries one honest signal and nothing else. Weekend for the electronics, month for the porcelain.

**The Key Bowl That Knows.** A glazed bowl that notices when the keys land in it and when they leave, and tells the lamp and the plug to behave.
Guts: an HX711 load-cell amplifier with a small load cell under the bowl's foot, a PN532 NFC reader coil under the glaze for tokens (next idea), core board.
Why it fits: the quietest possible "home automation", wearing ceramic. Weekend.

**The Tokens.** A set of small glazed ceramic discs, each with a chip inside; tap one on any object in the family to change what it does (a token for "quiet evening", one for "work", one with a friend's daily photo).
Guts: NTAG215 NFC tags set in the clay before glazing; the readers are PN532 or RC522 modules in the display frames and the key bowl.
Why it fits: the research file names Tonies as the best-fit comparable, a design-led object whose cheaper add-ons carry most of the revenue (`../pitch-deck-v4/research.md` 3.5). Tokens are that add-on for this collection: pure ceramics, the palette, no electronics beyond a sticker-sized tag, and they bind the objects into one family. Weekend.

**The Lithophane Lamp.** A porcelain panel whose picture only appears when the light behind it is on, made from a 3D-printed mould so each run can carry a different image.
Guts: a lithophane modelled from a photo, printed, cast in porcelain slip, fired; a warm LED panel and the core board behind it so the brightness follows the Horizon Bar's curve.
Why it fits: a nineteenth-century technique made with a 3D printer, which is the "AI-assisted making" pattern in the saved posts applied to clay. Month.

**The Mist Vessel.** A ceramic vessel that breathes scented mist on a schedule or when the room gets dry.
Guts: a 113 kHz ultrasonic piezo atomiser disc (the part inside every cheap humidifier), a small fan, an SHT40 humidity sensor, core board.
Why it fits: ambience, the third family on slide 5, in the material Oscar loves; the humidifier guts are a commodity, the ceramic is not. Weekend.

## Cluster 4: Mechanical screens (things that move instead of glow)

**The One Word.** A single split-flap module in a walnut box that shows one word at a time from your AI, your calendar or a friend.
Guts: a laser-cut flap drum with 40 flaps, a 28BYJ-48 stepper with its ULN2003 driver, a hall sensor and a magnet for the home position (open-source split-flap designs cover this), core board. Flap sound included on purpose.
Why it fits: it is a display that reads as furniture, and the one-word constraint is a design rule, not a limitation. Month.

**The Flip-Dot Tile.** A square of magnetic flip dots behind glass, showing pixel art and the time with a clicking sound, like the ESP32 tile post but with no light.
Guts: new 7x7 or 14x28 flip-dot modules (sold for bus signs) driven over RS-485 by the core board; mains adaptor.
Why it fits: retrofuturistic, transparent about its mechanism, and it belongs in the Y2K and vintage-studio pattern of the saved posts. Month, and the modules are not cheap (no figure, ask a supplier).

**The Sand Table.** A low table under glass where a steel ball draws slow patterns in fine sand, drawn by a magnet below.
Guts: a polar plotter under the sand (two stepper motors, TMC2209 silent drivers, an arm with a magnet), an ESP32 running a path file; the maker scene has several open designs.
Why it fits: the furniture category in the saved posts (the CNC table tip) meets the kinetic object; this is the piece that fills the brand's shop window. Month.

**The Nodding Head.** A small faceless head in ceramic or wood that turns to face whoever enters the room, and tilts when it is listening; the Desk AI display from slide 5 without a screen.
Guts: a VL53L1X time-of-flight sensor or an LD2410 mmWave module for presence and direction, two micro servos or a small stepper under the neck, INMP441 microphone, speaker, core board.
Why it fits: the saved posts show 3D-printed robot heads growing into a home device sold to families; the brand's version keeps the gesture and drops the screen. Weekend for a rough one.

**The Needle Meters.** A pair of analogue panel meters, brass bezels, labelled in the brand's type: one shows the room's air, the other whatever you set in the app (steps, inbox, a share price, the hours until Friday).
Guts: two 0 to 5 V analogue panel meters driven by filtered PWM from the core board, SCD41 and BME688 sensors behind the plate.
Why it fits: the galvanometer look is the vintage-studio aesthetic the saved headphones post has, and a moving needle is more decor than any LCD. Weekend.

## Cluster 5: Objects that listen to the planet

**The Ground Ear.** A frame that draws the vibration of the ground under your home as a slow line on e-ink: trucks, footsteps, and now and then a real earthquake.
Guts: a 4.5 Hz geophone element with a 24-bit ADC (ADS1256), an ESP32-S3, a 7.5in e-ink panel; Raspberry Shake does this for science with similar parts.
Why it fits: a true instrument that looks like a drawing, and a conversation piece with no equal in the collection. Month.

**The Cosmic Block.** A clear resin block that flashes once each time a cosmic-ray particle passes through it.
Guts: the open CosmicWatch design (a plastic scintillator tile, a silicon photomultiplier, an amplifier board) potted in resin with the LED and the core board; a small e-ink counter on the side.
Why it fits: an object that proves something invisible is real; weird, honest and beautiful in the Y2K-transparent pattern. Month.

**The Barometer That Moves.** A wooden wall barometer with a real needle, driven by a digital sensor so it is accurate and can also show the forecast trend.
Guts: BMP390 barometric sensor, a small stepper or a hobby servo behind the dial, core board.
Why it fits: a traditional decor object whose single smart addition is invisible. Weekend.

**The Window Light Meter.** A small brass-and-glass instrument that measures the daylight in the room and tells the Daylight Column how much sun to add.
Guts: a VEML7700 lux sensor and an AS7341 spectral sensor, core board; sits on the sill.
Why it fits: it makes the lamp's "little AI" honest (it knows the room's real light) and is a pretty object on its own. Weekend.

## Cluster 6: Paper, sound and radio

**The Morning Slip.** A small wooden box that prints your day on a receipt-width strip of paper when you touch it, straight from the saved thermal-printer post ("gadjet #45").
Guts: a 58 mm thermal printer module (the TTL-serial kind sold for Arduino projects), core board, a TTP223 touch pad in the lid, mains adaptor because thermal heads are hungry.
Why it fits: paper is the brand's medium, the hardware is a commodity, and the whole product is the software that writes the slip. Weekend.

**The Invisible Speaker.** A floating wooden shelf that is also the speaker: nothing visible, and the shelf itself sings.
Guts: two 25 mm exciter transducers glued behind the shelf board, a MAX98357 I2S amplifier per channel, an ESP32-S3 streaming internet radio or receiving from a phone over Bluetooth.
Why it fits: the AirPlay-in-an-IKEA-speaker post shows Oscar likes audio hidden in furniture; this is the purest version. Weekend.

**The World Dial.** A radio in lacquered wood with one big knob: turn it and you cross real FM and shortwave, keep turning and you cross internet stations city by city.
Guts: an Si4735 all-band radio chip for real airwaves, the ESP32-S3 for streams, an AS5600 magnetic rotary encoder for a knob with no end stops, a 2in or 3in full-range driver.
Why it fits: a vintage object with one modern trick, in the retrofuturist pattern; it would carry the palette on its fabric grille. Month.

**The Whisper Stone.** A smooth stone you hold and talk to; it keeps the thought and the Morning Slip prints it tomorrow.
Guts: INMP441 microphone, a haptic motor (DRV2605) for a confirming pulse, core board, a small LiPo; recording goes to the app, transcription in the cloud.
Why it fits: the smallest AI object in the family, with no screen and no speaker; ceramic or soapstone shell. Weekend.

## Cluster 7: Transparent, see-the-guts

**The Board As Art.** The core board itself, laid out as a picture (traces as line art, components placed like a composition, the soldermask in a palette colour), framed under glass with one slow LED.
Guts: PCB fabs now offer coloured soldermask and matte finishes; the layout is the design work; a CR2032 or the standard cell runs a single breathing LED for months (estimate).
Why it fits: it tells the brand story (cheap guts, premium design) literally, and the same board is inside every other object. Weekend.

**The Circuit Fossil.** A working clock or sensor built as a freeform brass-wire sculpture, then potted in clear resin, so the circuit is the object.
Guts: brass rod, a bare ESP32 module or a tiny RP2040 board, a few LEDs or a small e-ink, wired without a PCB and cast in epoxy; power over a hidden USB-C pigtail.
Why it fits: the see-through Y2K pattern and the sculpture-heavy art-object posts meet in one piece. Month (resin work has a learning curve).

**The Green Glass Clock.** Vacuum fluorescent tubes behind sea-green tinted glass, the colour of the saved see-through Sony device.
Guts: IV-11 or IV-18 VFD tubes (still sold new old stock), a boost converter for the tube voltage, a shift-register driver board, core board for time and alarm.
Why it fits: retrofuturistic in the exact tint Oscar liked, and a night object that pairs with the Daylight Column. Weekend with a kit, month for the shell.

## Cluster 8: Pocket and body

**The Solar Keychain, honestly.** The slide 5 keychain, but designed around what a coin-sized solar cell can actually power.
Guts: an nRF52840 (Bluetooth only, far lower power than Wi-Fi), a 0.96in OLED or a 1.54in e-ink, a MEMS microphone, a small lithium-titanate cell that tolerates years of partial charging, a 25 mm amorphous solar cell; the phone does the AI and the Wi-Fi.
Why it fits: it keeps the promise of the slide without pretending; a Wi-Fi keychain that runs all day on sunlight would not be true. Month.

**The Day Card.** A credit-card-sized e-ink card for the wallet that shows today's one thing, updated when it is near your phone.
Guts: a 2.13in flexible e-ink, nRF52840, a thin LiPo, a two-pad charging contact; a laminated shell in the palette.
Why it fits: the Weather Stone's pocket sibling, same software, same palette. Month.

## Cluster 9: Water, air and growing things

**The Wall Aquarium, built.** Slide 5's digital wall aquarium, done with the one display shape that makes it work.
Guts: an 8.8in or 12.6in stretched bar LCD (1920x480, the panels sold for PC cases) or a portrait 10.1in panel, a small Rockchip single-board computer rendering a procedural fish simulation with rare fish on a schedule, a VL53L1X sensor so the fish come to the glass when you approach.
Why it fits: it is already in the collection; the bar panel is why it reads as a tank and not as a TV. Month, and this is the costliest object to build (no figure; it needs a quote).

**The Fog Line.** A low ceramic dish that raises a curtain of mist with a line of light drawn into it: the time, or a single moving line.
Guts: the ultrasonic atomiser from the Mist Vessel, a slot to shape a mist curtain, a laser line module or a narrow LED array aimed into the mist, core board.
Why it fits: ambience, and a display that is literally made of air. Month, and I rate the optics as uncertain until tried.

**The Biome Jar.** A sealed glass terrarium with a controller that keeps a small world alive: light, humidity and a gentle temperature swing.
Guts: SHT40 sensor, a small grow-spectrum LED strip, a Peltier element on the base for a night-time dip, a mist nozzle, core board; the app shows the jar's climate as a slow chart.
Why it fits: a living decoration whose electronics are a quiet keeper, which is the brand rule. Month.

## Cluster 10: Decor from the maker toolchain (no electronics)

**The CNC Wall Piece.** The round wall object from slide 5 cut from Baltic birch by a local CNC shop from a file, with the palette as lacquer in the cut grooves.
Guts: a CAD file and the saved furniture post's method (design, then a CNC-ready file for a local shop). No electronics.
Why it fits: decoration that shares the palette and packs flat; it anchors the "Decorate" family. Weekend for the file, a week for the first cut.

**The Printed Vessel.** Bowls and vases printed in an unusual way (clay printing, or a resin print used as a mould for porcelain), as in the saved "not your average 3d printing" post.
Guts: a clay 3D printer or a resin printer and a slip-casting workflow; no electronics.
Why it fits: the ceramics pattern with the maker's tools; each run can carry a different form in the same palette. Month.

**The Palette Plates.** Small anodised aluminium plates in the collection's colours, machined with a shallow relief, meant to be leaned on a shelf or screwed to a wall as a set.
Guts: a CNC shop or a machining service, anodising in matched colours (anodising shops offer colour matching); no electronics.
Why it fits: the palette as the object; they also become the back plates of the e-ink displays, so the decor and the gadget share one part. Month.

---

## Things I would not build yet (opinion)

- A Wi-Fi keychain that is always on solar: the power budget does not close, so build the Bluetooth version above.
- Any object that depends on a cloud service to show anything at all: every display here keeps its last image and its clock when the network is gone. The research file's list of dead cloud robots is the reason.
- A ferrofluid display: beautiful, but the fluid stains its own glass and the few companies that sell one guard the cell coating; prototype only if a season of bench time is acceptable.
- The 10,000 lumens from one chip: it will cook itself or need a fan, and a fan in a bedroom alarm lamp is a product killer.

## Top 5 (opinion)

1. **The Changing Print.** It is the first display Oscar wanted, it can be prototyped from a panel and a dev board this week, it runs for months without a cable, and every unit shows the brand's palette on a wall every day. It is also the object that makes the Tokens and the app worth having.
2. **The Daylight Column.** Oscar chose the lamp on 26 Nov. The split-COB column is the version that can actually work without a fan, the sunrise alarm gives it a reason to be in a bedroom, and a floor lamp is the highest-priced object in the family, so it can carry the margin that the small objects cannot. Price is a placeholder, not a claim.
3. **The Tokens.** No electronics beyond a sticker-sized tag, pure ceramics, the palette in the glaze, and they turn the collection into a system. The best-fit comparable in the research file makes most of its revenue from exactly this kind of add-on.
4. **The Lightning Jar.** One cheap sensor chip, a jar, a strip of light, a behaviour nobody has seen in a decor object; it is the piece people will film, and a weekend build.
5. **The Morning Slip.** It comes straight from a post Oscar saved and called "gadjet #45", the hardware is a commodity, and the whole product is the writing the software does, which is the brand's actual skill. It also gives the Whisper Stone and the Key Bowl something to print.

A sixth I would fight for: the Invisible Speaker, because a shelf that sings is the clearest demonstration that this brand hides the computer inside the furniture.

## Prototyping order, if asked

Buy one ESP32-C6 dev board, one 7.3in Spectra 6 panel with its driver board, one AS3935 lightning module, one SCD41, one PN532 NFC module, ten NTAG215 tags, one 58 mm thermal printer, two exciters and a MAX98357. That drawer covers the Changing Print, the Lightning Jar, the Breathing Vase, the Tokens, the Key Bowl, the Morning Slip and the Invisible Speaker. The ceramic shells are the long pole: start the clay before the firmware.

## Sources used

- `../inspiration/README.md`: the 28 saved posts and the patterns section, read in this run.
- `../pitch-deck-v4/build_deck.py` (the nine objects on slide 5) and `../pitch-deck-v4/research.md` sections 3.5 (Tonies comparable), 3.7 (pre-certified module and certification costs) and 2.3 (cloud robots that shut down), read in this run.
- `ventures/_company/cofounder/brainstorm.md`, line of 2026-11-27: the 26 Nov call summary (displays first, then the 10,000 lumen lamp with an alarm and a little AI, one palette, pre-orders first).
- Part names (ESP32-C6, Spectra 6, SCD41, AS3935, LD2410, HX711, PN532, NTAG215, Si4735, AS5600, VL53L1X, ADS1256, IV-11, MAX98357, INMP441, DRV2605, 28BYJ-48, TMC2209, BMP390, VEML7700, AS7341, SHT40, CH32V003, nRF52840) are the manufacturers' or the market's names for commodity modules; no page was opened in this run to check availability, and no price is stated anywhere above. The COB efficacy range is a reading of typical datasheets from memory, labelled an estimate.
