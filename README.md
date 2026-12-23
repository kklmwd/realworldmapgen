# World map texture kit

A browser tool that generates seamless ground textures for world maps, up to 8192 x 8192. It is one HTML file with no build step and no dependencies apart from a web font.

![8K meadow export, scaled down](preview.jpg)

## Use it

Open `index.html` in a current version of Chrome, Edge, Firefox or Safari (WebGL 2 is required). Pick a starting point, adjust the sliders, then use the Export tab.

- **Quiet ground:** one calm base tone with colour drift, small texture patches, hills, mountains, tree groves and trails. Starting points: Meadow, Shallow water, Desert flats, Snow plain, Ash waste, Blank parchment.
- **Deep water:** the same quiet ground tuned for sea. Starting points: Open ocean, Abyss, Seamounts, Storm sea, Tropical deep, Polar sea.
- **Biome maps:** sixteen surfaces blended by climate into land and sea, or as a patchwork. Load a black and white image to use your own coastline (white is land).
- **Single surface and swatch sheet:** one material on its own, or all sixteen side by side.

## Working scale

You work on a small copy of the map (1/8 scale by default, set on the Map tab). Edits draw a coarse frame first and sharpen when you stop. Full detail shows the real export pixels for the area in view. Export always renders at the full size you choose.

## Exports

| Map | Format |
| --- | --- |
| Colour | 8-bit RGB, sRGB, with adjustable baked light |
| Height | 16-bit greyscale |
| Normal | 8-bit RGB, DirectX or OpenGL green channel |
| Roughness | 8-bit greyscale |
| Cavity | 8-bit greyscale, for Multiply |
| Overlay | 8-bit greyscale, for Overlay or Soft Light |
| Region IDs | 8-bit RGB, flat colours for selections |

One map saves as a PNG. Several maps save as a ZIP. All maps tile on both axes.

An 8K colour PNG is around 80 MB, so export on a computer with a graphics card. Recipes save every setting as JSON, except the land mask image.
