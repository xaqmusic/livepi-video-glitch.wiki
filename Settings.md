# Settings

The gear menu, section by section. These are box-wide preferences — they apply
to every show.

---

## Password

The web login. Change it from the factory code as soon as you have the box; the
factory code is printed on the screen for anyone in the room to read.

Changing it affects the **web interface only**. The box's hotspot key stays the
factory code, so a password change never locks you out of connecting to it.

Lost it? There is a physical recovery gesture — see [[Troubleshooting]].

## Setup card

Whether the connection card (hotspot name, address, QR code) appears on screen
at boot.

It hides itself permanently after the first successful login, so most boxes
never need this. Turn it back on if you are handing the box to someone else, or
teaching someone to connect. You can also toggle it live with the box's button
([[Live Performance]]).

## Scene switch (MIDI)

Two show-wide controls:

- **Next scene** — advance through the show
- **First scene** — jump back to the top

Press **Learn**, then move the control you want. These are global. To make a
control select *one specific scene*, that binding lives in the scene itself —
see [[MIDI and Audio]].

## Performance

**Thermal rescue** *(on by default)* — when the box gets hot, it lowers the
internal render resolution automatically so a heavy set degrades gently instead
of stuttering. The output stays full size; the image is scaled up.

Leave this on. It is the difference between a set that softens slightly in the
last three songs and one that falls apart.

**Use a transition when entering thermal safety** *(off by default)* — whether
the resolution drop is masked with the scene's transition effect. Off, the
scene restarts quietly at the lower resolution. On, you get a deliberate glitch
instead of a small hitch.

Off is the better default: a random burst of static that you did not trigger is
more distracting than a brief settle. Turn it on if your set is glitchy enough
that nobody could tell.

## Show switch

Bind a MIDI note or Program Change to a **whole show**, so you can change sets
without a screen.

Loading a show reloads everything — use it between numbers, not inside one.

## Boot splash

An image shown on the screen while the box starts up. Without one, boot is
plain black.

This is worth setting. Start-up takes a little time, and if it ever happens
where an audience can see it, your own artwork is far better than an empty
screen. A band logo works well.

**Suggested image: around 1920×1080, PNG or JPEG.** It is centred and fitted to
the screen without cropping, so any aspect ratio works — 1920×1080 simply
matches most displays exactly.

**Applies at the next boot.**

## Startup screen

Whether the Raspberry Pi's pink network-install screen with a QR code appears at
power-on, *before* LivePi starts.

Turning it **off** is the only way to get a fully black start-up, and it stops
the box inviting anyone watching to reinstall its operating system — rarely what
you want on a projector.

Two things to know:

- It is stored in the board's own firmware, so it **survives re-flashing the
  memory card**. Writing it takes about 15 seconds, and the interface warns you
  not to power off while it happens.
- It **removes network-install as a recovery option** for this board. That
  matters only if you later need to rebuild it without a working card.

**Applies at the next power-on**, not the next reboot.

## Audio reactivity

Settings for how the box hears — see [[MIDI and Audio]] for how to use it.

**Level smoothing** — lower reacts faster and jitters more; higher is steadier
and lags. This smooths the *overall* level only; the low/mid/high bands stay
fast regardless, so rhythmic mappings are unaffected.

**Automatic level adjustment** *(on by default)* — normalises to the room, so
quiet and loud passages both use the full range. Right for a **microphone**.

Turn it **off** for a **line signal** patched in, where you want the dynamics
you actually sent, and set the level at the source instead.

## Software update

Where you upload a new version of the LivePi software. It also shows the
version the box is currently running — useful when reporting a problem.

Updates are a single file the box verifies before installing. The process is
built to be safe:

1. The file is checked for corruption
2. The new version is installed alongside the old one
3. The box restarts into it
4. It must prove it is working within about thirty seconds
5. If it cannot, **the box rolls itself back automatically**

If a version fails to start properly across two attempts, it is abandoned and
the previous one is restored. **You cannot break the box with an update**, and
the previous version stays on the card.

**Your shows, clips and settings are never touched by an update.** They live on
a separate part of the card from the software.

> Not on show day. It is safe, and it is still not worth doing an hour before
> you play.

---

## What is *not* here

Some things are deliberately per-scene rather than global, because they are
creative choices rather than preferences — render resolution, transitions,
auto-advance, and per-scene MIDI. See [[Shows and Scenes]].
