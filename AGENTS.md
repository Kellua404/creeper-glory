# Creeper Glory

A single-page Minecraft Creeper showcase (portfolio project #1): React 18, Vite, Tailwind CSS, Framer Motion, and a WebGL2 background drawn by a custom GLSL shader.

## Facts a session needs
- `src/App.jsx` renders `SlideDeck.jsx`, which sequences five full-screen panels (title, legend, powers, glory, finale).
- The background world is the fragment shader in `src/components/VoidCanvas.jsx`. `SlideDeck` passes `progress` (the active panel over the panel count minus one), which drives the `u_scroll` uniform.
- Camera: `camY = u_scroll * 300.0 - 28.0`. World Y 0 is the grass surface and grows downward to about 300.
- Biome bands live in `blockAt()`: stone with ore veins below y 145, the TNT chamber with redstone from 145 to 195, bedrock from 195 to 220, the Nether from 220 down.
- `npm run dev` starts Vite on its default port, or the next free one.
