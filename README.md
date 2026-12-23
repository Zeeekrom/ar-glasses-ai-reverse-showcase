# T1.3 · AR Glasses AI Reverse

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**A phone app of my own for the AR glasses I wear every day: live captions, translation and an AI that answers while the conversation is still going.** **Prototype**: the main features were first tried on the real glasses on 23 December 2026; I do not use it daily yet.

| | |
|---|---|
| **Problem** | My AR glasses only work with the maker's app. When I am helping someone, I want what they say to become text by itself and an AI's answer to appear on the spot, with no typing. The official app cannot do that. They are the pair I wear every day, so they must not be broken. |
| **What I built** | An app that puts live captions and translation on the lens, answers spoken questions with an AI (which can look up the weather and the web), rolls a teleprompter script, shows notifications and navigation, and saves each conversation as a tidy transcript. Chinese interface, with an English option. |
| **Key choice** | No firmware flashing and no opening the glasses: the app only uses windows the glasses already have. Every experiment is written down before it starts. |
| **Results** | On the real glasses, 23 December 2026: English and Japanese come out in Chinese and my Chinese comes out in English, 0.6 to 1.6 seconds after a sentence ends; a spoken question is answered in about 3 seconds; captions of a news video ran for 3 minutes 40 seconds without a break. |
| **My part, AI's part** | AI (Claude Code) did the research, wrote the code and tests, and read the logs to find causes. I set the needs, the rules and the priorities, wore the glasses, and tried each version before it counted as working. |
| **What went wrong, and limits** | The glasses restarted twice during testing and recovered by themselves; both causes were fixed. Captions were tested with videos, not yet with a real person across a table. Navigation only has driving icons so far. Recognition and translation need the internet. |
| **Tools** | Android (Java) · cloud speech recognition · Claude · Claude Code · open-source projects listed at the end |

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-3/)

## The idea

Consumer AR glasses are usually locked to their stock companion apps. This is a **DIY** project on the pair I actually wear: a phone app that does what I need in a real conversation, without putting the glasses at risk.

## Guardrails

- **Keep the glasses intact:** no firmware flashing, no factory reset, no physical teardown.
- **Ask first:** captions pick up the other person's voice, so they are asked before it is switched on.
- **Only the permissions it needs:** phone permissions the app does not use were removed, and a test keeps them out.
- **Results only:** I wear these glasses every day, so this page does not say how the app connects to them. No code, logs, device details or conversations are published here.

## Progress

- **14 November 2026:** a first, read-only look at the glasses.
- **23 December 2026:** the app connected to the glasses for the first time; captions, translation, the voice assistant and the teleprompter were tried on them the same day.
- **Next:** a real person talking across a table, then the AI's answer on the phone in the middle of the conversation.

## Status

Prototype, tested by one person on one pair of glasses. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you are building something for smart glasses too, I would love to compare notes: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

**Open-source projects used:** a community client for smart glasses by Panny777 (MIT) and bleak (MIT), each under its own licence.

Last updated 23 December 2026. An independent personal project, not affiliated with or endorsed by any device vendor.

© 2026 AR Glasses AI Reverse. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
