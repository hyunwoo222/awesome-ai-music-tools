# Awesome AI Music Tools 🎵

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, workflow-oriented directory of **AI music generators, audio utilities, mastering tools, lyric video makers, music visualizers, and open-source models** for independent musicians, Suno/Udio creators, and audio builders.

> **Why this list?** Most lists only link to generators. Finishing and releasing an AI-assisted song actually takes **4 stages**: *Generate → Download/Stems → Loudness Check & Master → Video & Release*. Tools below are organized in that exact production order.

---

## Table of Contents

- [Quick Workflow Comparison](#quick-workflow-comparison)
- [1. AI Music & Song Generators](#1-ai-music--song-generators)
- [2. Stem Separation, Conversion & Download Utilities](#2-stem-separation-conversion--download-utilities)
- [3. Loudness Metering, Mixing & AI Mastering](#3-loudness-metering-mixing--ai-mastering)
- [4. Lyric Video Makers & Music Visualizers](#4-lyric-video-makers--music-visualizers)
- [5. Release Marketing & Short-Form Video Tools](#5-release-marketing--short-form-video-tools)
- [6. Personalized Song Gift Platforms](#6-personalized-song-gift-platforms)
- [7. Open-Source Models & Research Frameworks](#7-open-source-models--research-frameworks)
- [Streaming Loudness (LUFS) Quick Reference](#streaming-loudness-lufs-quick-reference)
- [FAQ](#faq)
- [Contributing](#contributing)

---

## Quick Workflow Comparison

| Stage | Typical Bottleneck | Free / Browser-First Options | Full-Featured / Paid Options |
|---|---|---|---|
| **1. Generate** | Turning lyrics or prompts into full tracks | Suno (free tier), Udio (free tier), Riffusion, MusicGen (local) | Suno Pro/Premier, Udio Standard/Pro, Mureka |
| **2. Stems & Files** | Extracting stems or keeping local MP3 + cover + lyrics | Demucs (OSS), UVR5 (OSS), FFmpeg, [Suno Downloader](https://getsongmp3.com/) | Moises, LALAL.AI, RipX DAW |
| **3. Loudness & Master** | Raw AI exports sound quiet (~-18 LUFS) on TikTok/Spotify | [AI Track Master](https://aitrackmaster.com/) (free, local), Youlean Loudness Meter, BandLab Mastering | LANDR, eMastered, iZotope Ozone, CloudBounce |
| **4. Video & Visuals** | Static cover art gets scrolled past on Shorts/Reels/TikTok | CapCut, [MP3 Visualizer](https://mp3visualizer.com/) (free 30s), [LyricMV](https://lyricmv.com/) (free 30s preview) | LyricMV (from $9.90), Rotor Videos, Specterr, Vizzy |
| **5. Release & Promo** | Preparing multi-aspect covers, hooks, and captions | Canva (free), [Song Launch Pack](https://songlaunchpack.com/) (free preview) | Canva Pro, DistroKid HyperFollow, Feature.fm |

---

## 1. AI Music & Song Generators

- [Suno](https://suno.com/) - Full-song AI music generator with vocals, lyrics, and multi-genre production from text prompts.
- [Udio](https://www.udio.com/) - High-fidelity AI music creation platform known for rich instrumentation and inpainting controls.
- [Mureka](https://www.mureka.ai/) - Commercial AI song generator with vocal reference and melody-guided composition.
- [Riffusion](https://www.riffusion.com/) - Real-time diffusion-based music generation platform with interactive prompt remixing.
- [AIVA](https://www.aiva.ai/) - AI composer focused on cinematic, orchestral, and soundtrack MIDI/audio generation.
- [Soundraw](https://soundraw.io/) - Royalty-free AI beat and background music generator with section-level energy controls.
- [Boomy](https://boomy.com/) - Fast generative music creator with built-in streaming distribution workflow.
- [Loudly](https://www.loudly.com/) - AI music generator and royalty-free loop catalog for video creators.
- [Beatoven.ai](https://www.beatoven.ai/) - Mood-based AI background music tailored for podcasts and YouTube videos.
- [Mubert](https://mubert.com/) - Generative music engine and API for real-time adaptive soundtracks.
- [ElevenLabs Music](https://elevenlabs.io/) - Generative audio and vocal synthesis suite from ElevenLabs.
- [Stable Audio](https://stableaudio.com/) - Stability AI's text-to-audio and music generation model with variable-length exports.
- [MartLLM](https://martllm.com/docs/mcp) - Hosted API and MCP server giving agents ACE-Step and Seed Audio song, audio and voice-clone models alongside 340+ image, video and text models; every call is quoted before it runs and can be capped, links expire so files must be downloaded. Paid, prepaid from $5, no free tier.

---

## 2. Stem Separation, Conversion & Download Utilities

- [Demucs](https://github.com/facebookresearch/demucs) - Open-source Meta Research model for high-quality 4-stem and 6-stem separation (vocals, drums, bass, other).
- [Ultimate Vocal Remover (UVR5)](https://github.com/Anjok07/ultimatevocalremovergui) - Free desktop GUI wrapping multiple state-of-the-art vocal and stem separation models.
- [Moises](https://moises.ai/) - Popular AI stem splitter, chord detector, and pitch/tempo changer for musicians.
- [LALAL.AI](https://www.lalal.ai/) - Web-based stem separation and voice cleaner supporting 10+ instrument stems.
- [FFmpeg](https://ffmpeg.org/) - Industry-standard open-source CLI for audio/video transcoding, normalization, and muxing.
- [Audacity](https://www.audacityteam.org/) - Free, open-source cross-platform audio editor with OpenVINO AI plugin support.
- [Suno Downloader](https://getsongmp3.com/) - Independent browser-based utility (not affiliated with Suno) to save public Suno tracks as 192 kbps MP3 with cover art (JPEG) and lyrics (TXT); free, no signup, local browser conversion.

---

## 3. Loudness Metering, Mixing & AI Mastering

- [AI Track Master](https://aitrackmaster.com/) - 100% free browser-based loudness normalization, peak limiting (batch up to 30 tracks), and 20+ local audio utilities ([LUFS checker](https://aitrackmaster.com/lufs-checker), [BPM detector](https://aitrackmaster.com/bpm-detector), [key finder](https://aitrackmaster.com/key-finder), audio converter) built for Suno and Udio exports. Files never leave your browser; no signup or watermark.
- [Youlean Loudness Meter](https://youlean.co/youlean-loudness-meter/) - Widely used free VST/AU/AAX loudness meter for measuring integrated LUFS and true peak in DAWs.
- [BandLab Mastering](https://www.bandlab.com/mastering) - Free online automated mastering presets integrated with BandLab's web studio.
- [LANDR](https://www.landr.com/) - Commercial AI mastering platform with reference-track matching, plugins, and distribution.
- [eMastered](https://emastered.com/) - Paid automated mastering service with customizable EQ, compression, and loudness intensity controls.
- [iZotope Ozone](https://www.izotope.com/en/products/ozone.html) - Professional DAW mastering suite with AI Master Assistant and dynamic EQ.
- [TDR Nova](https://www.tokyodawn.net/tdr-nova/) - Free parallel dynamic equalizer plugin often recommended for taming 3–6 kHz harshness in AI vocals.
- [CloudBounce](https://www.cloudbounce.com/) - Automated online mastering tool geared toward electronic and indie releases.
- [Matchering](https://github.com/sergree/matchering) - Open-source Python library for reference-based automated audio mastering.

---

## 4. Lyric Video Makers & Music Visualizers

- [LyricMV](https://lyricmv.com/) - AI lyric video maker powered by OpenAI Whisper (99+ languages) with word-level timestamp sync, built-in timeline editor, and vertical 9:16 1080p HD templates for TikTok, Reels, and Shorts. Free 30s preview; watermark-free full renders from $9.90 with 100% commercial rights.
- [MP3 Visualizer](https://mp3visualizer.com/) - Browser-based beat-reactive audio visualizer with 16 visual styles and 16:9, 9:16, and 1:1 MP4 exports up to 4K (local audio reading; free 30s 720p clip, $5/song or $12/mo).
- [Rotor Videos](https://rotorvideos.com/) - Automated music and lyric video generator with licensed stock clips and tempo-matched cuts.
- [Specterr](https://specterr.com/) - Cloud audio visualizer creator for YouTube waveforms, spectrum bars, and promo clips.
- [Vizzy](https://vizzy.io/) - Free-tier web music video editor with audio-reactive visualizers and lyric animations.
- [CapCut](https://www.capcut.com/) - Popular video editor with fast auto-captions and vertical social templates.
- [Videobolt](https://videobolt.net/) - Template marketplace for audio-reactive music visualizers and intro animations.
- [Neural Frames](https://www.neuralframes.com/) - Audio-reactive generative AI video synthesizer synced to stems and beats.
- [Kaiber](https://kaiber.ai/) - AI video transformation and audio-reactive animation platform for musicians.
- [HookSence](https://hooksence.com/) - AI short-form music video clip generator turning a 15-second song hook into animated typography around an AI singer for 9:16 feeds (free 8s clip; $15 for 3 clips).

---

## 5. Release Marketing & Short-Form Video Tools

- [Song Launch Pack](https://songlaunchpack.com/) - Early-access release toolkit turning one finished song into 3 vertical promo clips, 1:1 / 4:5 / 9:16 cover artwork, platform captions, and a 7-day posting plan (free preview; $5.99/song).
- [Text Song Video](https://textsongvideo.com/) - Turns real text conversations (up to 2,000 characters) into an AI song plus a synced 9:16 chat-bubble video (30 free credits on signup).
- [Canva](https://www.canva.com/) - Design suite widely used for Spotify Canvas loops, cover art, and promo graphics.
- [SubmitHub](https://www.submithub.com/) - Marketplace connecting independent artists with playlist curators, blogs, and TikTok creators.
- [Feature.fm](https://www.feature.fm/) - Smart pre-save links and music marketing analytics for release campaigns.
- [Hypeddit](https://hypeddit.com/) - Fan-gate smart links and ad automation built for independent musicians.

---

## 6. Personalized Song Gift Platforms

- [Songfinch](https://www.songfinch.com/) - Human-recorded custom songs by independent songwriters (~$199+, 4–7 day delivery).
- [Songlorious](https://www.songlorious.com/) - Custom songs written and recorded by human artists with customizable genre and turnaround tiers.
- [Personalized Song Gift](https://personalizedsonggift.org/) - Instant custom song & 9:16 vertical video gift generator from someone's name, relationship, and 2–3 real memories (free full preview with no card; one-time unlock from $9.99, no subscription).

---

## 7. Open-Source Models & Research Frameworks

- [AudioCraft / MusicGen](https://github.com/facebookresearch/audiocraft) - Meta's open-source PyTorch library for controllable text-to-music and audio generation.
- [YuE](https://github.com/multimodal-art-projection/YuE) - Open full-song generation foundation model supporting lyrics and multi-minute vocal tracks.
- [ACE-Step](https://github.com/ace-step/ACE-Step) - Fast open-source music generation foundation model with strong lyric alignment.
- [Bark](https://github.com/suno-ai/bark) - Suno's open-source transformer-based text-to-audio model capable of speech, music, and sound effects.
- [AudioLDM 2](https://github.com/haoheliu/AudioLDM2) - Open latent diffusion framework for speech, sound effects, and music generation.
- [Basic Pitch](https://github.com/spotify/basic-pitch) - Spotify's lightweight open-source audio-to-MIDI converter.
- [Whisper](https://github.com/openai/whisper) - OpenAI's open-source speech recognition model widely used for multilingual lyric transcription and timestamping.

---

## Streaming Loudness (LUFS) Quick Reference

Why do freshly exported AI songs often sound quiet on social feeds? Raw AI exports frequently land around **-16 to -18 LUFS**, while streaming and short-form platforms normalize playback higher:

| Platform | Normalization Target | Recommended True Peak Ceiling |
|---|---|---|
| **Spotify** | -14 LUFS (integrated) | -1.0 dBTP (or -2.0 dBTP for louder masters) |
| **YouTube / YouTube Shorts** | -14 LUFS | -1.0 dBTP |
| **Apple Music** | -16 LUFS (Sound Check) | -1.0 dBTP |
| **TikTok / Instagram Reels** | ~-14 LUFS effective playback | -1.0 dBTP (avoid brickwall clipping) |

---

## FAQ

**How do I fix a quiet Suno or Udio track without installing a DAW?**
Measure integrated loudness first with a browser LUFS checker (such as [AI Track Master's LUFS Checker](https://aitrackmaster.com/lufs-checker)) or Youlean in a DAW, then apply clean loudness normalization and peak limiting locally in the browser via [AI Track Master](https://aitrackmaster.com/master) or BandLab Mastering.

**What is the fastest way to turn an AI song into a 9:16 video for TikTok or Shorts?**
For vocal tracks, word-synced vertical lyric videos consistently hold viewers longer than static cover art—tools like [LyricMV](https://lyricmv.com/lyric-video) (Whisper auto-sync + timeline editor) or CapCut work well. For instrumentals, beat-reactive visualizers like [MP3 Visualizer](https://mp3visualizer.com/music-visualizer-free) or Specterr are fastest.

**Are AI-generated songs eligible for commercial music videos?**
Commercial rights depend on your music generator's subscription tier (e.g., paid Suno/Udio plans typically grant commercial rights, whereas free tiers generally do not). Always check your generator's current terms before monetizing.

---

## Contributing

Contributions are welcome! To add a real, working AI music or audio production tool:
1. Fork this repository and add one concise, factual line (no marketing hype; include free/paid tier accurately).
2. Place it in the matching production-stage section.
3. Open a Pull Request—active submissions are reviewed weekly.

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
