# Golden Arrow — Cosmic Archers

Website for **Cosmic Archers**, a student rocketry team flying the rocket **Golden Arrow** in the Indian National Aerospace & CanSat Challenge (INACC).

It's a single static page (`index.html`) with no build step, so it can be hosted as-is on GitHub Pages.

## What's on the page

- **Hero:** the hand-painted rocket with its name running up beside it, and a "Competing in INACC" badge.
- **INACC:** the competition we are in, the Indian National Aerospace & CANSAT Challenge, with its logo.
- **Watch it fly:** the launch video. Press and hold the button to run a 3-2-1 countdown, then jump between flight phases (pad, ignition, climb, parachute, descent).
- **Meet Golden Arrow:** a labelled side view of the rocket.
- **From pad to parachute:** five frames from the flight, timed from ignition.
- **Launch films:** the three Instagram reels.

## Publish it with GitHub Pages

Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
The site will then be live at `https://tdryhf.github.io/fictional-octo-waffle/`.

## Files

```
index.html                 the whole site (HTML, CSS, JS)
assets/img/                team logo, INACC logo, rocket cut-outs, flight stills, share image
assets/video/              launch video + the three reels
assets/fonts/              Anton, Bricolage Grotesque, Permanent Marker (SIL Open Font License)
```

To add details later (motor, apogee, team members), edit the "Meet Golden Arrow" facts list in `index.html`.
