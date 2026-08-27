# MIDI and Audio

How a show stops being a video player and starts being an instrument.

Any parameter with a slider can be driven by a **MIDI control** or by the
**audio** coming into the box — or by both at once, on top of the value you set
by hand.

---

## Plugging in

**MIDI** — connect a class-compliant USB MIDI controller. Keyboards, control
surfaces and footswitches all work; no drivers, no configuration. Plug it in
before powering on where you can.

**Audio** — connect a USB audio interface and feed it a microphone or a line
signal. The box analyses what it hears and splits it into three bands: **low**,
**mid** and **high**.

> Some boxes have a Pisound audio board with its own physical input gain knob.
> Boxes without one use a generic USB interface, and the level is set in
> software. See [[Settings]] ▸ Audio reactivity.

---

## The amount slider (read this first)

Bindings are **additive**. They do not replace the value you set — they ride on
top of it.

```
what you see  =  the slider you set  +  (incoming signal × amount)
```

This is the single most important idea on this page, and it is why:

- A parameter set to maximum by hand **cannot be pushed further**. Build quiet.
- **Negative amounts invert.** Set the slider high, use a negative amount, and
  the knob pulls the value *down* from where you set it. A kick drum that
  removes brightness on every hit is a completely different feeling from one
  that adds it — and often the better one.
- Removing a binding leaves your hand-set value untouched. Nothing is lost.

**MIDI amount** ranges **−2 to +2**. Beyond ±1 a controller sweeps the
parameter across its full range before the knob is all the way up, so the top of
the knob is a plateau. That is often what you want on a fader you are riding by
feel.

**Audio amount** ranges **−1 to +1**.

## Binding a MIDI control

1. Find the parameter you want to move.
2. Press its **MIDI** button. It reads `listen…`.
3. Move the knob, or press the key, you want to use.
4. It binds and the button shows what it caught.

Press the badge again to set the **amount**, to re-learn, or to remove it.

> Learn only accepts a control you move *after* arming. If you have a
> controller sending automatically — an LFO, a sequencer, a fader you just
> nudged — it will not steal an older message.

## Binding audio

Press the parameter's **audio** button and pick a band:

| Band | Follows | Try it on |
|---|---|---|
| **low** | Kick, bass | Scale, Static, Fracture Amount |
| **mid** | Vocals, guitars, snare | Colour, Trails, Tunnel |
| **high** | Cymbals, hats, air | Chromatic Aberration, Scan Lines, fine detail |

Then set its amount, remembering that negative inverts.

Start with **one** band binding per scene. Audio reactivity is convincing in
small doses and exhausting in large ones — when everything pumps, nothing does.

## Switching scenes from MIDI

Each scene can listen for its own **MIDI note** or **Program Change** number.
Send it, and the box jumps straight to that scene — not "next", *that one*.

This is the difference between a set you step through in order and one you can
navigate. A row of pads becomes a row of looks.

Set it per scene in the scene editor. In **Settings ▸ Scene switch (MIDI)**
there are two more, show-wide: one control that advances to the **next** scene,
and one that jumps to the **first**.

> Program Change is the tidier option if your controller sends it — it does not
> collide with notes you might be playing musically. Notes are more immediate on
> a pad controller. Both work; use whichever your gear does well.

## Switching shows from MIDI

**Settings ▸ Show switch** binds a note or Program Change to a whole show.

Loading a show is heavier than changing a scene — everything reloads. Use it
between numbers, not inside one. See the caution in [[Shows and Scenes]].

---

## Mapping ideas that work

**Kick → Fracture Amount, small.** The image cracks on every kick and heals
between. Keep the amount low; the effect is in the rhythm, not the size.

**Fader → Kaleidoscope Segments, negative amount.** Start mirrored, and take the
fader up to *unfold* back to the plain image. Revealing the source is a better
gesture than hiding it.

**Pad → Stutter, held.** A momentary pad on a time-domain effect is the most
musical control on the box, because you are playing it in time rather than
setting it.

**High band → Chromatic Aberration.** Hats and air shimmer the colour fringing.
Subtle, constant, and it makes the whole image feel alive.

**Knob → Post Brightness, negative.** An emergency dimmer that never requires
you to find a menu.

**Two bindings on one parameter.** A knob for the coarse position and a band for
the movement around it. They add, so you set the neighbourhood and the music
does the detail.
