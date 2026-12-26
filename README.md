# T1.3 · Hardware AI Reverse

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**One phone app of my own for several devices I use every day. AR glasses: captions and translation while someone talks, and when they ask something, an AI gives me a sentence I can say on the spot. Earphones: translation and the AI without the glasses. A smart band: notifications, a call when an AI has finished, and health records, without the maker's app.** **Prototype**: tried on the real glasses on 23 and 24 December 2026 with real earphones on 25 December and with a real band on 26 December. I do not use any of it daily yet.

| Device | What it does | How far it is |
|---|---|---|
| **AR glasses** | Live captions and translation, AI answers in a conversation, a voice assistant, a teleprompter, notifications, navigation | Used on the real glasses |
| **Earphones** | Another language is read to me in Chinese, and my Chinese in English; two taps, and the AI answers what was just said; three taps do one thing on the left and another on the right; battery of each side, finding them, sound presets; what Claude is doing on my computer, read out to me; meetings recorded, told apart by speaker and summed up | Used with the real earphones |
| **Smart band** | Heart rate, blood oxygen, stress, sleep and steps; notifications from the apps I pick; a call when Claude has finished or is waiting for me; a watch face with Claude's progress; the band's settings, alarms and menus changed from the phone; phone and band find each other; my own QR codes on the band for others to scan; it vibrates for a phone call and shows who it is | Used with the real band; the app speaks to it directly, no longer by way of the maker's app. Phone calls have only been tried on a simulated phone |
| **Smartwatch** | Nothing yet | Researched, then set aside |

| | |
|---|---|
| **Problem** | My glasses, earphones and band each come with the maker's own app, and I get what that app offers, nothing more. What I want most: when I am helping someone, what they say becomes text by itself and an AI's answer is there on the spot, to read or to hear, with no typing. The glasses' official app cannot do that. I use these devices every day, so they must not be broken. |
| **What I built** | One phone app; a tap on the picture switches to another device, each with its own pages and settings. Glasses: live captions and translation on the lens; when the other person asks something, an AI puts one English sentence I can say on the lens, with the meaning in Chinese and any steps on the phone. I can also ask it like a chat, by typing or sending photos, and it searches the web when it has to and names its sources. Each conversation is saved as a transcript and tidied up on request. Earphones: translation and answers are read out to me. Band: the app signs in by itself, reads the records, passes on notifications and changes settings, and the maker's app can stay off. Chinese interface, with an English option. |
| **Key choice** | No firmware flashing and no opening anything: the app only uses what the devices already offer. Several devices share one app, so recognition, translation and the AI are built once and a new device does not start from zero. The lens gets one sentence that can be said as it is, and anything longer stays on the phone, because there is no time to read in a conversation. I choose when the AI answers. |
| **Results** | Real glasses: a translation 0.6 to 1.6 seconds after a sentence ends (23 December); in a conversation, an AI answer 1.0 to 1.6 seconds after a press, with the captions carrying on; on the phone, about 3.5 seconds for a typed question and about 6.5 for a photo or a web search (24 December). Real earphones: Chinese about 4 seconds after a sentence ends on average (5.8 on the first try); an answer about 2 seconds after two taps; English 2.4 seconds after I finish a sentence in Chinese (25 December). Meeting notes: 2 minutes 15 seconds recorded, transcript and summary 12 seconds after stopping, two speakers told apart (26 December, tried once). Real band: my computer signed in with my own band's key, read the battery, made it vibrate with a line of text and fetched 1,803 minutes of its records with nothing missing; steps and heart rate match the official app. The same day this moved into the phone app, which connects to the band again by itself 10 to 21 seconds after an update (26 December). All 605 automated tests of the newest version pass. |
| **My part, AI's part** | AI (Claude Code) did the research, wrote the code and tests, and read the logs to find causes. I set the needs, the rules and the priorities, and tried each version on myself before it counted as working. |
| **What went wrong, and limits** | Not yet tried with a real person across a table, so how well it answers by itself, or tells my voice from the other person's, in a real conversation is unknown; telling voices apart has only been measured with computer-made voices. At first the AI's answers were too long and began by explaining the question; now it is one sentence. The glasses restarted twice during testing and recovered by themselves; both causes were fixed. Translation in the earphones now keeps a steady speed, but still pauses between sentences. The band's alarm did not ring at first: I picked 3:15 and it was stored as the early morning, because times were always picked on a 24-hour clock; now that follows the phone's setting, and the page says how long until it rings. Sleep on the band has not been checked over a whole night yet. Navigation only has driving icons so far. Recognition, translation and answers need the internet. |
| **Tools** | Android (Java) · cloud speech recognition · Claude · Claude Code · open-source projects listed at the end |

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-3/)

## The idea

Glasses, earphones and bands are usually locked to their makers' companion apps. This is a **DIY** project on the ones I actually use: a phone app that does what I need in real life, without putting the devices at risk. It began with one pair of AR glasses; earphones and a band came later, so on 25 December 2026 it was renamed from “AR Glasses AI Reverse” to “Hardware AI Reverse”.

## Guardrails

- **Keep the devices intact:** no firmware flashing, no factory reset, no physical teardown.
- **Ask first:** captions and translation pick up the other person's voice, so they are asked before it is switched on.
- **Only my own voice is known:** the app tells "me" from "the other person" and never works out who someone is. What it stores about my voice stays on the phone; nothing is stored about anyone else's.
- **Health data stays on the phone:** the band's records are kept only on this phone of mine; they are not uploaded, not backed up to a cloud drive and not sent to an AI, and tests watch over that.
- **On the band, only what can be changed back:** notifications, the time, settings, alarms and watch faces I pick myself; no system updates and no factory reset.
- **Only the permissions it needs:** phone permissions the app does not use were removed, and a test keeps them out.
- **Results only:** I use these devices every day, so this page names no models and does not say how the app connects to them. No code, logs, device details or conversations are published here.

## Progress

- **14 November 2026:** a first, read-only look at the glasses.
- **23 December 2026:** the app connected to the glasses for the first time; captions, translation, the voice assistant and the teleprompter were tried on them the same day.
- **24 December 2026:** the AI can answer in the middle of a conversation, by a press, by typing or with photos; transcripts can come with a recording and be backed up to my own cloud drive.
- **25 December 2026:** the same app also works with earphones and no glasses: it hears another language and reads me the Chinese; I say something in Chinese and it reads me the English to say; two taps, and the AI answers what was just said. I tried it many times in one day, and each time fixed what had gone wrong. Battery of each side, finding the earphones, sound presets and Claude's progress on my computer, read out to me, came the same day.
- **Evening of 25 December 2026:** the band's health page, calls and watch face were written, checked on a computer and put on my phone; they were not tried on the real band. One device had become several, so the project was renamed “Hardware AI Reverse”.
- **Just after midnight on 26 December 2026:** I noticed that the band part only passed on what the maker's app had fetched, which is not reverse engineering. So a program on my computer now speaks to the band itself. It was rehearsed from start to finish against a pretend band first, and the real one worked the first time.
- **Just after midnight on 26 December 2026, the earphones:** three taps now tell left from right: translation on the left, the conversation helper on the right. The earphones' home page became one picture, the two of them with arrows to four functions. I wore them for one round: both sides are recognised, and three taps turn things off. It also showed a fault: asked about the weather, it answered for another city, because nobody had told it where I am.
- **26 December 2026, during the day, the earphones:** the weather is no longer answered for another city; translation and conversations can be recorded, and all transcripts are in one place; meetings are recorded, told apart by speaker and summed up; the phone's notification shows the battery and connection of each device and what Claude is doing on my computer. When speech recognition gets a word wrong, the AI guesses from the sound what I meant.
- **26 December 2026, the band:** it was first built as a phone app of its own, so that it would not collide with the work on the earphones; nine versions in one day, each tried on the real band: health records, notifications, watch faces, settings, alarms, finding each other. In the evening it joined the one app: one tap moved the records and settings over from the old app without leaving the phone, and the earphones went on as before.
- **Found just before joining:** with several devices in one app, a crash in the band's part would stop the earphones too. I had a pretend band send 320,000 pieces of nonsense, and one of them did crash it. Now trouble with the band only disconnects the band and connects it again; broken on purpose, the app stays up.
- **Evening of 26 December 2026, the earphones:** taking one out, or opening and closing the case, was taken for three taps and opened the conversation helper by mistake. It took three versions to get right: the app now asks whether they are being worn before it opens anything. It closes by itself when nobody speaks in the first 15 seconds, and 2.6 seconds after both are back in the case. Taps no longer beep; opening and closing are one spoken word each.
- **Evening of 26 December 2026, the band:** its home page went from one long list to a picture that shows what each swipe brings up, and times are in the 12-hour style. A small program of my own on the band holds up QR codes, such as my website and my résumé; I scanned the résumé one and it works. At night it is easy to touch “find my phone”, so it now takes two taps to ring; on the real band one tap did ring once, and I am still looking into why.
- **Late on 26 December 2026, the band:** it shows stress now, read from the real band on the first try. What I measured by hand was left out at first: the band counts that kind of record differently from the others, and the program thought some were missing. The log showed it, it was fixed the same night, and every one of them came in after all; whatever is not taken in stays on the band, so nothing was lost. When the phone rings, the band vibrates and shows who it is, with no further permission on the phone; that still has to be tried with a real call.
- **Next:** the earphones rest for now. The band waits for a real phone call, and for a night of wearing it to check sleep and the breathing during it; then the glasses, which get what worked on the other two, and a real person across a table, to see how well the automatic answers and telling voices apart work.

## An idea for later

Only an idea so far, nothing started: **giving old devices a second life**. Pick up a piece of second-hand hardware that still works, or take one that somebody would like to use again, and use AI to add one new feature they would really use, without changing the hardware. It is forward-deployed engineering on a very small scale: find out what the person needs, then build it with them. Only devices that are mine, or whose owner agrees.

## Status

Prototype, tested by one person on one pair of glasses, one pair of earphones and one band. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you are building something for smart glasses, earphones or bands too, I would love to compare notes: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

**Open-source projects used:** a community client for smart glasses by Panny777 (MIT), earphone battery reading by hdzw1155 (MIT), a watch-face tool for bands by xianzai588 (MIT), a description of how the band talks by alogic0 (MIT; my code is my own), voice comparison from CyanBridge (Apache-2.0), the voice model from WeSpeaker (CC BY 4.0) and bleak (MIT), each under its own licence.

Last updated 26 December 2026. An independent personal project, not affiliated with or endorsed by any device vendor.

© 2026 Hardware AI Reverse. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
