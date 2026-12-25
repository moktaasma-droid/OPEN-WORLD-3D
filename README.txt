ABIR OPEN WORLD MAP
===================
1) Extract this ZIP.
2) Keep index.html and all .glb files in the same folder.
3) Run with a local web server (Android: Termux -> cd into folder -> python -m http.server 8000).
4) Open http://127.0.0.1:8000 in Chrome. Internet is required for Three.js CDN.
Controls: WASD / arrows; drag to look; Switch button changes between the two characters.

Included:
- AuroraGT.glb: uploaded world scene (railway, roads, houses, trees, street lamps and traffic props are already in it).
- jhor-155-bike.glb: uploaded bike model, placed in the scene.
- open_world_terrain.glb: original terrain file retained as a separate asset; the Aurora world already has its own ground so it is not overlaid to avoid z-fighting.
- DEV_ABIR_coupe_original.html: original coupe interactive project preserved.

Important:
The coupe ZIP you supplied contains an HTML driving demo, not a standalone .glb model, so it cannot be imported directly as a 3D model into this scene. The map includes a simple driveable placeholder car. The original coupe HTML is preserved unchanged.
NPCs, two selectable player characters, and animal placeholders are generated in the map. Animal emojis are labels above simple 3D shapes, not detailed animal GLB models.
