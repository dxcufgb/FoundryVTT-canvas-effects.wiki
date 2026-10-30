# Troubleshooting

**The canvas is slow.**
Turn off **Show canvas effects** in [Settings](Settings). It is set per computer.

**A filter or surface effect shows nothing.**
Filters and surfaces (Colour Grade, Underwater, Old Film, Glitch, Lava Flow, Living Water, Heat Haze, Vortex, Bloom) redraw the scene's background image, so they need a scene with a background image. See [Effects](Effects#filters-and-surfaces).

**Rain shows inside a building.**
Paint an [exclusion zone](Exclusion-Zones) over the inside of the building. It hides the effects of every area below it in the Effect Painter's list.

**The fireplace doesn't show inside an exclusion zone.**
Move its area above the zone in the Effect Painter's list, or tick **Ignore exclusion zones** in its effect window. See [Exclusion Zones](Exclusion-Zones#effects-inside-an-exclusion-zone).

**Rain is heard at full volume inside a house.**
Rain painted over the house is heard inside it at full volume. Cut the house out of the rain area; then the rain is heard muffled through its walls. See [Sounds](Sounds#walls-doors-and-buildings).

**New layers are silent.**
The *Standard sounds for new effects* setting is off. Turn it on in [Settings](Settings), or pick a sound under **Sound** in the layer.

**My changes disappeared when I closed the window.**
Nothing is saved until **Apply**; closing the window or **Undo changes** puts the area back as it was.

**Importing an effect leaves out its images.**
Images are uploaded only when the user may upload files.

Still stuck? [Open an issue](https://github.com/dxcufgb/FoundryVTT-canvas-effects/issues).
