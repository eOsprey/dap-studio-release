<p align="center"><img src="docs/assets/dapstudio.svg" alt="DapStudio" width="112"></p>

<h1 align="center">DapStudio</h1>

<p align="center">An embedded development workbench for debugging, flashing, and protocol analysis</p>

<p align="center">
  <img src="docs/assets/badge-windows.svg" alt="Windows 10 / 11 x64">
  <img src="docs/assets/badge-qt.svg" alt="Qt 6.8">
  <img src="docs/assets/badge-cpp.svg" alt="C++20">
  <img src="docs/assets/badge-cmake.svg" alt="CMake / Ninja">
</p>

<p align="center"><a href="README.md">简体中文</a> · <b>English</b></p>

<p align="center">
  <a href="#features">Features</a> · <a href="#quick-start">Quick start</a> ·
  <a href="#user-manual">Documentation</a>
</p>

DapStudio brings CMSIS-DAP programming and debugging, serial and network communication, live waveforms, logic analysis, and automation interfaces into one Qt desktop application. Open tools as individual tabs for firmware development, device integration, and bench data analysis.

## Screenshots

[![DAP connection and programming workbench guide](docs/help/images/dap.png)](docs/help/images/dap.png)

<details>
<summary>View the SystemView analysis interface</summary>

[![SystemView real-time analysis guide](docs/help/images/systemview.png)](docs/help/images/systemview.png)

</details>

These annotated guides ship with the application and use Chinese labels. Empty lists and disconnected states illustrate the layout; they do not indicate a completed hardware connection or capture.

## Features

| Tool | Capabilities |
| --- | --- |
| <img src="src/assets/toolbar/burn.svg" width="24" alt=""> **DAP programming** | CMSIS-DAP v1 HID / v2 Bulk, SWD / JTAG, USB / elaphureLink; BIN, Intel HEX, and ELF32 images; erase, program, and read-back verification. |
| <img src="src/assets/toolbar/pack.svg" width="24" alt=""> **Pack / FLM** | Online device search, CMSIS-Pack import, standalone FLM algorithms, routing across flash regions, multiple firmware images, and option-byte configuration. |
| <img src="src/assets/toolbar/debug.svg" width="24" alt=""> **RTT / GDB / SWO** | Multichannel RTT terminals, a GDB Remote Server, register and memory access, hardware breakpoints, watchpoints, and CoreSight / ITM analysis. |
| <img src="src/assets/toolbar/chip-id.svg" width="24" alt=""> **WCH-Link / Keil** | A dedicated WCH-Link page for CH32H417 programming and debugging; a virtual Keil debugger shares the probe managed by DapStudio. |
| <img src="src/assets/toolbar/serial.svg" width="24" alt=""> **Serial / YMODEM** | Text and HEX communication, timestamps, virtual serial-port proxy capture, and YMODEM file transfer. |
| <img src="src/assets/toolbar/network.svg" width="24" alt=""> **TCP / UDP / MQTT** | TCP / UDP clients and servers; an MQTT 3.1.1 test broker with QoS 0/1/2, retained messages, wills, persistent sessions, authentication, and TLS. |
| <img src="src/assets/toolbar/modbus.svg" width="24" alt=""> **Modbus** | RTU / TCP point configuration, register and coil access, polling, address scanning, and CSV configuration import/export. |
| <img src="src/assets/toolbar/can.svg" width="24" alt=""> **CAN / CANopen** | CAN / CAN-FD frames, filtering and logging, EDS / DCF dictionaries, and PDO / SDO analysis through simulated loopback or a custom TCP bridge. |
| <img src="src/assets/toolbar/ethercat.svg" width="24" alt=""> **EtherCAT** | Passive capture, offline PCAP / PCAPNG analysis, and ESI / ENI XML editing. |
| <img src="src/assets/toolbar/vofa.svg" width="24" alt=""> **Oscilloscope** | Serial / TCP / UDP / RTT waveforms, FireWater / JustFloat / RawData, ELF / AXF variable sampling, Watch access, and CSV export. |
| <img src="src/assets/toolbar/logic-analyzer.svg" width="24" alt=""> **Logic analyzer** | Digital capture, waveform inspection, and protocol decoding with compatible devices. |
| <img src="src/assets/toolbar/systemview.svg" width="24" alt=""> **SystemView** | Multicore task and interrupt timelines, runtime statistics, logs, Data Sample, Marker and Heap analysis, and recording-file decoding. |
| <img src="src/assets/toolbar/camera.svg" width="24" alt=""> **Camera** | Preview, PNG snapshots, silent MP4 recording, and loop storage with continuous, motion, or local object-detection triggers. |
| <img src="src/assets/toolbar/firmware-merge.svg" width="24" alt=""> **Firmware tools** | Image merging, comparison, and layout configuration for multiple images. |
| <img src="src/assets/toolbar/mcp.svg" width="24" alt=""> **MCP / data streams** | Standard Streamable HTTP MCP, tool discovery, project builds and device operations, plus token-authenticated TCP stream subscriptions. |

### Devices and scope

- The current development and validation environment is **Windows 10/11 x64**. The repository includes Windows-specific dependencies and build scripts.
- CMSIS-DAP v1 uses the system HID driver. v2 Bulk typically requires WinUSB on the corresponding **Bulk interface**. Keep the original drivers for other composite-device interfaces, such as serial ports and mass storage.
- Wireless elaphureLink requires firmware compatible with the v1.x length-framed protocol; the default port is `3240`.
- CAN hardware communication requires a compatible custom TCP bridge. EtherCAT provides passive analysis; live capture requires an Npcap / WinPcap-compatible runtime.
- The MQTT broker is intended for development testing and supports one authentication account. See individual documents for supported logic analyzers, WCH-Link devices, SystemView targets, and validation coverage.

## Quick start

### Run the application

Download the Windows x64 installer from the [GitHub release repository](https://github.com/eOsprey/dap-studio-release/releases/latest). It also hosts the Chinese and English project introductions and illustrated user manual; access to the private source repository is not required.

If you have a Windows installer, install it and launch DapStudio from the Start menu. You can also run `DapStudio.exe` from a portable package or a local Debug build; keep its DLLs, models, and Qt plugin directories alongside it.

Open a page from the toolbar or Tools menu. Press **F1** for the built-in illustrated manual. You can explore pages and offline files before connecting hardware according to the relevant tool guide.

### Program your first target

1. Connect target power, ground, and debug signals. Refresh and connect the probe on the **DAP** page.
2. Search for and install a support package on the **Pack** page, or import a local `.pack` / `.FLM`. Select the exact device part number fitted to your board.
3. Open or drop a BIN / HEX / ELF image. Check addresses, flash algorithms, erase options, and verification settings.
4. Start programming, follow the confirmation prompts, and inspect the final log and read-back verification result.

Device IDs usually identify an architecture or family rather than an exact part. For an initial wiring and algorithm check, MCP `pack_test` only calls `Init/UnInit`, without erasing or programming. See the [DAP guide](docs/help/dap.md) and [flash debugging notes](docs/help/dap.md).

### Connect an MCP client

Open the **MCP** page to start the service and generate a client configuration. The default endpoint is `http://127.0.0.1:9527/mcp`. Query `studio_capabilities` for the current tool catalog. Device writes, erase operations, and project builds follow the local authorization policy. See [MCP setup and examples](docs/help/mcp.md).

## User manual

[Illustrated manual (Chinese)](docs/help/overview.md) · [Download](https://github.com/eOsprey/dap-studio-release/releases/latest)

## Licensing and third-party components

This repository provides Windows installers and user documentation for DapStudio. No separate project license has been granted. Third-party components retain their own licenses; the installer includes their notices and license texts.

[Third-party notices](third_party/THIRD_PARTY_NOTICES.md) · [Distribution notices](packaging/THIRD-PARTY.md)
