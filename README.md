# T1.3 · AR Glasses AI Reverse

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Hardware DIY for everyday personal AR glasses: mapping the Bluetooth protocol to build custom features**. **Research**: read-only so far; my own code has not written any data to the glasses yet.

| | |
|---|---|
| **Problem** | My AR glasses only work with the maker's app, so the features I want (a line on the glasses when a long job finishes, live captions in class, bus alerts) are not there. They are the pair I wear every day, so they must not be bricked. |
| **What I built** | A careful, read-only look at how the glasses talk to my phone over Bluetooth: scanning, listing what the glasses offer, and comparing the logs line by line with open community notes on the previous model. The route has 4 steps and 2 are done. No firmware flashing, no opening the glasses. It builds on the open-source Python Bluetooth library bleak (MIT), Nordic's free nRF Connect tool and that community research. |
| **Key choice** | Work only at the Bluetooth protocol layer, and write the experiment record before every action instead of probing freely, because this is the pair I wear every day and a mistake could brick it. Only methods and conclusions are published, never device addresses, raw logs or captures. |
| **Results** | 2 of 4 steps done on 14 November 2026: the glasses' Bluetooth transport layer matches the previous generation's, and there are 9 data channels under the main service, 5 of them new. Data my own code has written to the glasses: 0. Not yet checked: the encrypted handshake and the app-level messages. |
| **My part, AI's part** | AI (Claude Code) ran the feasibility assessment, wrote the read-only scanning and log-reading tools, checked the logs against the older model's documents, and labelled every claim as verified, sourced or guessed. I set the spec and the rules, decided how each result is checked, and accepted or rejected every change. |
| **What went wrong, and limits** | One early guess ("the glasses are paired with another phone") was proved wrong by the next experiment's log and corrected the same night. Limits: only the transport layer is checked; nothing has been sent to the glasses, and the planned custom text display has not started. |
| **Tools** | Python · bleak · nRF Connect · Android Bluetooth log · Claude Code |

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-3/)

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
