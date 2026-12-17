# Ventana Cola

A 3D landing page for a fictional soda brand, with animated cans that move as you scroll.

![Landing page](screenshots/preview-1.jpg)

## Features

- Six 3D soda cans rendered in the browser with Three.js
- Scroll-driven animation: the cans regroup and the background changes colour
- Flavor picker: the can spins and the section changes to match each flavor
- Floating bubbles and an animated wavy background
- Layout adapts to phones

## How to use

1. Scroll down to see the cans move
2. In **Choose Your Flavor**, use the left and right arrows to switch between grape, pineapple, apple, strawberry, peach and kiwi

## Run it locally

Requires Node.js 18 or newer.

```bash
git clone https://github.com/Mtma2004/ventana.git
cd ventana
npm install
npm run dev
```

Then open http://localhost:3000. For a production build, run `npm run build` and then `npm start`.

## Built with

Next.js 13, React 18, Three.js (React Three Fiber and Drei), GSAP with ScrollTrigger, Zustand, MUI

## Screenshots

**Scrolling to the flavors section**

![Scrolling to the flavors section](screenshots/preview-2.jpg)

**Flavor picker**

![Flavor picker](screenshots/preview-3.jpg)
