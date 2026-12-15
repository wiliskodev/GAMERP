# Sillage — District 09

A self-contained 3D city exploration and driving game. Open `index.html` in a recent browser with WebGL enabled; the game and its libraries are bundled in the file, with no build step or external assets.

The interface has been refreshed with a glass-style HUD, clearer in-game guidance, and compact responsive controls. An original ambient soundtrack is synthesized locally with the Web Audio API; it loads no audio files or external services and starts only when you activate the music button.

The city is populated by a larger crowd of pedestrians with original procedural faces, hairstyles, outfits, and walk cycles.

Pedestrians follow individual routes, vary their pace, wave when approached on foot, and yield when a fast-moving coupe comes near. Three animated city beacons power a repeating set of exploration, walking, and driving contracts with XP and level progression. The city tour, moving traffic, fountain, and monorail remain available alongside free exploration.

## Controls

- **ZQSD / WASD / arrow keys** — move and steer
- **Shift** — run or accelerate
- **E** — enter or leave the blue coupe
- **F** — activate a nearby city beacon on foot
- **Space** — jump or brake
- **C** — cycle camera views
- **V** — start or stop the 90-second automatic tour
- **H** — hide or show the interface
- **R** — restart
- **Drag** — look around
- **M / Musique** — start or mute the soundtrack; use the adjacent slider to change its volume
- **Réglages** — adjust graphics quality, camera sensitivity, touch-control size, or replay the first-visit guide

Touch devices have on-screen movement, steering, interaction, jump/brake, and camera controls; drag the scene to look around. The **Auto mobile** graphics preset is selected by default on touch devices and narrow viewports, adapts render resolution to recent frame pacing, and reduces shadow and distant-crowd work; the High, Balanced, and Economy presets remain available. Quality preferences are stored separately for touch/small-screen and desktop use. Music pauses when the tab is hidden. Video export captures the scene without a music track and depends on the browser's recording and encoding support.
