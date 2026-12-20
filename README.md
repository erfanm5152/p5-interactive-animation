# Interactive Animation in p5.js

A multimedia coursework sketch combines a cockpit overlay with a star field. At rest, the stars pulse. As velocity rises, they move outward and appear as streaks.

## Run

Start a local server with **python -m http.server 8000** and open **http://127.0.0.1:8000**. The page loads p5.js and p5.sound from jsDelivr. Click the canvas to start the audio loop.

| Key | Effect |
| --- | --- |
| ↑ | Increase speed |
| ↓ | Reduce speed until the scene returns to idle |
| U / D | Adjust the twinkle speed while idle |

The cockpit is drawn from geometric primitives in the sketch. The bundled audio is an independently synthesized harmonic loop. Its playback rate rises with the displayed velocity.

## How a star moves

A star starts with zero motion and accelerates along the direction from the canvas center to its starting point. While it moves, the renderer draws a line from the previous position to the current one. When a star leaves the viewport, another takes its place.

![Sample star positions over six updates at velocity 7](docs/star-motion.png)
