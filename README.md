# bcm5780_eth.device

SANA-II network driver for the on-board dual Gigabit Ethernet
(Broadcom BCM5780, PCI 14e4:166a) of the **PowerMac G5 PowerMac11,2**
under **MorphOS 3.21 or newer** (it does not work on MorphOS 3.20).

MorphOS supports the on-board Ethernet of the G5 only on PowerMac7,x
models. This driver makes both on-board ports usable on PowerMac11,2.

**Current version: 1.1** (20.12.2026). Tested on the 2.0 GHz and 2.3 GHz
dual core models. This is an unofficial driver, written as a hobby
project.

## Download

Get the LHA archive from the
[Releases](https://github.com/ProtMonster/MOS_BCM5780_Release/releases) page.

## Requirements

- PowerMac G5 PowerMac11,2 (dual core 2.0 / 2.3 GHz, quad 2.5 GHz)
- MorphOS 3.21 or newer (does not work on MorphOS 3.20)

## Features

- Both ports supported (unit 0 = first port, unit 1 = second port),
  also at the same time
- Works with the MorphOS TCP/IP stack, DHCP or static address, also at
  boot
- 10/100/1000 Mbit/s with automatic link negotiation; cable unplug /
  replug handled
- Multicast filter and promiscuous mode
- SANA-II type statistics for network monitors and screenbar modules
- Hardware error counters and error events
- Direct transmit (1.1): frames are sent from the caller's `BeginIO()`,
  without a task switch per frame
- Diagnostics tool `bcmdiag`

## Performance

PowerMac11,2 2.0 GHz, MorphOS 3.21, direct Gigabit link,
64 IP Request Buffers:

| Test | 1.1 | 1.0 | RTL8168 PCIe card |
|---|---|---|---|
| iperf2 TCP, G5 receiving | **656–659 Mbit/s** | 584 Mbit/s | 441–452 Mbit/s * |
| iperf2 TCP, G5 sending | **592–603 Mbit/s** | 172 Mbit/s | – |
| SMB copy, Samba → G5 | **~53 MB/s** | ~51.5 MB/s | 35.0–35.4 MB/s * |
| SMB copy, G5 → Samba | **~45 MB/s** | – | – |

\* measured with the default 16 IP Request Buffers

Stress tests with 1.1: 30 minutes of continuous receiving (137 GB) and
15 GB of sending without a single hardware error; several programs
sending at the same time at line rate without errors.

## Installation

1. Unpack the archive and double-click the **Install** icon. The
   Installer asks you to confirm that MorphOS 3.21 or newer is installed,
   copies `bcm5780_eth.device` to `SYS:Devs/Networks/` (an existing copy
   is kept as `bcm5780_eth.device.old`), optionally copies `bcmdiag` to
   `C:`, and opens the Network prefs.
2. In the Network prefs add a new interface:
   - Device: `bcm5780_eth.device` – enter **only the device name**, not a
     path (a path inserted by the file requester fails at boot)
   - Unit: `0` (first port) or `1` (second port)
   - Address: DHCP (or your static settings)
3. Recommended: interface → Expert → "IP Request Buffers" = **64**.
   The default (16) is too small for Gigabit bursts; 64 noticeably
   improves throughput. This is a stack setting and helps other
   Gigabit drivers too.
4. Save and reboot.

Manual installation, from a Shell in the archive directory:

```
Copy bcm5780_eth.device SYS:Devs/Networks/
Copy bcmdiag C:
```

**Updating:** install the new version the same way and reboot – a
driver that is in use stays in memory until the next reboot. Check the
installed version with:

```
version SYS:Devs/Networks/bcm5780_eth.device
```

The user manual `bcm5780_eth.guide` (AmigaGuide) in the archive
describes the setup, `bcmdiag` and troubleshooting in detail.

## bcmdiag

Run `bcmdiag` in a Shell. It shows the state of the loaded driver:
version and build time, open state of each unit, link and speed,
received / sent frames, TX state, the chip's hardware counters (CRC and
alignment errors, collisions, dropped frames) and the multicast filter.
On a healthy network all error counters stay at 0.

## Archive contents

```
bcm5780_eth/Install             Installer script
bcm5780_eth/bcm5780_eth.guide   user manual (AmigaGuide)
bcm5780_eth/bcm5780_eth.device  the driver
bcm5780_eth/bcmdiag             diagnostics tool
bcm5780_eth/LICENSE, NOTICE     license, third-party notice
bcm5780_eth/Source/             complete source code and developer
                                documentation
```

## Version history

- **1.1** (20.12.2026) – direct transmit: sending 3.4× faster
  (172 → ~600 Mbit/s), receiving 584 → 656 Mbit/s; `bcmdiag` shows the
  TX state and has developer commands (`PROFILE`, `TXMODE`, `PRI`).
- **1.0** (29.11.2026) – first release: Installer, AmigaGuide manual.
- **0.10** (21.11.2026) – hardware error counters, error events,
  multicast filter, fix for a freeze when a program took the interface
  offline under the running stack.
- **0.9** (21.11.2026) – SANA-II type statistics.
- **0.8** (17.11.2026) – first public test build.

## Disclaimer

This is an unofficial driver. Use it at your own risk.

## Credits

Developed with the assistance of Claude (Anthropic).

## License

BSD-2-Clause. Register offsets, values and the initialisation sequence
are derived from SLOF `lib/libbcm/bcm57xx.c` (IBM, BSD license). Linux
tg3 was used as a reference only; no code was copied. Details are in the
README included in the archive (`Source/README.md`).
