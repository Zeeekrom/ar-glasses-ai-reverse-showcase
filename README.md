# T1.3 · AR Glasses AI Reverse

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Hardware DIY for everyday personal AR glasses: mapping the Bluetooth protocol to build custom features**

> [!IMPORTANT]
> **Invite-only reading room: the full write-up of this project.** Design notes, diagrams, data and selected code that this page leaves out. First time here? Request access first: sign-in codes go only to approved emails.
>
> [![Request access](https://img.shields.io/badge/Request%20access-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already approved? Sign in →](https://img.shields.io/badge/Already%20approved%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-3/)

## The idea

Consumer AR glasses are usually locked to their stock companion apps. This project is straightforward hardware/software **DIY** on the smart glasses I actually wear day to day: understanding the Bluetooth protocol so I can build my own client and add new features without risking hardware damage.

## Guardrails while tinkering

- **Keep the glasses intact:** work at the Bluetooth protocol layer only — no firmware flashing, no OTA or factory-recovery commands and no physical teardown.
- **Read before writing:** only understood, reversible commands are sent.
- **No redistribution:** proprietary companion apps, firmware images and raw packet captures stay private.

## Progress

- **14 November 2026:** completed initial BLE advertising scan and read-only GATT enumeration on personal hardware.
- **Next:** custom text display.

## Status

Early hardware-protocol validation (BLE layer verified; custom text display pending). No proprietary captures or binaries are published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have worked on wearable BLE protocols safely, I would love to compare notes: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 13 December 2026. An independent personal study, not affiliated with or endorsed by any device vendor.

© 2026 AR Glasses AI Reverse. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
