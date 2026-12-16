# FunDEM third-party notices

These notes identify the current desktop dependencies. Preserve the complete
vendor license texts and notices supplied with the actual binary package.
This document is not a substitute for them or a declaration that an arbitrary
locally assembled package is ready for redistribution.

## FunDEMGamma

The numerical core is FunDEMGamma. Include the original license and notices
for the revision selected for distribution. The desktop application has its
own source and distribution terms.

## Irregular sand packing

The sand example uses a transformed grain surface and signed-distance
samples from the [GeoTaichi granular assembly example](https://github.com/Yihao-Shi/GeoTaichi/tree/6cae5a6998c4f0be9f59b5615bf2e26857df824f/examples/dem/LevelSet/GranularAssemble/test2).
See the [upstream repository license](https://github.com/Yihao-Shi/GeoTaichi/blob/6cae5a6998c4f0be9f59b5615bf2e26857df824f/LICENSE).
The initial positions and orientations come from a separate reconstructed packing.

## HDF5

Windows runtime bundles with native Fast Start import dynamically link the
HDF5 C library from The HDF Group. Each bundle includes the original copyright and license
terms in `licenses/HDF5-LICENSE.txt` and `licenses/HDF5-LBNL-LICENSE.txt`.

## Qt 6

The desktop dynamically links the matching Qt 6 kit's Core, Gui, Widgets,
OpenGL, OpenGLWidgets, **Concurrent** and **Svg** modules. The delivered platform,
image-format, SVG icon-engine and optional style plugins belong to that same
kit. Do not replace MSVC Qt binaries with MinGW binaries, or mix versions.

Qt is provided by The Qt Company and contributors. The selected open-source
build uses its applicable LGPLv3/GPLv3 terms and component notices; package
the original license texts and SBOM/notices for the actual Qt base and Qt SVG
modules, including their bundled third-party components. Preserve the user's
ability to replace dynamically linked Qt libraries as required by the
applicable terms. Optional Qt modules/plugins must be reviewed when added,
not assumed covered by an unrelated previous package's notice.

Compression uses the matched Qt zlib where available; a build using a separate
zlib must additionally retain that supplied component's license/notice.

## Fluent System Icons

Selected monochrome interface icons are from Microsoft's Fluent System Icons,
Regular set. Their detailed provenance is maintained in the source asset
notice, distributed as `licenses/Fluent-System-Icons-NOTICE.md`. Events use
Animal Paw Print 20 Regular; LS geometry/templates/instances share Cube
20 Regular; Particle External Constraints use Link 20 Regular. These are
untouched originals from commit
`83b26348c811f072429427ff48362238656524fe`. The notice records their original
paths and file-byte SHA-256 values. Their pinned
[official license](https://github.com/microsoft/fluentui-system-icons/blob/83b26348c811f072429427ff48362238656524fe/LICENSE)
is reproduced below. The Sphere icon shared by Sphere templates/instances,
SPH Parameters and SPH Block/Jet instances is original FunDEM artwork: an
outline circle with one short internal arc. It, the FunDEM application logo
and approved original toolbar artwork are not Microsoft Fluent artwork.
The following MIT notice applies to the Fluent assets, not to all
application/core code.

### MIT License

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

## Historical Lucide Icons attribution

Earlier Render View Fit assets used Lucide `maximize-2` and `focus`.
The current fourteen toolbar glyphs, including **Fit scene** and **Fit selection**,
use original FunDEM CAD artwork from the approved preview.
The retained `licenses/Lucide-Icons-NOTICE.md` and ISC text below document
earlier bundles. Source: [Lucide Icons](https://github.com/lucide-icons/lucide);
license reference: [official LICENSE](https://raw.githubusercontent.com/lucide-icons/lucide/main/LICENSE).

### ISC License

Copyright (c) 2026 Lucide Icons and Contributors

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.

## Windows compiler and OpenMP runtimes

The MSVC package includes the selected x64 Microsoft Visual C++ redistributable
runtime files. The applicable Microsoft installation/redistribution terms and
its original ThirdPartyNotices govern those files; a copied notice alone is
not an additional license grant.

The selected host parallel runtime is redistributable LLVM OpenMP `libomp.dll`.
Keep its original supplied license in the package. Do not substitute an
experimental compiler-only runtime. A distinct LLVM-MinGW build, if supplied,
must carry its own LLVM, unwind and MinGW runtime notices and may not reuse
MSVC kit notices as proof of its dependencies.

## Optional NVIDIA CUDA runtime

A CUDA-enabled Windows build packages only reviewed redistributable runtime
files from its selected toolkit, not the toolkit/compiler or NVIDIA driver.
Include the actual NVIDIA CUDA Runtime and CUDA C++ Core Libraries terms and
notices where applicable. The current build profile uses CUDA 13.2; GPU and
Hybrid modes need a compatible installed NVIDIA driver and supported device.
CPU mode remains available without an NVIDIA GPU in the CUDA-enabled package.
CPU-only builds do not require distributing a CUDA runtime.

Compilation architectures and verified physical devices are separate facts.
Do not describe every compiled architecture as hardware-tested, or a runtime
copy as redistribution authorization beyond the supplied vendor terms.

## Platform APIs and examples

Windows H.264 MP4 export uses operating-system Media Foundation APIs; no
FFmpeg executable or codec SDK is bundled by this implementation. The
current non-Windows implementation explicitly reports MP4 as unavailable.

The built-in examples are distributed as accepted project
inputs. Keep any accompanying example-asset attribution.

ParaView, Blender, FEBio Studio and VS Code are workflow/design references,
not bundled applications. No endorsement by their owners is implied.
