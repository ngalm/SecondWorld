# Explorable 3D World

An interactive 3D world you can explore in first person in the browser. The water shifts color as the sun rises and sets, and original music cues play at key sun positions.

**[Live demo →](https://ngalm.github.io/SecondWorld/)**

<img width="1688" height="845" alt="3dworldscreenshot" src="https://github.com/user-attachments/assets/9d55b315-fcf9-40cc-b2f0-298783e0b4f0" />

## Features

- **Island:** modeled in Blender, then imported and textured in Three.js
- **Day/night cycle:** water color transitions through linear interpolation as the sun moves across the sky
- **Original music:** cues triggered at specific sun positions
- **First-person exploration:** mouse look with Three.js PointerLockControls
- **Physics:** Rapier physics engine integrated into the 3D world

## Controls

- Click the page to enter the world
- [Movement keys, e.g. WASD]
- Press Esc to release the mouse

## Tech Stack

- [Three.js](https://threejs.org/) for 3D rendering
- [Rapier](https://rapier.rs/) for physics
- Blender for 3D modeling
- Vite as the build tool
- Vanilla JavaScript with minimal HTML and CSS. I skipped a framework because the project is small in scope.
- Hosted on GitHub Pages

## Run Locally

```bash
git clone https://github.com/ngalm/SecondWorld
cd SecondWorld
npm install
npm run dev
```

## About

This is my second Three.js project, following my first exploration of building explorable 3D worlds. The music is my own composition.
