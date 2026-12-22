# Starling ICE development

- Base `eede67f` passed the hosted GUI suite in run `51110619386`. It includes per-draw bundle layout reuse, static atlas expiry avoidance, live inventory reads and menu opening cleanup.
- Batch code adds oversized item bounds reuse, single-pass container-origin calculation, borrowed carried stacks outside quick craft, and empty particle-frame short-circuiting.
- Pending validation includes the targeted oversized/glint and particle regressions, synthetic particle timings, the integrated hosted suite, and one experimental ARM64 build with matched debug symbols.
- Full-resource parity is blocked by missing authorized Minecraft 26.3 client resources. Existing fixture-backed tests and the production gate remain required.
- Existing glyph/atlas caches, GPU buffers and culling cover the audited cases already. Further GPU submission changes, skull caching, retained inventory/HUD, general tooltip caching and frame pacing need device traces and parity across mod hooks, invalidation, blend order and input.
- Next action after publishing these commits is dispatch the experimental workflow once on `ice-tooltip-batch`. The job sequence gates APK build and publication on hosted validation.
