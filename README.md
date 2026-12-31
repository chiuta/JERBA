# 🎆 JERBĂ · Rêve-llion 2027

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md)

Virtual, realistic and interactive fireworks projected on the ceiling at Rêve-llion 2027 (Voyager I · Citit În, Bucharest) — a single-file offline HTML app with a live Fediverse gallery.

**▶ [jerba.fediverse.ro/app/](https://jerba.fediverse.ro/app/)** · [chiuta.github.io/jerba](https://chiuta.github.io/jerba/)

## Features

- Own particle engine with real physics (gravity, drag, sparkle, trails, burst flash, subtle camera shake)
- 28 firework types: peony, chrysanthemum, willow, palm, ring, heart, crossette, strobe, glitter, horsetail, crackle, kamuro, Saturn, spiral, double pistil, star, dahlia, comet, mine, waterfall, bees, fish, time rain, multi-break, smiley, wheel, chameleon, meteors
- 6 choreographed programmes (Waltz, Storm, Tricolour, Romantic, Cosmic, Finale 2027), tap-tempo rhythm, particle shapes (❤ ★ ☺ ✦ 🎄 🥂 ∞), ambience (snow, aurora, moon, lake reflection)
- **Music from the microphone**: beat detection drives the show — bass fires big shells, hi-hats glitter/strobes, mids rings and hearts; the sky pulses with the bass; audio never leaves the device
- **Collaborative room**: the projector shows a QR code; guests join from their phones (no account) — tap the sky, pick a colour, sign the sky in particles, send reactions, “Together!” joint salvo, vote the next programme, shake/tilt to launch; every phone mirrors the same sky live. Public MQTT broker or your own via `?broker=wss://…`
- Ceiling (zenith) surface: rockets from the edges to the centre, no gravity, radial spread, text turned to the audience, safe zone and brightness boost
- 8 palettes, including the Rêve-llion purple/green/gold and the Romanian tricolour
- Interactive: tap to launch where you touch, long-press for a big shell, keys 0–27 for a type
- Letter fireworks: writes "2027" (or any text) in particles
- Countdown to 00:00 Romania time with an automatic grand finale
- Locally synthesised stereo sound (launch, boom, crackle) — no audio files
- Ceiling mode: fullscreen, wake-lock, auto-hide UI, rotate 180°, mirror, background brightness, optional Bucharest skyline
- Live Fediverse gallery (Mastodon, Pixelfed, PeerTube via SepiaSearch) with cinema mode that projects the photos behind the fireworks
- Accessibility panel (text size, high contrast, dyslexia font, reduced motion, no flashes); 8 UI languages; works offline

## Why virtual?

For New Year 2027 Bucharest City Hall holds no fireworks display and a March 2026 decision bans several categories of pyrotechnics across the city; unlawful use is punishable by 1–5 years in prison ([Observator News](https://observatornews.ro/eveniment/revelion-fara-focuri-de-artificii-in-bucuresti-ce-risca-cei-care-nu-respecta-interdictiile-677104.html)). JERBĂ gives the party its sky anyway — no smoke, no burns, no frightened animals.

## Ceiling projection

Connect a phone or laptop to a projector pointed at the ceiling, open the app, press **Ceiling mode**. If the picture is upside down use **Rotate 180°** or **Mirror**. Guests launch fireworks by tapping the screen. At midnight the finale starts by itself.

## Fediverse gallery

Public APIs of mastodon.social, mstdn.social, fosstodon.org, mastodon.online, pixelfed.social and SepiaSearch (PeerTube, fallback peertube.ro). No account, no tracking; sensitive posts are filtered; every card links to the original. Content belongs to its authors.

## Keyboard shortcuts

`Space launch · B big · F finale · T text · H hide UI · 0–27 type · Esc close`

## Languages

English · Română · Français · Italiano · Español · Português · Deutsch · Magyar

## Licence

Apache-2.0 · Author: Alexio · [Buy Me a Coffee](https://buymeacoffee.com/echo.of.the.strings)

---

*Version: 3.0 · Last update: 30 December 2026*
