**ChessTimer Pro** is a fully self-contained, offline-ready digital chess clock web application built in a single HTML file with vanilla JavaScript, CSS, and no external dependencies beyond Google Fonts.

**Core Function:** It replicates a professional tournament chess clock — two countdown timers run alternately, switching when the active player taps their side of the screen (or presses Space), with only one clock running at any moment.

**Key Features:**
- Drift-free `requestAnimationFrame` timer loop for millisecond accuracy
- 8 built-in time control presets (Bullet through Classical) plus fully custom time input
- Standard increment per move, plus a **deferred increment** system where time bonuses only activate after a specified move number (e.g. +30s after move 40, mirroring FIDE tournament formats)
- Independent per-player move counting with live increment status badges showing "active" or "in N moves"
- Animated +Xs flash on the panel when increment fires
- Low-time visual pulse and sound alerts below 10 seconds
- Game-over overlay with winner announcement when time hits zero
- Sound effects for move switches and game end via the Web Audio API
- Swap sides, pause/resume, and full reset controls
- Settings and preferences saved to `localStorage`
- Face-to-face portrait layout (Black panel rotated 180°) and side-by-side landscape layout
- Dark retro-futuristic UI using Orbitron and Share Tech Mono fonts with scanline overlay and glow effects

In short, it's a production-ready chess clock suitable for casual play, club use, or tournament simulation, deployable by simply opening the HTML file in any modern browser.
