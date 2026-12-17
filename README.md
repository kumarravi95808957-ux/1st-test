# PHYSIX — Ultimate Parkour (Phase 1)

A lightweight mobile-first HTML5 3D parkour prototype using Three.js, Rapier 3D and Vite.

## Requirements
- Node.js 18+ (Node.js 20+ recommended)
- npm
- Modern browser with WebGL 2

## Run locally
```bash
npm install
npm run dev
```
Open the local network URL on your Android phone (same Wi-Fi as your computer), or open the local URL on desktop.

## Production build
```bash
npm run build
npm run preview
```
Upload the contents of `dist/` to your static hosting provider for HTTPS testing.

## Controls
- Left virtual joystick: move
- RUN: hold to sprint
- JUMP: jump when grounded
- Drag the 3D view: rotate camera
- Desktop QA: WASD, Shift, Space

## Phase 1 contents
- Third-person capsule character
- Rapier gravity and rigid-body collision
- Rooftop obstacle route, gaps and stepping platforms
- Moving platform
- Checkpoints and fall respawn
- Finish trigger and timer
- Mobile landscape-friendly touch HUD
- Basic desktop keyboard QA

## Notes
This is a playable prototype, not a finished production game. Art is procedural placeholder geometry; replace it with optimized GLB assets in later phases. The current prototype uses local progress only and does not yet include CrazyGames SDK or advertising. Test on real Android devices and tune performance before submission.
