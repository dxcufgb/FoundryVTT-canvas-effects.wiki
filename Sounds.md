# Sounds

Every layer can make a sound, chosen under **Sound** in [the effect window](The-Canvas-Effect-Window): one of the built-in sounds offered for its effect, a file of your own, or none, with its own volume.

## Who hears what

- Sounds play on Foundry's **Ambient** channel and are heard from your token, like Foundry's own ambient sounds: from the tokens you have selected, or, for a player with none selected, the tokens they own.
- Inside the area a sound plays at full volume; beyond it, it fades out over the layer's **Heard from** range (in grid squares, 8 by default, 40 for lightning).
- With no token to hear from, the sound follows what you are looking at instead (fading out about a screen away).
- The GM can choose to hear from the camera instead with **GM: hear effect sounds from** in [Settings](Settings).
- Louder the stronger the layer (its opacity and density).
- Several areas with the same sound play it once, louder.
- The GM also hears hidden areas, softer.

## Walls, doors and buildings

A wall that blocks sound, or a closed door, between your token and the area muffles it: quieter and dull, not silent.

A part cut out of the area (with the eraser or an [exclusion zone](Exclusion-Zones)) counts as outside it, so for rain outside a house, cut the house out: inside, the rain is heard muffled through its walls. Rain painted over the house is heard inside it at full volume.

## Thunder

**Thunder**: lightning plays thunder matched to each flash. Every strike has its own strength: a bright strike with a bolt cracks almost at once, loud; a medium flash rumbles a moment later; a faint flash rolls in from far off, quietly and late. The layer's opacity and the style's flash count too, so the Distant style mostly rumbles far away. A recorded thunderclap or a file of your own gets the same volume and delay.

Strikes follow the clock, so every player sees the same one, and hears it from where their token stands: fainter further from the storm, muffled indoors.

## Built-in sounds

**Built-in sounds** (all CC0 or public domain; sources in [`sounds/CREDITS.md`](https://github.com/dxcufgb/FoundryVTT-canvas-effects/blob/main/sounds/CREDITS.md)). A new layer gets its effect's standard sound (in bold) unless the *Standard sounds for new effects* setting is off; examples get them too, your saved effects keep their own.

| Effect | Sounds |
| --- | --- |
| Lightning | **Thunder (crack, rumble or distant roll)**, Thunderclap (recorded) |
| Rain | **Steady rain**, Pattering rain, Heavy downpour, Rain and thunder, Downpour with thunder, Rain on a roof, Rain in a forest |
| Snow | **Wind**, Howling wind, Breeze, Creaking ice, Singing ice, Distant wolf howl |
| Sandstorm | **Wind**, Howling wind, Desert night |
| Clouds | Wind, Howling wind, Breeze |
| Fog & Smoke | Dark drone, Low rumble, Cave, Ghostly whispers, Horror drone, Swamp, Eerie wind, Distant wolf howl, Wind |
| Fire | **Crackling fire**, Fireplace |
| Candles | Crackling fire, Fireplace |
| Embers | Crackling fire, Fireplace |
| Light & Glow | Crackling fire, Low rumble, Arcane hum |
| Leaves & Petals | Wind, Breeze, Forest, Birdsong, Creaking trees, Rain in a forest |
| Stars | Crickets at night, Owls, Distant wolf howl, Desert night |
| Fireflies | **Crickets at night**, Owls, Forest |
| Ghosts | **Ghostly whispers**, Horror drone, Dark drone, Low rumble, Eerie swell |
| Birds | **Birdsong**, Morning birds, Chirping birds, Seagulls, Forest |
| Bats | **Bat squeaks**, Cave, Dripping water, Owls, Low rumble |
| Rats | Rat squeaks, Dungeon, Cave, Dripping water, Buzzing flies |
| Spiders | Skittering, Cave, Dungeon, Dripping water |
| Fish | Babbling stream, River, Lapping water, Waves on a shore, Bubbling, Frogs |
| Living Water | Babbling stream, River, **Lapping water**, Waves on a shore, Seagulls, Frogs, Swamp, Bubbling |
| Underwater | **Bubbling**, Dripping water, Low rumble |
| Old Film | Film projector |
| Sunlight | Morning birds, Chirping birds, Breeze |
| Lava Flow | **Boiling, bubbling**, Bubbling, Deep rumble, Crackling fire |
| Vortex | **Arcane hum**, Eerie swell, Eerie wind, Horror drone, Deep rumble, Dark drone, Lapping water |
| Glitch | Static |
| Heat Haze | Wind, Breeze, Eerie wind, Low rumble |

Every other effect can play a file of your own.
