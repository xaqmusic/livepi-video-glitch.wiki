# Effects and Generators

What each control does, and which ones earn their place.

Effects live at two levels. **Layer effects** apply to one layer before it is
composited. **Post effects** apply to the finished image, after everything is
stacked. The same-named controls exist in both places and they are not the same
control — a brightness lift on one layer is not a brightness lift on the show.

Everything on this page can be driven from MIDI or audio: see
[[MIDI and Audio]].

---

## Generators

Layers that draw themselves — no clip needed, and nearly free to run. Stack
them under video, over video, or use them alone.

| Generator | What it gives you | Controls |
|---|---|---|
| **Plasma** | Slow-rolling coloured fields. The classic wash | Scale, Speed, Palette |
| **Copper Bars** | Horizontal bands sliding through each other | Bars, Sharpness, Speed, Palette |
| **Fire** | Flames from an edge | Height, Direction, Palette |
| **Starfield** | Flying through stars | Density, Speed |
| **Note Lasers** | Beams that fire **when you play a note** | Direction, Palette, Speed, Fade, Width |
| **Note Blobs** | Shapes that bloom **per note** | Size, Spacing, Decay, Pixelate, Hue, Spread |

The two **Note** generators are played rather than set: they respond to MIDI
notes directly, so a keyboard part becomes visible. Put one on a layer above
video with `add` blending and play the same part you are playing anyway.

## Layer effects

### Transform
`Scale`, `Position X`, `Position Y`, `Rotation`, `Flip Horizontal`,
`Flip Vertical`.

The quiet workhorses. A slow drift on Position, or a rotation mapped to a knob,
does more for a long scene than any glitch effect.

### Kaleidoscope
`Segments`. Mirrors the layer into radial wedges. Extremely effective on
footage with strong diagonals, and a fast way to make unrecognisable abstract
material out of literal video.

### Rotozoom
`Speed`, `Depth`. Spins and zooms the layer continuously. Pairs with
Kaleidoscope — mirror first, then spin the whole mirrored image.

### Tunnel
`Amount`, `Speed`. Wraps the layer into receding perspective.

### Twister Bars
`Intensity`. Twisting vertical bars. Demoscene by temperament.

### Fracture
`Amount`, `Pieces`, `Spread`, `Drift`, `Quake`, `Rebreak`, `Jitter`, `Scatter`.

The deepest effect on the box: shatters the layer into pieces and gives you
eight ways to misbehave with them. `Amount` is the master; `Pieces` sets how
many; `Quake` and `Jitter` shake them; `Rebreak` re-shatters over time;
`Scatter` and `Spread` throw them apart.

Map `Amount` to a knob and leave the rest set. It goes from "slightly wrong" to
"completely destroyed" across one sweep, which is exactly what you want on a
drop.

### Stutter
`Stutter`, `Stutter Rate`. Captures and repeats short chunks of the layer.
Time-domain rather than image-domain, so it reads as rhythm. Map `Stutter` to a
pad or a footswitch and hit it on the beat.

### Trails
`Trails`. Each frame leaves a decaying ghost. Cheap, and instantly turns motion
into gesture. Very good under `add` blending.

### Colour Cycle
`Color Cycle`, `Color Bins`, `Cycle Speed`, `Cycle Offset`, `Palette`.
Posterises into flat bands and cycles them. The most *deliberately* digital
look available — good for a hard turn into something artificial.

### Colour
`Brightness`, `Contrast`, `Saturation` for this layer alone. Use these to sit a
layer into a stack — usually by taking it *down*, not up.

### Clip playback
`Clip Start`, `Clip End`, `Ping-Pong Loop`. See [[Clips]].

## Post effects

Applied to the whole composited image. Sparing use here; these hit everything.

### Static
`Static`, `Static Size`, `Static Brightness`, `Static Blur`.
Video noise over the image. `Static Size` between fine grain and coarse blocks
completely changes the character. A touch of it, permanently on, glues an
otherwise clean stack together.

### H-Sync Tear
`Intensity`. Horizontal tearing — a broken analogue signal. A short, sharp
burst mapped to a pad is one of the most convincing "something just went wrong"
gestures on the box.

### Chromatic Aberration
`Intensity`. Splits colour channels apart. Small amounts read as a cheap lens;
large amounts as a broken one.

### Scan Lines
`Intensity`, `Scan Line Zoom`. CRT line structure. The cheapest way to make
anything look like it came off a tube.

### Screen Curve
`Amount`. Bulges the image as if on a curved glass screen. Set it once and
leave it — it defines the whole show as "on a television" rather than "on a
projector".

### Colour
`Brightness`, `Contrast`, `Saturation` for the finished image. These two —
brightness and contrast — are also the large sliders in Live mode
([[Live Performance]]), so they are your emergency controls when a scene is too
hot or too dark for the room.

---

## Building a look that holds up

**One loud effect, not four.** Kaleidoscope *and* fracture *and* tunnel *and*
colour cycle is noise. Pick the one that suits the material and let the others
sit near zero, ready to be pushed.

**Leave headroom.** If a slider is at maximum while you are building, MIDI and
audio have nothing to add later.

**Set the frame once.** Screen Curve and Scan Lines are house style — decide
early, apply everywhere, stop thinking about them.

**Test at performance brightness.** A look dialled in on a bright laptop in a
lit room is usually far too dark on a projector.
