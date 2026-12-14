# Sillage — District 09

A self-contained 3D city exploration and driving game. Open `index.html` in a recent browser with WebGL enabled; the game and its libraries are bundled in the file, with no build step or external assets.

The interface has been refreshed with a glass-style HUD, clearer in-game guidance, and compact responsive controls. An original ambient soundtrack is synthesized locally with the Web Audio API; it loads no audio files or external services and starts only when you activate the music button.

The city is populated by a larger crowd of pedestrians with original procedural faces, hairstyles, outfits, and walk cycles.

## Controls

- **ZQSD / WASD / arrow keys** — move and steer
- **Shift** — run or accelerate
- **E** — enter or leave the blue coupe
- **Space** — jump or brake
- **C** — cycle camera views
- **V** — start or stop the 90-second automatic tour
- **H** — hide or show the interface
- **R** — restart
- **Drag** — look around
- **M / Musique** — start or mute the soundtrack; use the adjacent slider to change its volume

Touch devices have on-screen movement, steering, interaction, jump/brake, and camera controls; drag the scene to look around. Music pauses when the tab is hidden. Video export captures the scene without a music track and depends on the browser's recording and encoding support.
