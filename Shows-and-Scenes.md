# Shows and Scenes

The structure of everything you build.

```
Show  ──  an ordered list of scenes; the set you play
 └─ Scene  ──  one look; a stack of layers + post effects
     ├─ Layer   ── a clip, a still, or a generator (+ its own effects)
     ├─ Layer
     └─ Post effects ── applied to the finished, composited image
```

---

## Shows

**Shows** in the navigation lists everything on the box. One show is *active* —
the one the screen is playing.

A show is just an ordered list of scenes, so it works like a setlist: the order
is the order you move through with Next.

Opening a show reveals the **Scenes** tab, where the real work happens.

> Only one show plays at a time, and switching shows is a heavier change than
> switching scenes — it reloads everything. Switch between shows *between*
> numbers, not inside one. You can bind show switching to a MIDI key if you
> need it hands-free; see [[MIDI and Audio]].

## Scenes

A scene is one look. Moving to the next scene is the fundamental live gesture,
so scenes are the unit to think in: **one scene per section of a song**, or per
song, depending on how much you want to be doing.

Each scene has:

**Layers** — the images stacked bottom to top. See below.

**Post effects** — applied to the composited image as a whole, after the layers
are combined: static, scan lines, screen curve, chromatic aberration, colour
grade. See [[Effects and Generators]].

**A transition** — how the scene arrives. Because the box cannot decode two
scenes' video at once, a transition is not a crossfade: the outgoing image is
ramped into an effect until it is unrecognisable, held there while the incoming
scene loads, then ramped back out. The result reads as a deliberate glitch
rather than a stall. Set the style and the duration per scene.

**Render resolution** — a per-scene fraction of full output. Lower it for a
heavy scene and it stays smooth; the image is scaled back up, which on a
glitchy look is often invisible or even flattering.

**Auto-advance** — optionally move to the next scene by itself after a set
time. Useful for a fixed-length intro, or for an unattended installation. Leave
it off and the scene waits for you.

## Layers

A layer shows exactly one thing:

| Kind | What it is |
|---|---|
| **Clip** | A video you uploaded ([[Clips]]) |
| **Still** | A PNG or JPEG. PNG transparency is preserved, so logos composite properly |
| **Generator** | A pattern the box draws itself — plasma, fire, starfield, and others ([[Effects and Generators]]) |

Layers composite **bottom to top**. Each has a blend mode — `normal`, `add`,
`screen`, `multiply` — and its own opacity, transform (scale, position,
rotation, flips) and effect chain.

`add` and `screen` are the ones that make a stack glow; `multiply` is how you
punch one layer's darkness through another.

> **Two clip layers is the working limit.** The box has one video decoder and
> it is shared. Two 720p clips is comfortable; a 1080p plus a 720p reaches the
> floor of smooth playback; two 1080p clips is past it on a Pi 4. Generators
> and stills are nearly free — stack those freely. A Pi 5 has more room here,
> but building to the Pi 4 limit keeps a show portable between boxes.

## A first scene, start to finish

1. **Shows** ▸ create a show, open it.
2. Add a scene.
3. Add a layer, set it to a clip, pick one from your library.
4. Add a second layer, set it to a generator — try **Plasma** — and set its
   blend mode to `add`. You now have a moving wash over your video.
5. On the generator layer, pull the opacity down until it sits under the video
   rather than over it.
6. Add a post effect — **Scan Lines** is the cheapest way to make anything look
   like it came off a CRT.
7. Set a transition so the scene arrives with some violence.
8. Duplicate the scene and change one thing. That is your second look.

Repeat until you have a set. Then go to [[MIDI and Audio]] and make it move by
itself.

## Working habits worth having

**Build quiet, perform loud.** Set effect sliders where they look right at
*rest*, then let MIDI and audio push them beyond that. A parameter already at
maximum has nowhere to go when the chorus lands.

**Duplicate rather than rebuild.** Most sets are one look with variations. A
duplicated scene with two changed sliders reads as a new look from the floor.

**Name scenes for the song section.** On a dark stage, `Verse 2` beats
`Scene 7`. The name is what Live mode shows you in large type.

**Save happens as you go.** There is no save button; edits are written as you
make them, and the running screen picks up changes without restarting the clip.
