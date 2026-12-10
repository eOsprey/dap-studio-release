# Third-party notices

## Protocol names and software licenses

Protocol compatibility and software licensing are documented separately. References
to CMSIS-DAP, SEGGER RTT / SystemView, VOFA+, MQTT, Modbus, CANopen, EtherCAT, and
other protocols or products describe the implemented communication or data format.
They do not imply certification, vendor affiliation, or endorsement, and do not
grant a license to third-party implementations, SDKs, documentation, or trademarks.

This file records included third-party components; it does not grant a project
license for DapStudio. Target-side SDKs, hardware drivers, CMSIS-Pack / FLM packages,
and separately obtained firmware retain their own terms. Check the terms of the
actual component and version being used or redistributed.

## Component overview

The following overview identifies the principal bundled components. Source and
license details follow below; Qt plugins, toolchain runtimes, installer components,
and their accompanying notices are covered by `packaging/THIRD-PARTY.md` in the
source and public documentation repositories (`THIRD-PARTY.md` beside this file
in the installer).

| Component / version | Use and distribution | License / notice location |
| --- | --- | --- |
| Qt 6.8.3 | Dynamically linked application modules and deployed plugins | Per-module SPDX and license texts in the installer; Qt HTTP Server is GPL-3.0-only or commercial, not LGPL. |
| FFmpeg 7.1 | Public headers and Qt-distributed multimedia DLLs | LGPL-2.1-or-later; `ffmpeg/COPYING.LGPLv2.1`, source details in `ffmpeg/README.md`. |
| ch32-rs/wlink, commit `d951cb8271b0d9d52c1b1f2f5e873595888a7878` | CH32H417 RAM flash loader | MIT; `wch/LICENSE-wlink.txt`. |
| hidapi 0.15.0 | Unmodified USB HID runtime DLL | BSD-style license option; full text below. |
| libusb 1.0.30 | Unmodified USB runtime DLL | LGPL-2.1-or-later; upstream source below and license text in the installer. |
| YOLOX-Nano | Bundled local camera detection model | Apache-2.0; `yolox/LICENSE`. |
| ONNX Runtime CPU 1.23.2 | Local model inference runtime | MIT; `onnxruntime/LICENSE` and `onnxruntime/ThirdPartyNotices.txt`. |
| Microsoft Visual C++ runtime 14.44.35211 x64 | Application-local runtime dependencies for ONNX Runtime | Microsoft terms; `vcruntime/LICENSE.rtf`. |

Paths above are relative to `third_party` in the source repository. Public
documentation does not mirror all component files; the installer includes the
redistributed components' license texts under the names listed in the distribution
notices. This overview does not replace those full license texts.

## Component sources and notices

FFmpeg 7.1 public headers in `ffmpeg/include` and the dynamically linked
Qt-distributed FFmpeg DLLs are licensed under LGPL-2.1-or-later. The source
archive, digest and generated platform configuration are documented in
`ffmpeg/README.md`; the complete license is `ffmpeg/COPYING.LGPLv2.1`.
Upstream source: https://ffmpeg.org/releases/ffmpeg-7.1.tar.xz
Preserve recipients' rights to replace/relink these separate DLLs.

The CH32H417 RAM flash loader in `wch/ch32h417_loader.h` comes from
[ch32-rs/wlink](https://github.com/ch32-rs/wlink), commit
`d951cb8271b0d9d52c1b1f2f5e873595888a7878`, under the MIT license.
Copyright (c) 2023 Andelf. The complete license is in `wch/LICENSE-wlink.txt`
and is included in the Windows installer.

This project dynamically links the following unmodified upstream Windows x64 binaries:

- hidapi 0.15.0 — distributed under its BSD-style license option. Upstream: <https://github.com/libusb/hidapi/tree/hidapi-0.15.0>
- libusb 1.0.30 — GNU Lesser General Public License v2.1 or later. Upstream source: <https://github.com/libusb/libusb/tree/v1.0.30>

Camera detection also includes YOLOX-Nano (Apache-2.0, `yolox/LICENSE`), ONNX
Runtime CPU 1.23.2 (MIT, `onnxruntime/LICENSE`, with dependency notices in
`onnxruntime/ThirdPartyNotices.txt`), and Microsoft Visual C++ runtime 14.44.35211
x64 (`vcruntime/LICENSE.rtf`). The respective README files record upstream
downloads and deployment details. Model inference is entirely local.

## hidapi BSD-style license

Copyright (c) 2010, Alan Ott, Signal 11 Software
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

- Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
- Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
- Neither the name of Signal 11 Software nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

The complete libusb LGPL-2.1 license and corresponding source are available from the upstream link above. When distributing this application, ship the license text and preserve the recipient's LGPL relinking/replacement rights for `libusb-1.0.dll`.
