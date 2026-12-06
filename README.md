# T1.3 · AR Glasses AI Reverse

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Read-only Bluetooth protocol research for personal smart glasses**

## The idea

Consumer AR glasses ship with narrow companion apps. This study investigates whether non-destructive, read-only protocol observation on personally owned hardware can support a minimal custom text-display client — for showing agent completion alerts, live captions or transit reminders.

## Safety & ethics boundaries

- **No bricking, no teardown:** Bluetooth protocol layer only; no firmware flashing, no OTA or factory-recovery commands, no hardware disassembly.
- **Read-only first:** observe advertising packets and GATT structure before sending any reversible display message.
- **No redistribution:** proprietary companion apps, firmware images and raw packet captures stay private.

## Progress

- **14 November 2026:** completed initial BLE advertising scan and read-only GATT enumeration on personal hardware, confirming BLE service continuity with documented earlier-generation protocol behaviour.
- **Next:** verify minimal reversible text-display framing before building a small notification client.

## Status

Early hardware-protocol validation (BLE layer verified; custom text display pending). No proprietary captures or binaries are published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have worked on wearable BLE protocols safely, I would love to compare notes: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 6 December 2026. An independent personal study, not affiliated with or endorsed by any device vendor.

© 2026 AR Glasses AI Reverse. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
