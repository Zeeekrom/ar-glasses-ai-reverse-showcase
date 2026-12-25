# T1.3 · AR Glasses AI Reverse

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**A phone app of my own for the AR glasses I wear every day: captions and translation while someone talks, and when they ask something, an AI gives me a sentence I can say on the spot.** **Prototype**: tried on the real glasses on 23 and 24 December 2026; I do not use it daily yet.

| | |
|---|---|
| **Problem** | My AR glasses only work with the maker's app. When I am helping someone, I want what they say to become text by itself and an AI's answer to appear on the spot, with no typing. The official app cannot do that. They are the pair I wear every day, so they must not be broken. |
| **What I built** | A phone app: live captions and translation on the lens; when the other person asks something, an AI puts one English sentence I can say on the lens, with the meaning in Chinese and any steps on the phone. I can also ask it like a chat, by typing or sending photos, and it searches the web when it has to and names its sources. There is a voice assistant, a teleprompter, notifications and navigation too. Each conversation is saved as a transcript and tidied up on request. Chinese interface, with an English option. |
| **Key choice** | No firmware flashing and no opening the glasses: the app only uses windows the glasses already have. The lens gets one sentence that can be said as it is, and anything longer stays on the phone, because there is no time to read in a conversation. I choose when the AI answers: only when I press, or by itself once the other person has asked. |
| **Results** | On the real glasses: a translation 0.6 to 1.6 seconds after a sentence ends (23 December); in a conversation, an AI answer 1.0 to 1.6 seconds after a press, with the captions carrying on; on the phone, about 3.5 seconds for a typed question and about 6.5 for a photo or a web search (24 December). With earphones only: Chinese about 4 seconds after a sentence ends on average (5.8 on the first try), and an answer about 2 seconds after two taps on the earphones (25 December). All 402 automated tests pass. |
| **My part, AI's part** | AI (Claude Code) did the research, wrote the code and tests, and read the logs to find causes. I set the needs, the rules and the priorities, wore the glasses, and tried each version before it counted as working. |
| **What went wrong, and limits** | Not yet tried with a real person across a table, so how well it answers by itself, or tells my voice from the other person's, in a real conversation is unknown; telling voices apart has only been measured with computer-made voices. At first the AI's answers were too long and began by explaining the question; now it is one sentence. The glasses restarted twice during testing and recovered by themselves; both causes were fixed. Navigation only has driving icons so far. Recognition, translation and answers need the internet. |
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
- **Only my own voice is known:** the app tells "me" from "the other person" and never works out who someone is. What it stores about my voice stays on the phone; nothing is stored about anyone else's.
- **Only the permissions it needs:** phone permissions the app does not use were removed, and a test keeps them out.
- **Results only:** I wear these glasses every day, so this page does not say how the app connects to them. No code, logs, device details or conversations are published here.

## Progress

- **14 November 2026:** a first, read-only look at the glasses.
- **23 December 2026:** the app connected to the glasses for the first time; captions, translation, the voice assistant and the teleprompter were tried on them the same day.
- **24 December 2026:** the AI can answer in the middle of a conversation, by a press, by typing or with photos; transcripts can come with a recording and be backed up to my own cloud drive.
- **25 December 2026:** the same app also works with ordinary earphones and no glasses: it hears another language and reads the Chinese into my ear; it hears a question and reads me an answer; I say something in Chinese and it tells me how to say it in English. I tried it several times in one day, and each time fixed what had gone wrong.
- **Next:** the Chinese in my ear was fast one moment and slow the next; a new version fixes that and still has to be tried. Then a real person across a table, to see how well the automatic answers and telling voices apart work.

## Status

Prototype, tested by one person on one pair of glasses. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you are building something for smart glasses too, I would love to compare notes: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

**Open-source projects used:** a community client for smart glasses by Panny777 (MIT) and bleak (MIT), each under its own licence.

Last updated 25 December 2026. An independent personal project, not affiliated with or endorsed by any device vendor.

© 2026 AR Glasses AI Reverse. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
