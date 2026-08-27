# Troubleshooting

Common problems, in rough order of how often they happen.

---

## I can't reach the box

**Try the numeric IP.** The `livepi-XXXX.local` address relies on a discovery
protocol some networks block. The setup card on screen shows the IP as well —
bring the card back with the box's button ([[Live Performance]]).

**Check you are on the same network.** After the box joins your Wi-Fi, its own
hotspot closes. A phone still trying to use the hotspot has nowhere to go. See
[[Getting Started]].

**The box is fine regardless.** The browser is a remote control, not the
instrument — losing it does not stop playback, and the button on the box still
changes scenes.

## I've forgotten the password

There is a physical recovery gesture, because a box with no keyboard needs one.

- **Pisound board:** hold its button for **30 seconds**
- **Otherwise:** tap the power button **5 times**

This resets the **web login** back to the factory code and puts the setup card
back on screen so you can read it. Nothing else is lost — shows, clips and
settings are untouched.

> Anyone with physical access to the box can do this. That is deliberate: with
> no keyboard there is no other way back in. It also means the power button is a
> live credential reset — worth knowing if the box sits somewhere public.

> **Never hold the power button** on a box without a Pisound board. It cuts
> power in hardware after roughly five seconds. The gesture is taps.

## The picture stutters

**Reduce the scene's render resolution** ([[Shows and Scenes]]). This is the
first and usually the only fix. The output stays full size.

**Count your clip layers.** Two video clips is the working limit, and two 1080p
clips is past it on a Pi 4. Generators and stills are nearly free — a heavy
scene is almost always a video-decoding problem. See [[Clips]].

**Check the debug overlay** during soundcheck. A frame rate already low with
nothing playing means the scene is too heavy, not that the box is failing.

**Let thermal rescue do its job.** If it drops resolution mid-set, the box is
protecting the show ([[Settings]]).

## A scene takes a long time to appear

**Cold boot.** The first time a clip plays after power-on is the slowest it will
ever be. Warm the show through before doors and it goes away — see the
pre-show checklist in [[Live Performance]].

**Mid-set, unexpectedly.** Something else is competing for the box: an upload or
a clip conversion still running. Do those before the show, not during
([[Clips]]).

## The image is frozen

The box holds the **last good frame** rather than going black when a clip is
loading, so a short freeze is normal at a scene change.

If it stays frozen for more than a few seconds, change scene from the box's
button. If the button also does nothing, power-cycle: the box comes back into
its show, and nothing you built is lost.

## Nothing on the screen at all

**HDMI must be connected before power.** Connect it, then restart the box.

**Check the boot sequence.** You should see start-up text, then `LivePi is
booting` with a spinner. If you never see that, it is not reaching the software
— suspect power, the cable, or the memory card.

## My controller isn't doing anything

**Plug it in before powering on** where you can, and restart if you did not.

**Check the binding is on the right thing.** The same-named control exists on a
layer and on the whole image, and they are different controls
([[Effects and Generators]]).

**Check the amount is not zero**, and remember bindings are *additive* — a
parameter already at maximum has nowhere left to move ([[MIDI and Audio]]).

**Learn only accepts a control you move after arming.** Arm, then move it.

## Audio isn't driving anything

**Check the interface is plugged in and the source is actually running.**

**Turn on automatic level adjustment** for a microphone ([[Settings]]) — a quiet
room with unity gain barely registers.

**Try the low band first**, mapped to something obvious like Static, with the
amount at maximum. Confirm it moves at all, then dial it back to taste.

## An update didn't work

**The box handles this itself.** A version that will not start properly is
rolled back automatically, and one that fails twice is abandoned in favour of
the previous version. You should find the box running its old software.

Check **Settings ▸ Software update** for the version it is on now. The box keeps
a record of what happened that survives restarting.

## Something is badly wrong

Power-cycle first — on a box without a Pisound board, use the **wall socket**,
not a long press of the power button.

Your work is safe. Shows, clips and settings live on a separate part of the
memory card from the software, so neither an update nor a re-install of the
software touches them.

---

## Reporting a problem

Useful things to include:

- The **version**, from Settings ▸ Software update
- Which **board** it is — Pi 4 or Pi 5
- What was on screen, and what you were doing
- Whether the **debug overlay** showed anything unusual
- Whether it survives a restart
