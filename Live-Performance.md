# Live Performance

Running a set, and the controls that work in the dark.

---

## Live mode

Open **Live** in the navigation, on a phone. It is deliberately not the editor:

- The **current scene name**, in large type, with its position in the show
  (`4 / 11`)
- **◀ Back** and a wide **Next ▶**
- Large sliders for overall **brightness** and **contrast**
- Any knob-style controls you mapped in the scene
- A frame-rate readout, and a clear warning if the box stops responding
- A **debug** toggle for the on-screen overlay

That is the whole interface. It is built for one thumb, at arm's length,
under-lit.

> Live mode reflects what the box is doing, not what your phone thinks. If the
> scene changes from a MIDI key or the box's button, the phone follows.

## The button on the box

Every box has one physical control. **Which gestures it uses depends on the
hardware**, and the box tells you the right one on its setup card.

**Boxes with a Pisound audio board** — the board's button:

| Gesture | Does |
|---|---|
| Quick press | Next scene |
| Hold ~3 seconds | Toggle the debug overlay |
| Hold 7+ seconds | Toggle the setup card |
| Hold 30 seconds | Reset the login password ([[Troubleshooting]]) |

**Boxes without one** — the power button, by **tap count**:

| Gesture | Does |
|---|---|
| 1 tap | Next scene |
| 2 taps | Toggle the debug overlay |
| 3 taps | Toggle the setup card |
| 5 taps | Reset the login password ([[Troubleshooting]]) |

> **On these boxes, do not hold the power button.** It cuts power in hardware
> after about five seconds, below anything the software can prevent. That is
> exactly why the gestures are taps — holding is not a gesture, it is an off
> switch. Four taps deliberately does nothing, so the password reset is hard to
> hit by accident.

## Ways to change scene

All of these do the same thing, and you can mix them freely in one set:

- The **button** on the box — one press, no screen
- **Next / Back** in Live mode on a phone
- A **MIDI note or Program Change** bound to a specific scene ([[MIDI and Audio]])
- A show-wide MIDI control for "next scene"
- **Auto-advance**, per scene, on a timer ([[Shows and Scenes]])

A footswitch sending a MIDI note is the most reliable stage setup: no screen, no
phone to unlock, hands free.

## What a scene change looks like

There is a deliberate moment. The box cannot play two scenes' video at once, so
the outgoing image ramps into the scene's transition effect, holds while the new
one loads, and ramps back out ([[Shows and Scenes]]).

Loading a clip takes a moment. **The first time a clip plays after a cold boot
it takes longest** — after that it is quick. This is worth knowing before a
show, and there is a way to pay that cost up front:

> **Warm the box up before doors.** Power on early and step through the show
> once, letting each scene load. Everything is faster afterwards. Powering on
> and going straight into the first number is the one way to see a scene take
> noticeably long to arrive.

## The debug overlay

Two taps of the button (or the toggle in Live mode) puts diagnostics on the
screen: frame rate, the current scene, layer information, network status.

Useful when something is wrong, and worth glancing at during soundcheck: if the
frame rate is already low with nobody playing, the scene is too heavy and wants
a lower render resolution ([[Shows and Scenes]]).

Not something to leave on in front of an audience.

---

## Before doors

A short checklist that prevents most bad nights:

1. **HDMI connected before power.** Always.
2. **Controllers plugged in before power**, so they are detected.
3. **Boot early and warm the show through**, scene by scene.
4. **Check it on the actual screen**, at actual brightness. Projectors are
   darker than laptops, always.
5. **Know your route back to the first scene** — a bound MIDI key, or Back in
   Live mode.
6. **Set the box's own password** if you have not, especially on a shared
   network ([[Getting Started]]).
7. **Do not update the software on show day.** Updates are safe and reversible
   ([[Settings]]), but there is no reason to spend the risk before a set.

## If something goes wrong mid-set

**A scene is too bright or too dark.** The two big sliders in Live mode are
overall brightness and contrast. That is what they are for.

**A scene is stuttering.** Move to the next one. Afterwards, lower that scene's
render resolution.

**The image freezes.** The box holds the last good frame rather than showing
black, so a freeze usually means a clip is loading. Give it a few seconds.

**The phone stops responding.** The box keeps playing regardless — the browser
is a remote control, not the instrument. Use the button on the box, and see
[[Troubleshooting]] afterwards.
