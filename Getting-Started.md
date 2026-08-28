# Getting Started
[Learn how to flash your SD card here](https://github.com/xaqmusic/livepi-video-glitch/wiki/Flashing-an-Image)

What happens the first time you power on a LivePi box, and how to reach it.

---

## 1. Plug in the screen first

Connect HDMI **before** power. The box picks its display mode at boot; plugging
a screen in afterwards may leave it on the wrong resolution until you restart.

Then connect power.

## 2. Wait out the first boot

The first boot of a brand-new box is the slowest one it will ever do. It claims
the free space on its memory card, generates its own private keys, sets up its
Wi-Fi hotspot, and then **restarts itself once**. That restart is expected —
it is the box sealing itself into its normal running state.

You will see, in order:

1. A few lines of start-up text
2. Your splash image, if one is set
3. `LivePi is booting` with a spinner
4. A pause on black while the graphics system starts
5. The splash again, then the first scene

From then on, boots are shorter and there is no second restart.

> A slow memory card is the single biggest factor in boot time. If your box
> takes noticeably longer than a minute to reach a picture, a faster card is
> the fix — nothing in the software will beat it.

## 3. Read the card on screen

Once running, the box puts a **setup card** on the display showing:

- Its hotspot name, like `LivePi-5779`
- The password
- The address to open in a browser
- A QR code to join

This card is only on screen until someone logs in for the first time. After
that it stays out of your way. You can bring it back at any time — see
[[Live Performance]] for the button gestures, or **Settings ▸ Setup card**.

## 4. Join the box's hotspot

On a phone or laptop, join the Wi-Fi network named on the card and enter the
password shown. Then open the address it gives you.

> While you are on the box's hotspot you have **no internet** — the box is not
> a router. That is normal, and it is why this page is worth reading before you
> start rather than during. Your phone may complain about a network with no
> internet; stay connected anyway.

## 5. Log in

Enter the password from the screen. It is the same one you used for the
hotspot.

The box will nudge you to set your own password. Do it — the factory one is
printed on the screen where anyone in the room can read it. **Settings ▸
Password**.

If you ever lose it, there is a physical recovery gesture on the box itself.
See [[Troubleshooting]].

## 6. Join the box to your own Wi-Fi

The hotspot is for setup, not for performing. Go to **Network**, pick your
venue or home network, and enter its password.

When the box joins, **its hotspot closes** — which disconnects the phone you
were using. This is expected, and the box tells you so on screen:

> LIVEPI IS ON YOUR WI-FI
> The setup hotspot has closed. Reconnect this phone or laptop to your own
> Wi-Fi network, then open the box at: `http://livepi-XXXX.local:8080`

Reconnect your phone to the same network the box just joined, then open that
address. There is a QR code on screen for it.

> **Keep the `livepi-XXXX.local` address.** It follows the box even when its IP
> changes, which it will. Bookmark it.

---

## Where to next

You now have a box on your network with a browser open on it.

- **[[Clips]]** — put your own video on it
- **[[Shows and Scenes]]** — build something
- **[[MIDI and Audio]]** — plug in a controller or a microphone

## If you get stuck here

**No hotspot appears.** Give it a full minute past the first picture. If it
still isn't there, the box may already be joined to a Wi-Fi network from a
previous setup — check your router for a device named `livepi-something`.

**The address doesn't open.** Try the numeric IP shown on the setup card
instead of the `.local` name; some networks block mDNS. If the card is gone,
tap the box's button to bring it back ([[Live Performance]]).

**Wrong password.** The password on screen is the one to use, and it is
case-sensitive. If someone has already changed it, see [[Troubleshooting]].
