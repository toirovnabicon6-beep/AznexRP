# AZNEX RP

**Open-world roleplay prototype inspired by life in Dushanbe, Tajikistan.**

This repository currently contains a browser-playable 3D prototype built with Three.js. It is an evolving prototype, not yet a full-scale online multiplayer game.

## Run

Open `index.html` in a modern browser with WebGL enabled. An internet connection is recommended because Three.js is loaded from a CDN and optional OpenStreetMap data may be requested. Some offline city geometry is included as a fallback.

## Current prototype systems

- Third-person 3D movement and camera
- Mobile touch controls and desktop keyboard controls
- Vehicles, driving, fuel and speedometer
- City environment, landmarks, roads, parks and map overlays
- NPC pedestrians and basic interaction
- Jobs, delivery markers, rewards and XP progression
- Inventory, shop, garage and starter business system
- Weather presets
- Local save data in browser storage
- Selectable graphics presets: Economy, Balanced and Enhanced

## Controls

- **Mobile:** virtual joystick and on-screen action buttons
- **Desktop:** WASD / arrow keys to move, Shift to sprint, E to enter/exit a vehicle, F to interact, M to open the map
- In a vehicle: W/S accelerate and brake, A/D steer

## Project direction

1. Stabilize and optimize the existing browser prototype on Android.
2. Improve city layout, recognizable districts, buildings, traffic and pedestrian behavior.
3. Add character customization, missions, more vehicles and richer interiors.
4. Design a server-authoritative multiplayer backend, accounts, persistence and moderation.
5. Expand testing with a small group before scaling.

A large persistent multiplayer RP world requires dedicated servers, networking, databases, moderation and extensive testing. Those systems are not represented as finished in this prototype.

## Credits

Map data, when loaded, is attributed to OpenStreetMap contributors. Three.js is used for 3D rendering.
