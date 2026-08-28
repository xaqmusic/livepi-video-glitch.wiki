# 🌌 LivePi Video Synth Glitcher Kiosk Funtime!

LivePi is a **videosynth appliance**. It is a small box that plays video, warps


it in real time, and reacts to your music — driven from MIDI, from audio, or
from a phone in your pocket. You build the scene using your own video clips or built-in generators ahead of time in a browser,
then perform them.  LivePi + Projector = Custom Light Show!

There is no app to install and no laptop on stage. The box serves its own
interface over Wi-Fi.

<img width="360" alt="livepi" src="https://github.com/user-attachments/assets/d7c63679-8934-48ed-ae00-7e49115b492f" /> <img width="360" height="180" alt="livepi-potato-pic" src="https://github.com/user-attachments/assets/0bb491a6-ea16-4b13-b8d8-f564861b379b" />
<img width="360" alt="image" src="https://github.com/user-attachments/assets/00e7bd32-4024-4f60-b7ba-c831f2e71a22" />

The hardware is based on a Raspberry Pi 4 or 5.  Only 2gb ram is needed and a decent SD card to hold your video clips.  A method for MIDI and audio input is required for creating reactive scenes so a [Blokas Pisound](https://blokas.io/pisound/) hat or USB audio and MIDI device can be used.

---

### New box?

Start with **[[Getting Started]]** — powering on, joining Wi-Fi, and logging in
for the first time.

### Already running?

| I want to… | Go to |
|---|---|
| Understand shows, scenes and layers | [[Shows and Scenes]] |
| Load my own video | [[Clips]] |
| Make things look wrong on purpose | [[Effects and Generators]] |
| React to my music, or map a controller | [[MIDI and Audio]] |
| Run a set | [[Live Performance]] |
| Change how the box behaves | [[Settings]] |
| Fix something | [[Troubleshooting]] |

---

## The shape of it

Four ideas, and everything else is detail:

**A clip** is a video or still image you have uploaded to the box.

**A layer** shows one clip, one still, or one *generator* (plasma, fire,
starfield — patterns the box draws itself). A layer has its own effects: scale
and position, kaleidoscope, fracture, trails, colour.

**A scene** is a stack of layers composited together, plus scene-wide *post*
effects — static, scan lines, screen curve — that hit the finished image.

**A show** is an ordered list of scenes. You move through it with a footswitch,
a MIDI key, a phone, or the button on the box.

Anything with a slider can be driven by **MIDI or audio** instead of by hand.
That is where a show stops being a video player and starts being an instrument.

---

## Two ways to drive it

**Edit mode** — a laptop or tablet. Build shows, arrange layers, dial in
effects, map controllers.

**Live mode** — a phone. Deliberately sparse: what scene you are on, big Back
and Next buttons, a couple of large sliders. Designed for a dark stage.

---

## What it runs on

A Raspberry Pi 4 or Pi 5. The box adapts to whichever it is, so **a show built
on one plays on the other** — a Pi 5 simply has more headroom before you reach
the limits described in [[Clips]].
