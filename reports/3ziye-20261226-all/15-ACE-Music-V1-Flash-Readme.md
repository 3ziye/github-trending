<p align="center"><img src="docs/images/flash-logo.jpg" alt="ACE Music v1 Flash" width="160"></p>
<h1 align="center">ACE Music V1 Flash</h1>
<h3 align="center">Loop Is All You Need for SOTA Music Generation</h3>
<p align="center">
    <a href="https://acemusic.ai"><img src="https://img.shields.io/badge/ACE%20Music-acemusic.ai-111111" alt="ACE Music"></a>
    <a href="https://huggingface.co/ACE-Music/ACE-Music-V1-Flash"><img src="https://img.shields.io/badge/Hugging%20Face-model-FFD21E?logo=huggingface&logoColor=black" alt="Hugging Face"></a>
    <a href="https://huggingface.co/spaces/ACE-Music/ACE-Music-V1-Flash"><img src="https://img.shields.io/badge/Hugging%20Face-Space-FFD21E?logo=huggingface&logoColor=black" alt="Hugging Face Space"></a>
    <a href="https://modelscope.cn/models/acemusic/ACE-Music-V1-Flash"><img src="https://img.shields.io/badge/ModelScope-model-624AFF?logo=modelscope&logoColor=white" alt="ModelScope"></a>
    <a href="https://acemusic.ai/acemusic-v1-flash/"><img src="https://img.shields.io/badge/Project-page-2EA44F" alt="Project page"></a>
    <a href="https://ace-music.github.io/ACE-Music-V1-Flash/"><img src="https://img.shields.io/badge/Docs-guide-EA580C" alt="Documentation"></a>
    <a href="https://discord.gg/PeWDxrkdj7"><img src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
</p>

English · [简体中文](docs/i18n/zh/README.md) · [日本語](docs/i18n/ja/README.md) · [한국어](docs/i18n/ko/README.md)

**ACE Music v1 Flash** is the edition of ACE Music v1 trained specifically for local inference; ACE Music v1 is ranked first on [AA](https://artificialanalysis.ai/music/leaderboard/vocals). Flash combines fast inference with the highest scores for song quality and prompt adherence among the open-weight models we compared on [WSB](https://huggingface.co/datasets/m-a-p/WildSongBench) and [ASB](docs/RESULTS.md#ace-song-bench-asb). It is built on [Qwen3.5 2B](https://huggingface.co/Qwen/Qwen3.5-2B-Base) modified into a [**looped transformer**](https://arxiv.org/abs/2610.23036), and it streams whole songs on your own machine faster than they play. Open source, free, local first. If you would rather not install anything, try it online at [acemusic.ai](https://acemusic.ai/acemusic-v1-flash/).

<p align="center">
  <a href="docs/MODELS.md"><b>Models</b></a> ·
  <a href="#install"><b>Install</b></a> ·
  <a href="#evaluation"><b>Evaluation</b></a> ·
  <a href="#architecture"><b>Architecture</b></a> ·
  <a href="#docs"><b>Docs</b></a>
</p>

<p align="center">
  <img src="docs/images/overview.png" alt="WildSongBench overall index against time to first audio for eleven systems: Flash is the fastest, and every system except Mureka 9 is both slower and lower" width="56%">
  <a href="https://artificialanalysis.ai/music/leaderboard/vocals"><img src="docs/images/aa-vocal-leaderboard.png" alt="Artificial Analysis vocal leaderboard, 3 December 2026: the hosted ACE Music v1 is first with Elo 1158" width="41%"></a>
</p>

<p align="center">
  <img src="docs/images/app-page.webp" alt="Write a description and lyrics, press Generate, listen while the song is still being made and see its score" width="100%">
</p>

<p align="center">
  <a href="docs/APP.md#the-studio"><img src="docs/images/studio-page.png" alt="The Studio: a song split into stems on one timeline, with the bass notes open in the piano roll" width="32%"></a>
  <a href="docs/APP.md#spin-new-songs-one-after-another"><img src="docs/images/spin.webp" alt="Spin: start from a disc, add City Pop and a saxophone, and the next song follows" width="32%"></a>
  <a href="docs/APP.md#music-videos"><img src="docs/images/music-video.webp" alt="Scenes from one music video, drawn from the song itself" width="32%"></a>
</p>

<p align="center">📖 More features and step-by-step guides: <a href="https://ace-music.github.io/ACE-Music-V1-Flash/"><b>documentation site</b></a></p>

<a id="models"></a>

The desktop app supports [audio models for songs, speech and sound effects](docs/MODELS.md) in one workspace.

### What Flash can do

- 🎤 **A whole song from one prompt.** Up to 10 minutes of 48 kHz stereo, sung in 30 languages or instrumental, from a description and optional lyrics.
- ⚡ **You hear it while it is written.** First audio after 4.4 s on an RTX 5090 and 10.7 s on an M5 Max; a 3 min 40 s song is finished in 55 s.
- 💻 **Your hardware is enough.** Apple silicon, NVIDIA, AMD, Vulkan or CPU, down to an 8 GB laptop GPU. Without one, make songs [online with an API key](docs/APP.md#songs-made-online).
- 🎼 **The score is yours to edit.** Flash can write melody and chords in ABC notation first, follow your changes, and cover a song you give it. Move the vocal by an octave or transpose the whole score for a different voice.
- 🎚️ **Stems, MIDI and new voices.** Split any song, yours or uploaded, into vocals, drums, bass and more with audio.cpp models. See the [Studio guide](docs/APP.md#the-studio).
- 📻 **Spin.** New songs one after anothe