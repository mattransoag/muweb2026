# MU WEB LEGEND V4.0 — Real 3D

- Original procedural meshes and existing game logic; no extracted MU Online assets.
- Three.js 0.160.1, MIT, loaded on demand from jsDelivr: https://github.com/mrdoob/three.js/blob/r160/LICENSE
- References only (no copied source): https://github.com/xulek/muonline-bmd-viewer (README declares ISC; standalone LICENSE not verified), https://github.com/MUnique/OpenMU (MIT verified). OpenMU server is not integrated.
- Backup: `backup-v3.0`; local save key retained: `muweb-legend-v1`.
- Open index.html via HTTP(S), choose a character, click Bật 3D; rotate and zoom using toolbar. Switch back to 2.5D at any time. Requires CDN access and WebGL support.
- Passed: JavaScript syntax for both scripts; mocked DOM/Canvas game tests for initialization, armor and wing crafting, forging, combat, loot, save, Canvas draw calls. Not a real browser/WebGL test.
- Release gate: verify actual WebGL rendering, pointer picking, camera rotation/zoom, fallback, mobile and old-save migration in a real browser before merging into main. Current implementation uses procedural low-poly geometry, not BMD models.
