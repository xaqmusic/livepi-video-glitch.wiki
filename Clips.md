# Clips

Getting your own video and images onto the box.

---

## Uploading

**Clips** in the navigation is the library. Drag files in, or use the file
picker.

The box **re-encodes everything you upload** into a form its hardware decoder
can play smoothly. You do not need to prepare files in advance — upload what
you have. Conversion runs in the background and a banner tracks its progress;
large files take a while, and you can keep working meanwhile.

What comes out the other side:

- **Video** → H.264, capped at **1080 lines tall**. Wider-than-tall footage
  keeps its aspect; a 4K file is scaled down, not cropped.
- **PNG** → stays PNG, so **transparency is preserved**. This is what you want
  for a logo or an overlay.
- **JPEG** → stays JPEG.

Every clip gets a thumbnail so the library is browsable at a glance.

> **Upload before the show, not during.** Conversion competes with playback for
> the same processor. It is safe, but a big upload mid-set can cost you frames.

## Choosing footage that performs well

The box is a video *synth*, not a video *player* — footage is raw material.

**Loops beat one-shots.** A scene may be on screen for eight bars or eight
minutes. Something that loops invisibly is worth more than something with a
beginning and an end.

**Motion survives mangling; detail does not.** By the time a clip has been
kaleidoscoped, fractured and run through scan lines, fine detail is gone.
Strong shapes and strong movement read from the back of the room.

**Dark footage stacks better.** With `add` or `screen` blending, dark areas let
the layer underneath through. Bright footage flattens everything below it.

**720p is the sweet spot.** Two 720p clips play comfortably together. Going to
1080p buys detail you will probably destroy anyway, and spends the headroom you
need for a second layer. See the budget note in [[Shows and Scenes]].

## Trimming

You do not trim in the library — you trim **per layer**, in the scene. Two
parameters, `Clip Start` and `Clip End`, set the section that plays.

The same clip can appear in three scenes trimmed three different ways, with no
duplicate files. Trim points are part of the scene, not the clip.

## Ping-pong loops

A clip that does not loop cleanly usually can, if you play it forwards then
backwards. Turn on **Ping-Pong Loop** on the layer.

Behind the scenes the box *bakes* this: it builds a new file containing the
forward pass followed by a pre-reversed pass, so playback stays an ordinary
forward loop. The hardware decoder cannot run in reverse, and this is how that
limitation is sidestepped without you thinking about it.

Two consequences worth knowing:

- Baking takes a moment and produces a file — expect a brief job after you
  enable it, and again if you change the trim.
- The bake covers the trimmed section, so **trim first, then ping-pong**.

Ping-pong is the single most useful trick in the library. A three-second
fragment of anything becomes a six-second loop that never visibly restarts.

## Housekeeping

Deleting a clip removes its baked variants and thumbnail with it.

A clip still used by a scene will leave that layer with nothing to play, so
check before deleting from a show you still perform.

---

## Where clips live

On the box's own storage, on the writable half of its memory card — separate
from the software. A software update **never touches your clips, shows or
settings** ([[Settings]]).
