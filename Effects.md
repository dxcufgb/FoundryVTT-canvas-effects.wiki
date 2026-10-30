# Effects

Paint areas and walls on the map and fill them with animated effects, all made for a map seen from above:

| Category | Effects |
| --- | --- |
| Weather | Rain, Snow, Fog & Smoke, Clouds, Sandstorm, Lightning |
| Ambient | Leaves & Petals, Embers, Stars, Fireflies, Ghosts, Particles |
| Fire & light | Fire, Light & Glow, Candles, Sunlight |
| Animals | Birds, Bats, Rats, Spiders, Fish |
| Filters | Colour Wash, Colour Grade, Bloom, Underwater, Old Film, Glitch |
| Surfaces | Lava Flow, Living Water, Heat Haze, Vortex, Your image |

Every effect has several styles (139 in all).

## How effects sit on the map

The painted areas are always see-through. They never block sight, light or movement; they only hold the effect.

Effects are drawn above the map, tiles and drawings and below the tokens. Tick **Above the tokens** on a layer to draw that layer over the tokens instead, so rain, snow or clouds fall on everyone's heads. See [The Canvas Effect Window](The-Canvas-Effect-Window#above-the-tokens).

## Filters and surfaces

**Filters and surfaces** (Colour Grade, Underwater, Old Film, Glitch, Lava Flow, Living Water, Heat Haze, Vortex, Bloom) redraw the scene's background image inside the painted area, so they need a scene with a background image. They are drawn just above the map and below tiles, so tiles stay on top of them; Bloom is the exception and is drawn with the other effects, above tiles.

## Sunlight

**Sunlight** follows the layer's **Wind direction**, the way the light travels (0° east, 90° south, 180° west, −90° north): Sunbeams and Sunset run along it and Dappled Light drifts along it; Light from Above ignores it. A new Sunlight layer starts at 45° (light from the top left).

## Light in dark scenes

- **Casts light**: fire, candles, light & glow, lava flow and lightning add real Foundry light sources, so they light the map and the tokens in a dark scene (walls block them, lightning excepted).
- **Glowing layers** (fire, light & glow, candles, embers, fireflies, ghosts, stars, bloom, lava, sunlight, lightning) are also drawn into Foundry's lighting, so they stay bright in a dark scene.

## Your image

Instead of an effect, a layer can use an image of your own, tiled or stretched, still or drifting. See [The Canvas Effect Window](The-Canvas-Effect-Window).
