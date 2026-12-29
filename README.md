# PAL FRONTIER

PAL FRONTIER is an offline, procedural 3D open-world survival game built for desktop and mobile browsers. It uses direct WebGL rendering and has no external 3D asset dependencies.

## Run

```bash
./start.sh
```

Open `http://localhost:3000` if a server is not already running. The project can also be hosted by any static file server.

## Controls

### Desktop

- **WASD / Arrow keys:** Move
- **Shift:** Sprint
- **Space:** Jump
- **E:** Gather, interact, use an orb, or place a build
- **Mouse drag:** Rotate the camera
- **Esc:** Close panels

### Mobile

- Use the on-screen joystick to move.
- Use **Jump** and **Action** for jumping and interaction.
- Use the bottom buttons for Pack, Pals, and Crafting.
- Use **Camera** to switch between third-person and first-person views.
- Use **Ride** after befriending a Pal for faster travel.

## Implemented gameplay

- Ten procedural regions connected through the regional atlas and frontier gates
- Gathering wood, stone, berries, fish, and ore
- Field axe and reusable harvesting tool crafting
- Pal orbs, wild Pal weakening/capture, and companion following
- Companion feeding and companion pairing into timed eggs
- Nursery hatching, including rare Pal chances
- Cooked meals and direct berry/fish eating
- Shelter build kits and placed structures
- Leadable/rideable animals and a faster riding mode
- Local saves through `localStorage` key `pal-frontier-save`
- Responsive touch controls and desktop keyboard support
- Day cycle, weather state, levels, XP, vitality, stamina, and nourishment

## Save data

The game saves automatically only when you choose **Save** or use the save option in the Expedition settings. The local save remains on the same browser and device. Use the settings menu to reset the expedition.
