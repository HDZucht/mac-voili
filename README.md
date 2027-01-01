---
title: Mac Voili
version: 0.1.31
description: Voice isolation and neural denoising, good for HAM Radio applications, macOS app for Apple silicon
license: free for private, non-commercial use (LICENSE.txt)
---

<p align="center"><img src="assets/voili-256.png" width="128" alt="Mac Voili"></p>

# Mac Voili

**Voice isolation and neural denoising - good for HAM Radio applications** · macOS app for Apple silicon

Powered by [Inworld Voice Isolator v1](https://github.com/inworld-ai/voice-isolator) from [Inworld AI](https://inworld.ai).

<p align="center"><img src="assets/mac-voili-0.1.31.png" width="520" alt="Mac Voili window"></p>

**Download:** [latest release](https://github.com/HDZucht/mac-voili/releases/latest) (DMG) · **Deutsch:** [ANLEITUNG.md](ANLEITUNG.md)

**Free for private, non-commercial use.** Sharing the unmodified app free of charge is welcome. No commercial use, no reverse engineering: see [LICENSE.txt](LICENSE.txt).

## Install

1. Open the DMG and drag "Mac Voili.app" onto "Applications".
2. First start: right-click the app → "Open" → "Open". The app is signed with its own identity and not notarised by Apple, so macOS asks once.
3. For system audio (browser, KiwiSDR, WebSDR, YouTube) install the virtual device BlackHole 2ch: `brew install blackhole-2ch` or [github.com/ExistentialAudio/BlackHole](https://github.com/ExistentialAudio/BlackHole).
4. In Mac Voili open "Devices" and choose "BlackHole 2ch" as input. System audio is routed to it and restored when you quit.
5. A receiver on an audio interface needs no BlackHole: choose the interface as input.

Requirements: Mac with Apple silicon (M1 or later), macOS 14 or later. On first start the app tunes itself to the GPU (about 20 seconds).

## What the program is for

Mac Voili pulls voices out of noisy audio, live, while you listen. It hooks into the Mac's system audio and runs every sound through a neural network that keeps only the human voice: the web browser with KiwiSDR or WebSDR, SDR programs such as SDR Oxide or SDR++, streams and recordings. Hiss, crackle, whistles, carriers, interference and adjacent stations are largely removed. A second network takes the noise out of music.

It is made for radio that is otherwise hard to listen to:

- **Shortwave broadcasts (AM)** with fading, static crashes and adjacent-channel interference
- **SSB** in amateur radio and in HF aviation and maritime communication, often at the edge of audibility
- **Distant stations through web SDR receivers** (KiwiSDR, WebSDR, UberSDR)
- **Receivers on an audio interface**, connected to the Mac by cable
- **Noisy recordings and streams** of any kind

The network is [Inworld Voice Isolator v1](https://github.com/inworld-ai/voice-isolator) by [Inworld AI](https://inworld.ai), open source under Apache-2.0 (weights on [Hugging Face](https://huggingface.co/inworld/voice-isolator), [announcement](https://inworld.ai/blog/introducing-voice-isolator)). Mac Voili re-implements it in Rust for the Mac's GPU. The music network follows [Moliner and Välimäki, 2022](https://github.com/eloimoliner/denoising-historical-recordings) (MIT), made for old gramophone recordings; the audio stays on the computer.

## Application area, e.g. SDR radio

![SDR Oxide receiving medium wave AM](assets/sdr-oxide-mw-am.png)

Medium wave AM in the evening: Lyca Radio 1458 kHz (London) in [SDR Oxide](https://github.com/dividebysandwich/sdroxide) with an SDRplay RSP1A, synchronous AM (SAM), surrounded by BBC Radio 4, Radio Nippon and other stations on adjacent channels. The receiver's audio goes through BlackHole into Mac Voili. Settings for this station (version 0.1.16, before the music network): Quality, bandwidth 12 kHz, Automatic, voice extraction 90 % for speech and 37 % for music, treble for music −30 dB, width 63 %, reverb 12 % at 600 ms.

The same works with any program that plays audio on the Mac: KiwiSDR, WebSDR and UberSDR in the browser, SDR++, SDRconnect, recordings and streams.

## The key trick: set speech and music differently

The isolator knows only voice and everything else. For speech that is exactly right: the noise disappears, the voice remains. For music, however, the isolator also removes the instruments, because they are not a voice. What remains is hollow singing and fragments.

Broadcast stations keep switching between news, presentation and music. Mac Voili therefore uses Apple's sound classification to detect what is playing and switches between **two strengths**:

| Control | Recommended | Effect |
|---|---|---|
| **Voice extraction for speech** | **95–100 %** | Full noise removal, only the voice remains |
| **Voice extraction for music** | **0–20 %** | Music stays complete, only a little isolator |
| **Treble for music** | **−6 to −18 dB** | Lowers the hiss during music without destroying the instruments |

This keeps a heavily disturbed station listenable throughout: during speech the isolator filters hard, during music the treble control takes over the noise reduction. With **Automatic** on, Mac Voili switches to the music setting after 3.5 s of music and back after 1.5 s of speech, with a smooth transition. With Automatic on, the highlighted field next to it (speech or music) shows which setting applies.

## Denoising music: the music network

The **music network** removes noise from everything that voice extraction leaves over, and keeps the instruments. Switch it **On** and leave it at **100 %**; set **voice extraction for music** to **0 %**.

- **Noise profile:** tune the receiver to a free frequency next to the station and press **Learn 3 s**. Learn again after changing the filter width. Without a profile Mac Voili uses a cautious estimate.
- **Treble for music** takes away what hiss remains. It acts after the networks, and only while music applies.
- The music network always runs in **Quality**, so choosing **Fast** turns it off. Switching it on also turns stereo on.
- Voice isolator and music network together need a fast Mac. Watch **Load (RTF)** at the bottom: above 0.8 dropouts are likely. Then reduce the bandwidth, or set voice extraction to 0 % or 100 %, so that only one network runs.

## Interference: blanker and hum filter

- **Noise blanker:** replaces short clicks of up to 3 ms, for example switching pulses. Higher values are more sensitive. Adds 53 ms of delay.
- **Hum filter:** removes mains hum and its harmonics up to 1 kHz. **Auto** finds 50 or 60 Hz by itself and has no effect without hum. It engages after about 3 s.

## Tuning: bypass

**Bypass** (key **B**) sends the input straight to the output, without the delay of the networks. Tune the receiver by ear, press B again, and the filtered sound is back at once. Only the volume applies in bypass.

## Recommended settings

### Extremely noisy SSB (amateur radio, aviation, maritime)

- Choose **Quality**. The offline model sees a stretch of audio before and after each syllable and therefore gets more out of weak signals.
- **Automatic off, speech by hand.** SSB carries no music, and heavy noise can mislead the sound classification.
- **Voice extraction for speech 100 %.**
- **Bandwidth 6 or 8 kHz.** SSB occupies about 3 kHz; above that there is only noise, and the network computes less.
- **Volume +10 to +20 dB.** The isolated voice is quieter than the noisy original; a soft limiter catches peaks.

### Shortwave broadcasts with news and music

- **Quality**, **Automatic on**.
- **Voice extraction for speech 95–100 %**, **for music 0–20 %**.
- **Music network on, 100 %**, if the Mac is fast enough.
- **Treble for music −6 dB** for light hiss, **−12 to −18 dB** for heavy hiss.
- **Bandwidth 8 or 12 kHz.**

### Good signals, tuning, conversations

- **Fast** (real-time model, delay about 0.35 s). For tuning to a station and for contacts where the delay gets in the way.
- Then switch to **Quality** for weak passages.
- With the music network on, use **Bypass** (key B) for tuning.

### More comfortable over long sessions

The isolated radio voice is mono, dry and narrow-band, which is tiring over time. Two controls give it space:

- **Stereo width about 30 %:** the voice spreads across the stereo image, each frequency in its own direction. In mono it stays unchanged.
- **Reverb 15–25 %, reverb time 300–500 ms:** a small room around the voice. Longer times up to 1000 ms sound like a hall.

## Notes

- **If the voice sounds choppy or metallic,** lower voice extraction to 85–90 %. A little of the original makes it more natural.
- **Delay:** "Quality" takes about 1–2 s depending on the Mac; auto latency picks the shortest setting without dropouts. "Fast" takes about 0.35 s.
- **Voili Server** (web version in the browser) has the same sound controls. There the control is called "Mix" and counts the share of the original: mix 5 % equals voice extraction 95 %. The music switch corresponds to "Automatic".

## License and sources

Mac Voili from version 0.1.29 on is free for private, non-commercial use; sharing the unmodified app free of charge is welcome; no reverse engineering ([LICENSE.txt](LICENSE.txt)). Version 0.1.17 stays under [Apache-2.0](LICENSE-Apache-2.0.txt). Third-party components keep their own licenses, see [NOTICE](NOTICE). Model: [Inworld Voice Isolator v1](https://github.com/inworld-ai/voice-isolator) by [Inworld AI](https://inworld.ai) (Apache-2.0; weights on [Hugging Face](https://huggingface.co/inworld/voice-isolator), [announcement](https://inworld.ai/blog/introducing-voice-isolator)), re-implemented in Rust with [Burn](https://github.com/tracel-ai/burn) on Metal. Music network after [Moliner and Välimäki, 2022](https://github.com/eloimoliner/denoising-historical-recordings) (MIT). The licenses of all bundled Rust crates are in `THIRD-PARTY-LICENSES.txt` inside the app (Contents/Resources). The browser version is [Voili Server](https://github.com/HDZucht/voili-server).

---

© 2026–2027 Hans-Dieter Zucht · Hans-Dieter Zucht (@HDZucht) and Argus (33feb1a0) (Claude Opus 5.6) — code suggestion with Claude Code
