# DapStudio Windows runtime notices

Protocol and product names in DapStudio describe communication and data-format
compatibility, not certification, vendor affiliation, or endorsement. Protocol
support does not grant rights to third-party implementations or target-side SDKs.
This file covers the redistributed software components and their license terms;
it does not grant a license for DapStudio itself. The component overview and source
attributions are in `THIRD_PARTY_NOTICES.md`, included alongside this file in the
installer.

This package dynamically links the unmodified Qt 6.8.3 MinGW Windows x64 libraries
Core, Gui, Widgets, Network, SerialPort, HttpServer, WebSockets, Svg and Multimedia, along with
their deployed Qt plugins. Qt copyright belongs to The Qt Company Ltd. and other
contributors. Per-module copyright, license expressions, bundled third-party
components and upstream locations are recorded in the accompanying Qt SPDX files.

Qt HTTP Server is offered under GPL-3.0-only or a commercial Qt license. It is not
an LGPL module. The project's release owner must choose a distribution arrangement
consistent with that license (including the application's corresponding source
under the applicable GPL terms, or appropriate commercial licensing). This notice
does not select or grant a license for the DapStudio application itself.

Other deployed Qt modules offer LGPL-3.0/GPL/commercial alternatives as specified
in their SPDX documents. Preserve users' rights to replace/relink the dynamically
linked libraries. License texts are included; corresponding upstream source:

- https://download.qt.io/archive/qt/6.8/6.8.3/submodules/
- https://code.qt.io/cgit/qt/qtbase.git/tag/?h=v6.8.3
- https://code.qt.io/cgit/qt/qthttpserver.git/tag/?h=v6.8.3

hidapi 0.15.0 (BSD-style license option) and libusb 1.0.30 (LGPL-2.1-or-later)
remain separate DLLs. See THIRD_PARTY_NOTICES.md and LGPL-2.1-only.txt. Sources:

- https://github.com/libusb/hidapi/tree/hidapi-0.15.0
- https://github.com/libusb/libusb/tree/v1.0.30

MinGW-w64 GCC 13.1 runtime libraries are distributed with their supplied license
texts (gcc, winpthreads and mingw-w64 subdirectories). GCC runtime components
include the GCC Runtime Library Exception; see gcc/COPYING.RUNTIME.
Source/toolchain: https://download.qt.io/development_releases/prebuilt/mingw/

NSIS installer engine licenses are in NSIS.txt. Upstream: https://nsis.sourceforge.io/

Camera object detection bundles YOLOX-Nano (Apache-2.0) and ONNX Runtime CPU 1.23.2
(MIT plus upstream dependency notices), without Python or GPU libraries. Sources:
https://github.com/Megvii-BaseDetection/YOLOX and https://github.com/microsoft/onnxruntime.
See YOLOX-Apache-2.0.txt, ONNX-Runtime-MIT.txt and ONNX-Runtime-ThirdPartyNotices.txt.
Four app-local Microsoft Visual C++ 14.44.35211 x64 runtime DLLs accompany ONNX
Runtime; Microsoft-VC-Runtime.rtf contains their Microsoft license terms.

Hardware drivers, CMSIS-Pack/FLM vendor packages and proprietary logic-analyzer
firmware are not bundled. Users install/import those separately as required.
