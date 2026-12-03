# Media, 3D, and Performance

Choose media by what it reveals, the assets available, and the cost to the visitor. A photo cutout with directional light and a shadow can create depth. A short video works when movement matters and the framing should stay fixed. Use 3D when rotation or zoom lets visitors inspect something worth seeing.

## Photography and video

- Export image variants for actual display sizes. Use WebP or AVIF when they preserve quality at a lower byte cost. Adjust crops around the product and check sharpness and compression at each display size. Reserve dimensions in the layout and use `srcset` with `sizes` when useful.
- Provide a lightweight poster for the first frame. Prioritize it if it is the main immediately visible element. Defer below-the-fold galleries. Keep decorative video short and silent by default, pause it offscreen, and use a still in reduced-motion mode. Provide playback controls and captions when the video carries information.
- Set a byte budget based on the quality you need and verify it in the network panel. As a starting point, aim for tens to a few hundred kilobytes for the poster and test optional heavier media separately on modest hardware. Compare quality before accepting a reduction.

## 3D model

1. **Inspect the source.** Keep the original. Locate the related mesh, materials, and textures. Inspect UVs, the silhouette, transparency, baked lighting, and capture defects. Plan around the complete object if the scan is a single mesh.
2. **Optimize and compare.** In a standard pipeline, export GLB and test Meshopt or Draco based on loader support. Consider KTX2 when the pipeline supports the transcoder and measurements show an improvement. Simplify where the silhouette and details can hold up, and size textures for the framing. Check UV seams, normals, and material detail after export. Compare transfer and decode costs, including the decoder. Reuse a capable existing renderer.
3. **Frame with care.** For a cutout, use an alpha-enabled canvas with no scene background and leave room for the silhouette across aspect ratios and at both ends of the orbit. Use a soft contact shadow to ground the object without an enclosing panel. Match key and rim lighting to the brand and compare exposure and saturation with the photography. Trace texture defects to the capture, mesh, UVs, filtering, or lighting before applying a fix. Inspect from several angles and preserve the outline and recognizable details.
4. **Keep rendering responsive.** Start with a matching poster. Swap to the canvas after the first successful frame, and restore the poster on load failure or context loss. Use a device pixel ratio cap of 2 as a starting point and lower it on modest hardware as needed. Render in response to changes and pause offscreen or when the tab is hidden.
5. **Protect gestures.** For horizontal touch rotation, keep vertical scrolling native with `touch-action: pan-y`, handle pointer cancellation, and avoid capturing vertical gestures. Let arrow keys rotate only when the interactive region has focus. Include a discreet gesture hint and image alternative text.

## Checks that reveal problems

- Simulate a slow connection and compare the hero with and without its media module. The title and main action should work while the model loads. In a performance recording, look for dropped frames during scroll, oversized images, and rendering that continues when the scene is hidden.
- Check the framing on a narrow phone, a shallow desktop window, and at both ends of the zoom and orbit ranges. Disable WebGL or block the model request to check the poster. The static view should retain the visual hierarchy and the path to action.
- For a 60 fps target, use roughly 16 ms per frame as a profiling reference and account for CPU, GPU, and display refresh rate. Reduce effects and per-pixel costs, then measure again. Record the device or profile used so the result can be reproduced.
