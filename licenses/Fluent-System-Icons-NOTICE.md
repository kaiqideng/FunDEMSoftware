# Fluent System Icons attribution

The following monochrome SVG assets are original Microsoft Fluent System Icons,
Regular artwork. Their stock paths, view boxes and native optical weights have
not been redrawn or restroked.

| Local asset | Original glyph |
| --- | --- |
| materials.svg | Layer 20 Regular |
| material-pairs.svg | Shape Intersect 20 Regular |
| block.svg | Cube 20 Regular |
| events.svg | Animal Paw Print 20 Regular |
| particle-external-constraints.svg | Link 20 Regular |
| add.svg | Add 16 Regular |
| play.svg | Play 20 Regular |
| playback-first.svg | Previous 20 Regular |
| playback-last.svg | Next 20 Regular |
| playback-pause.svg | Pause 20 Regular |
| workspace-setup.svg | Box Edit 20 Regular |
| workspace-simulation.svg | Calculator 20 Regular |
| results.svg | Data Histogram 20 Regular |
| checkmark.svg | Checkmark 16 Regular |
| chevron-up.svg | Chevron Up 16 Regular |
| chevron-down.svg | Chevron Down 16 Regular |
| chevron-left.svg | Chevron Left 16 Regular |
| chevron-right.svg | Chevron Right 16 Regular |
| help.svg | Question Circle 16 Regular |

Source: https://github.com/microsoft/fluentui-system-icons

The stock glyphs were imported from upstream commit
`83b26348c811f072429427ff48362238656524fe`. Original files are under
`assets/<Glyph name>/SVG/ic_fluent_<glyph_name>_<size>_regular.svg`.
Most application-owned action glyphs use this family, including menu ticks,
expansion and submenu chevrons, and explicitly enabled parameter help.
Standard checkbox controls use Qt Fusion's original 16 px indicators; no
duplicate Checkbox SVG assets are bundled or used to redraw checkboxes.
The active Box Edit, Calculator and Data Histogram workspace assets are stock
SVGs from the same commit. All fourteen Render View action glyphs, including
Fit scene and Fit selection, use original FunDEM CAD artwork. The retained
`licenses/Lucide-Icons-NOTICE.md` records historical attribution for earlier
Fit assets.

LS Geometry, LS Particle Templates and LS Particle Instances share `block.svg`
through `UiIcon::Block`. It preserves the Cube 20 Regular previously used for
solid instances. Sphere Templates, Sphere Particle Instances, SPH Parameters
and SPH Block/Jet Instances share the original FunDEM `sphere.svg` through
`UiIcon::Sphere`; that artwork is not a Microsoft Fluent asset.
Events use the stock Animal Paw Print 20 Regular. Particle External Constraints
use the stock Link 20 Regular. Addable collection rows stay iconless.

Work Tree object glyphs draw at the common 20 logical px size; they are
decorative, not additional actions or focus targets. Workspace artwork uses
the same 20 logical px size inside 40 px buttons. Play/Pause glyphs serve
Results playback; global calculation commands are text-only. OS-owned title-bar
controls retain their system appearance. FunDEM's application logo is not a
UI control glyph; its separate provenance is described in README.md.

## Original FunDEM control artwork

The following SVGs use approved original FunDEM UI artwork through the shared
vector registry. The Render View set retains the neutral palette, gray face
fills and common control dimensions.

| Local asset | Artwork |
| --- | --- |
| fit.svg, fit-selection.svg | Distinct original CAD framing glyphs from the approved toolbar preview |
| axis-ruler-x.svg, axis-ruler-y.svg, axis-ruler-z.svg | Original FunDEM ruler glyphs with arrowheads, graduations and axis letters drawn as paths |
| sphere.svg | One circle and a short lower-right inner circular arc; 20-unit view box, 1-unit strokes and rounded arc endpoints |
| reset-camera.svg | Circular reset arrow |
| view-isometric.svg | Shared isometric cube with gray face fills |
| view-front.svg, view-back.svg, view-left.svg, view-right.svg, view-top.svg, view-bottom.svg | One fixed cube outline with a highlighted visible or hidden face; hidden-face views use two short dashed edges |
| orthographic.svg | Parallel projection outline with neutral gray fills |
| grid-xy.svg | Horizontal 2 x 2 rhombus used for the SPH Domain |
| bonds.svg | User-defined three-cell honeycomb: three hollow hexagons sharing edges, two above and one below; 24-unit view box and neutral #212121 strokes |

All fourteen Render View icons come from the approved original FunDEM CAD
preview. They use 24-unit view boxes, 1.5-unit outlines and gray face fills
expressed through SVG opacity. English names appear in shared tooltips and
accessibility. The set reuses the 16 px glyph, 28 px button, 2 px internal gap
and DPI-aware renderer.

Sphere is original interface artwork created for the approved design, without
an external reference-image dependency. Its source is reused directly across
Sphere and SPH objects rather than maintaining a separate asset for each use.

The three ruler glyphs use a 24-unit view box, 1.5-unit graduated arrows
and 1.7-unit axis letters. They retain the shared 16 px slot and DPI scaling.
Toolbar toggles use the common selected background with the same glyph.

## Pinned domain-asset sources

The assets below are byte-for-byte copies from upstream commit
`83b26348c811f072429427ff48362238656524fe`. Paths are relative to the official
[Microsoft Fluent System Icons repository](https://github.com/microsoft/fluentui-system-icons/tree/83b26348c811f072429427ff48362238656524fe).
Their original view boxes, paths and optical weights are unchanged.

| Local asset | Upstream path | SHA-256 of original SVG bytes |
| --- | --- | --- |
| block.svg | `assets/Cube/SVG/ic_fluent_cube_20_regular.svg` | `b093bde5db589527c58f35d0a472c808489ec7795bf5201c22df5e9119064b5d` |
| events.svg | `assets/Animal Paw Print/SVG/ic_fluent_animal_paw_print_20_regular.svg` | `8e678f0262afd841fa447a66205c9c5b8a27b895f8a0d69d9a525a170bb9dda0` |
| particle-external-constraints.svg | `assets/Link/SVG/ic_fluent_link_20_regular.svg` | `82b1fa623cc2d9c7a757b747ff706e62899ba160c575093ddfb1f38481541bc3` |

The pinned upstream [LICENSE](https://github.com/microsoft/fluentui-system-icons/blob/83b26348c811f072429427ff48362238656524fe/LICENSE)
is reproduced below. Its original file-byte SHA-256 is
`69bc45dc42b9acb96a69823adbc6ae538374e3c0bde169b855b32c48eaaef52f`.
The MIT notice covers the listed Microsoft assets, not original FunDEM control
artwork or the application logo.

The shared DPI-aware renderer retains the common 20 logical-pixel object slot,
87.5% ink envelope and neutral enabled/disabled colors. Render and transport
glyphs remain 16 px, Add remains 14 px in a 24 px target, workspace glyphs remain
20 px in 40 px targets, and tree rows remain 28 px. Existing iconless Results
nodes remain iconless.

## MIT License

Copyright (c) 2020 Microsoft Corporation

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
