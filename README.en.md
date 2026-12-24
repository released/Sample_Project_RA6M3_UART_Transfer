# Sample_Project_RA6M3_UART_Transfer

[繁體中文](README.md) | [English](README.en.md)

Standalone UART transfer example for EK-RA6M3, with PING, ECHO and counters.

- Board/MCU: EK-RA6M3 v1 / R7FA6M3AH3CFC.
- IDE/SDK: e² studio, FSP 6.7.0, LLVM Embedded Toolchain for Arm 22.1.0.
- Default data link: 115200 baud, 8-N-1.
- The PC communicates through an MCU Host Bridge. SCI7 carries separate diagnostic text.
- The 1 ms GPT0 ISR counts and sets flags. `loop()` consumes flags for LED/Log work.

## Build and operation

1. Import this project in e² studio, select FSP 6.7.0 and use **Project → Build Project**.
2. Download `Debug/Sample_Project_RA6M3_UART_Transfer.elf` through the onboard J-Link/SWD, leave the debugger and reset.
3. Connect the data interface and separate diagnostic Log. Use **Open + Probe Host** in the Tool.
4. Select **Custom Transfer → Discover Test Target → Transfer Test**.

The standalone programmer HEX/ELF is the input. Transfer tests require no App BIN and link no Flash erase/program services.

## Detailed guide

The detailed guide is in Traditional Chinese: [Markdown](docs/PROJECT_GUIDE.md), [offline HTML](docs/PROJECT_GUIDE.html), [PDF](docs/PROJECT_GUIDE.pdf).

- [Wiring and power](docs/PROJECT_GUIDE.html#接線與供電)
- [Boot mode and onboard J-Link](docs/PROJECT_GUIDE.html#Boot-mode-與版載-J-Link)
- [Mechanisms and source](docs/PROJECT_GUIDE.html#機制與原始碼)

Paired projects: `Sample_Project_RA6M3_ISP_Boot_loader_UART` and `Sample_Project_RA6M3_ISP_Boot_loader_UART_app`. Standalone example: `Sample_Project_RA6M3_UART_Transfer`.

Keep J16 open for normal Flash execution. J10 DEBUG USB provides onboard J-Link/SWD programming.
SCI7 Log uses a separate 3.3-V-compatible USB-UART adapter on J23; it is independent of the debug connection.

## UART terminal and ALIVE

- SCI7 Log uses 115200 baud, 8-N-1, independently of the ISP data interface.
- MCU Log TX: P613/J23-2. MCU Log RX: P614/J23-1. USB-UART and EVB share a ground and use 3.3 V compatible signals.
- Terminal commands `Z`, `z`, `X` and `x` request a normal MCU software reset, without Enter.
- Foreground `UARTx_Process()` owns these keys. An active ISP stream, incomplete packet or outstanding reply defers reset until idle.
- The reset message completes before reset. This does not send Tool Enter Boot or set an ENTER cookie.
- Each ALIVE line increments the independent `uint32_t g_u32_counter` by 1: `count=1, 2, 3...`. Startup initializes it to 0.
- `get_tick()` remains the 1 ms timer and timeout source. Boot has no terminal command handler.

## Packet trace

- Custom Transfer and App use the same framed RX/TX trace format as RL78/RH850: sequence, command, length and complete payload.
- Payload bytes use uppercase hexadecimal, 8 bytes per CRLF row. The final row shorter than 8 bytes also ends with CRLF; empty payloads use `data=[]`.
- The foreground handles formatting through the complete `tiny_printf()` formatter. Interrupt callbacks only queue data.
- A bounded 4-record queue keeps protocol handling active when Log output cannot keep up. Overflow is reported as `TRACE ISP LOG_DROP=0xNNNN`.
- I2C TX is logged after physical reply completion. An abandoned reply is not logged as delivered.
- ALIVE waits for a packet trace to finish, preserving the pending timer event.
- Xmodem framed commands use the UART trace label. CRC128 streaming remains serviced without logging every raw block.
- `RA6M3_LOG_ENABLE` in `src/isp_project_config.h` controls diagnostic trace and periodic Log. Boot excludes packet trace.

## Role and startup flow

- Role: Transfer.
- [RA6M3 / UART Boot/App flow and platform differences](https://released.github.io/slide_boot_loader_for_RA6/architecture.html#boot-flow-ra6m3-uart).
- Transfer uses its own programmer HEX and has no Flash-update path.
- Boot and App must retain matching image and IRQ contracts.
- [Board-evidence scope, timings and result limits](https://released.github.io/slide_boot_loader_for_RA6/experiments.html#ra6m3-uart-transfer-measurements).

## Validated UART workflow

- EK-RA6M3 v1: standalone PING, 96-byte ECHO and counter reads passed.
- The paired Boot/App supports the formal App and 64, 128, 256, 512, 1024 and 1952 KiB update images.
- The measured updates confirm END CRC, APP_READY and all 256 installed metadata bytes, with zero Bridge UART RX errors and drops.
- Host counter assessment remains `UNAVAILABLE`. Diagnostic `LOG_DROP` reports omitted text records separately from binary UART RX drops.
- Transfer uses its own programmer image and requires no App BIN. Boot stays silent and has no terminal reset commands.
- [Update timings, report summaries and result limits](https://released.github.io/slide_boot_loader_for_RA6/experiments.html#ra6m3-uart-update-measurements).
- Source repositories: [Transfer](https://github.com/released/Sample_Project_RA6M3_UART_Transfer) / [Boot](https://github.com/released/Sample_Project_RA6M3_ISP_Boot_loader_UART) / [App](https://github.com/released/Sample_Project_RA6M3_ISP_Boot_loader_UART_app).

[IDE settings and special-file operations](https://released.github.io/slide_boot_loader_for_RA6/ide-settings.html#ide-ra6m3)
