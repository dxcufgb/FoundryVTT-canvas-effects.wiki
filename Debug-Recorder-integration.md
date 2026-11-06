# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. If Dxcufgb's Debug Recorder isn't installed, or isn't recording, nothing changes. Recordings never contain area or preset names, text, image or sound paths, or URLs.

**Snapshot**

- **State:** `canvasReady`, `effectsEnabled`, `tickerRunning`, `isGM`
- **Saved areas:** `savedAreas`, `savedExclusionZones`, `savedHiddenAreas`, `savedEmptyAreas`
- **On the canvas:** `meshes`, `meshesHidden`, `meshesEmissive`, `glowsAttached`
- **Layers:** `layers`, `layersByEffect` (effect id → count), `aboveTokensLayers`, `underLayers`
- **Particles:** `displayObjects`, `displayObjectsByEffect`
- **Editing:** `overrides`, `pendingLocal`, `imagesCached`
- **Lights:** `lightSources`, `dynamicLights`
- **Sound:** `soundLoops`, `soundLoopsCustom`, `soundLoopsMuffled`, `soundLoopsAudible`, `soundSources`, `hearingFrom` (`tokens` or `camera`)
- **Errors:** `errors` = `{counts, last}`, with the codes `sync`, `buildLayer`, `layerLights`, `image`, `light`, `soundLoop`, `soundOnce`, `soundWalls`, `import`, `export`

**Breadcrumbs:** `sync.meshes`, `sync.rebuildAll`, `sync.failed`, `canvas.tearDown`, `override.set`, `override.clear`, `image.loadFailed`, `effect.buildFailed`, `scene.areasUpdated`, `area.save`, `area.delete`, `area.deleteAll`, `area.move`, `paint.commit`, `paint.eraseNothing`, `paint.undo`, `app.open`, `app.apply`, `app.revert`, `app.clearEffect`, `transfer.import`, `transfer.importFailed`, `transfer.export`, `transfer.exportFailed`
