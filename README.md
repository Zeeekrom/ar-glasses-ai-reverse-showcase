# T1.3 · AR Glasses AI Reverse

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Hardware DIY for everyday personal AR glasses: mapping the Bluetooth protocol to build custom features**

## The idea

Consumer AR glasses are usually locked to their stock companion apps. This project is straightforward hardware/software **DIY** on the smart glasses I actually wear day to day: understanding the Bluetooth protocol so I can build my own client and add new features — such as agent completion alerts, live lecture captions, transit reminders and custom experiments — without risking hardware damage.

## Guardrails while tinkering

- **Keep the glasses intact:** work at the Bluetooth protocol layer only — no firmware flashing, no OTA or factory-recovery commands and no physical teardown.
- **Read before writing:** inspect advertising packets and GATT characteristics first so only understood, reversible display and control frames are sent.
- **No redistribution:** proprietary companion apps, firmware images and raw packet captures stay private.

## Progress

- **14 November 2026:** completed initial BLE advertising scan and read-only GATT enumeration on personal hardware, confirming BLE service continuity with documented earlier-generation protocol behaviour.
- **Next:** verify minimal reversible text-display framing before building a small notification client.

## Status

Early hardware-protocol validation (BLE layer verified; custom text display pending). No proprietary captures or binaries are published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have worked on wearable BLE protocols safely, I would love to compare notes: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 6 December 2026. An independent personal study, not affiliated with or endorsed by any device vendor.

© 2026 AR Glasses AI Reverse. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
