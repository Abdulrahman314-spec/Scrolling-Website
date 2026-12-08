# Nulsel

A single page built around scrolling. As you scroll, the night-sky artwork and the title move at different speeds.

## What it does

- A layered scene of stars, a moon, mountains, a river and a boat. Each layer moves by a different amount as you scroll, which gives the parallax effect.
- The title grows with the scroll, then fixes in place and disappears past a point, while the background changes into a different gradient.
- A navigation bar that collapses into a slide-in menu on tablet and phone. The menu reports whether it is open, so screen readers follow it.
- Layout rules for desktop, tablet, phone and short landscape screens.

## Built with

HTML, CSS and browser JavaScript, with seven PNG layers in `image/`. No framework and no build step.

## How to run it

Open `index.htm` in a browser, or serve the folder with `python3 -m http.server 8000` if you want to open it from a phone.
