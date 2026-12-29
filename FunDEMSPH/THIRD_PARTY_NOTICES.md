# FunDEMSPH third-party notices

The packaged `licenses/` directory contains the component texts and notices for this Windows x64 CPU and NVIDIA GPU package.

## Numerical libraries

FunDEMSPH uses FunDEMGamma for the numerical core and SPHinXsys for fluid dynamics. The SPHinXsys source revision is `fe6c7ea38f0163d509cfc03e24d66ce955891aad`. The numerical dependencies include oneTBB, hwloc, Simbody, LAPACK, OpenBLAS, Eigen, Boost.Geometry, Boost.Program_options, fmt, spdlog and zlib. The package uses the thread-safe shared HDF5 1.14.6 C library for native output and checkpoint import.

## Qt

The application dynamically links the Qt 6.8.3 Core, GUI, Widgets, OpenGL, OpenGLWidgets, Concurrent and SVG modules and includes matching Windows platform, image-format, style and icon-engine plug-ins. Qt is provided by The Qt Company and contributors under the applicable terms in the supplied LGPLv3, GPLv3 and Qt SPDX files. You may replace the Qt runtime with compatible libraries and debug such modifications under the applicable license. The matching [Qt source archives](https://download.qt.io/archive/qt/6.8/6.8.3/submodules/) include Qt Base and Qt SVG.

## Runtime components

The package uses Microsoft Visual C++ x64, LLVM OpenMP and GCC/MinGW-w64 runtime components. Their license files and runtime exceptions accompany the binaries. The [MSYS2 source repository](https://repo.msys2.org/mingw/sources/) provides sources for MinGW-w64 runtime packages. Windows Media Foundation supplies the video encoding APIs.

## Fluent System Icons

Selected monochrome interface icons are from Microsoft's Fluent System Icons,
Regular set. Their detailed provenance is maintained in the source asset
notice, distributed as `licenses/Fluent-System-Icons-NOTICE.md`. Events use
Animal Paw Print 20 Regular; level-set geometries, packings and instances use Cube
20 Regular; Particle External Constraints use Link 20 Regular. These are
untouched originals from commit
`83b26348c811f072429427ff48362238656524fe`. The notice records their original
paths and file-byte SHA-256 values. Their pinned
[official license](https://github.com/microsoft/fluentui-system-icons/blob/83b26348c811f072429427ff48362238656524fe/LICENSE)
is reproduced below. The icon for sphere packings, sphere instances, Fluid Blocks and Fluid Jets is
original FunDEM artwork. It depicts an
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
The Render View toolbar glyphs, including **Fit All**, **Fit Selection** and **Orbit Selection**, use original FunDEM CAD artwork.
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


## GPU runtime

The CUDA runtime, CCCL, Intel LLVM SYCL, oneDPL, Unified Runtime and related components are listed in the packaged `licenses/GPU-THIRD-PARTY-NOTICES.txt`. The graphics driver is supplied separately by NVIDIA.
