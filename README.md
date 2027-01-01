# T1.3 · Hardware AI Reverse

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**One phone app of my own for several devices I use every day. AR glasses: captions, translation and hints while someone talks, to help me follow and keep up; I ask the other person before turning it on. Earphones: translation and the AI without the glasses. A smart band: notifications, a call when an AI has finished, and health records, without the maker's app.** **Prototype**: all three were tried on the real devices in December 2026. I do not use any of it daily yet.

<p align="center">
  <a href="https://zeeekrom.github.io/ar-glasses-ai-reverse-showcase/film/"><img src="film/preview.jpg" width="720" alt="Film cover: one app for the glasses, the earphones and the band"></a><br>
  <b><a href="https://zeeekrom.github.io/ar-glasses-ai-reverse-showcase/film/">▶ Watch the film</a></b> · 1:38 · narrated, captions available
</p>

| Device | What it does | How far it is |
|---|---|---|
| **AR glasses** | Live captions and translation, AI answers in a conversation, a voice assistant, a teleprompter, notifications, navigation | Used on the real glasses |
| **Earphones** | Another language is read to me in Chinese, and my Chinese in English; two taps, and the AI answers what was just said; three taps do one thing on the left and another on the right; battery of each side, finding them, sound presets; meetings recorded, told apart by speaker and summed up | Used with the real earphones |
| **Smart band** | Heart rate, blood oxygen, stress, sleep and steps, with a weekly health report put into words by an AI; phone notifications; a call when the AI on my computer has finished; the band's settings and alarms changed from the phone; phone and band find each other; my own QR codes on the band for others to scan; it vibrates for a phone call and shows who it is | Used with the real band; the app speaks to it directly, no longer by way of the maker's app. Phone calls have only been tried on a simulated phone |
| **Smartwatch** | Nothing yet | Researched, then set aside |

| | |
|---|---|
| **Problem** | My glasses, earphones and band each come with the maker's own app, and I get what that app offers, nothing more. What I want most: when I am helping someone, what they say becomes text by itself and an AI's answer is there on the spot, to read or to hear, with no typing. The glasses' official app cannot do that. I use these devices every day, so they must not be broken. |
| **What I built** | One phone app; a tap on the picture switches to another device, each with its own pages and settings. Glasses: live captions and translation on the lens; an AI puts one short hint on the lens, with the details on the phone. I can also ask it like a chat, by typing or sending photos, and it searches the web when it has to and names its sources. Each conversation is saved as a transcript and tidied up on request. Earphones: translation and answers are read out to me. Band: the app itself reads the records, passes on notifications and changes settings, and the maker's app can stay off; every number in the health report is worked out by the program, the AI only puts them into words, and an answer with a number that is not in the table is turned down. Chinese interface, with an English option. |
| **Key choice** | No firmware flashing and no opening anything: the app only uses what the devices already offer. Several devices share one app, so recognition, translation and the AI are built once and a new device does not start from zero. The lens gets one short sentence, and anything longer stays on the phone, because there is no time to read in a conversation. I choose when the AI answers. |
| **Results** | Measured on the real devices in December 2026. Glasses: a translation 0.6 to 1.6 seconds after a sentence ends; in a conversation, an AI answer 1.0 to 1.6 seconds after a press, with the captions carrying on. Earphones: Chinese about 4 seconds after a sentence ends on average; an answer about 2 seconds after two taps. Meeting notes: 2 minutes 15 seconds recorded, transcript and summary 12 seconds after stopping, two speakers told apart (tried once). Band: the app speaks to it directly, fetched its records with nothing missing, and steps and heart rate match the official app. None of the 680 automated tests of the 30 December version fails; 1 is skipped by default. |
| **My part, AI's part** | AI (Claude Code) did the research, wrote the code and tests, and read the logs to find causes. I set the needs, the rules and the priorities, and tried each version on myself before it counted as working. |
| **What went wrong, and limits** | At first the AI's answers were too long and began by explaining the question; now it is one sentence. The glasses restarted twice during testing and recovered by themselves; both causes were fixed. Limits: not yet tried with a real person across a table, so how well it answers by itself, or tells my voice from the other person's, in a real conversation is unknown; telling voices apart has only been measured with computer-made voices. Sleep on the band has not been compared with a real night yet. Recognition, translation and answers need the internet. |
| **Tools** | Android (Java) · cloud speech recognition · Claude · Claude Code |

<a href="images/poster.en.jpg"><img src="images/poster.en.jpg" width="300" alt="One-page poster"></a>

**One-page poster** · [中文](images/poster.zh.jpg)

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-3/)

## The idea

Glasses, earphones and bands are usually locked to their makers' companion apps. This is a **DIY** project on the ones I actually use: a phone app that does what I need in real life, without putting the devices at risk. It began with one pair of AR glasses; earphones and a band came later, which is why the repository name still says AR glasses.

## Guardrails

- **Keep the devices intact:** no firmware flashing, no factory reset, no physical teardown.
- **Ask first:** captions and translation pick up the other person's voice, so they are asked before it is switched on.
- **Only my own voice is known:** the app tells "me" from "the other person" and never works out who someone is. What it stores about my voice stays on the phone; nothing is stored about anyone else's.
- **Health records stay on the phone:** they are not uploaded and not backed up to a cloud drive. There is one exception: to write a health report, one table of results goes to an AI, and that can be switched off.
- **A report, not a diagnosis:** it names no illness and does not call anything normal or abnormal. Time without the band does not count, so it is never taken for no sleep or no steps.
- **On the band, only what can be changed back:** notifications, the time, settings, alarms and watch faces I pick myself; no system updates and no factory reset.
- **Only the permissions it needs:** phone permissions the app does not use were removed, and a test keeps them out.
- **Results only:** I use these devices every day, so this page names no models and does not say how the app connects to them. No code, logs, device details or conversations are published here.

## Progress

- **Glasses** (from 23 December): captions, translation, the voice assistant and the teleprompter were tried on them, and later AI answers in the middle of a conversation. Wearing them showed a fault: my own words pushed the hint off the lens. After the fix, compared with made-up sentences, 20 of my own 21 were recognised and none of 40 by somebody else was mistaken for mine.
- **Earphones** (from 25 December): the same app works without the glasses, for translation, questions to the AI and meeting notes. Taking one out was taken for three taps; the app now checks whether they are being worn before it opens anything.
- **Band** (from 26 December): at first it only passed on what the maker's app had fetched, which is not reverse engineering. So the app now speaks to the band itself. It was rehearsed from start to finish against a pretend band first, and the real one worked the first time.
- **Before joining the one app:** a pretend band sent 320,000 pieces of nonsense, and one of them did crash it. Now trouble with the band only disconnects it and connects it again, and the earphones carry on.
- **Health report** (29 December): the program works out every number, and the AI only puts them into words. The AI's first answer did not pass the check and was sent back; the second one did.

## An idea for later

Only an idea so far, nothing started: **giving old devices a second life**. Pick up a piece of second-hand hardware that still works, or take one that somebody would like to use again, and use AI to add one new feature they would really use, without changing the hardware. It is forward-deployed engineering on a very small scale: find out what the person needs, then build it with them. Only devices that are mine, or whose owner agrees.

## Status

Prototype, tested by one person on one pair of glasses, one pair of earphones and one band. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you are building something for smart glasses, earphones or bands too, I would love to compare notes: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 31 December 2026. An independent personal project, not affiliated with or endorsed by any device vendor.

© 2026 Hardware AI Reverse. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
