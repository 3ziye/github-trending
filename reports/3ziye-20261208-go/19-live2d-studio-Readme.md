# Live2D Studio

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

A desktop AI companion studio built with **Wails 3 + Go / Gin + Eino + React / TypeScript**, rewritten with reference to Open-LLM-VTuber.

[Features](#features) · [Quick start](#quick-start) · [Guide](#guide) · [Project structure](#project-structure) · [Configuration & data](#configuration-and-data) · [FAQ](#faq)

![Workbench](docs/screenshots/studio.png)

The current version implements a runnable core flow: Live2D display, character persona, context-aware streaming chat, agentcore ADK tool calls, voice input and speech, image input, session persistence, and a transparent desktop pet window. See the [implementation notes](docs/实现说明.md) for coverage of the original project's features, and the [product requirements](docs/项目需求.md) for the requirement document.

The workbench uses a dark three-column layout: characters and stage assets on the left, a grid canvas with live preview in the center, and chat, history, camera and live mode on the right. Character library and settings pages share the same compact cards, section navigation and purple selected states.

| Character library | Settings |
| --- | --- |
| ![Character library](docs/screenshots/characters.jpg) | ![Settings](docs/screenshots/settings.jpg) |

## Product website

[MIMIKU · Live2D creator commission platform](https://syhappy.top/)

[MIMIKU](https://syhappy.top/) is our product website and a commission marketplace for Live2D creation: browse character illustrations, Live2D models and visual design work, filter artists, riggers and visual designers by style, availability and budget, discuss quotes directly with creators and complete commissions. Live2D Studio previews, configures and drives models on your machine, while the website helps you find suitable creators and customization services.

## Table of contents

- [Features](#features)
  - [Coding mode](#coding-mode)
  - [Coding plugins](#coding-plugins)
- [Quick start](#quick-start)
  - [Download release](#download-release)
  - [Build from source](#build-from-source)
  - [Development and testing](#development-and-testing)
- [Guide](#guide)
  - [Douyin live mode](#douyin-live-mode)
  - [Local Ollama models](#local-ollama-models)
  - [Character memory and tools](#character-memory-and-tools)
  - [Stage management](#stage-management)
  - [Canvas titles and counters](#canvas-titles-and-counters)
  - [Watch together and screenshots](#watch-together-and-screenshots)
  - [Local TTS](#local-tts)
- [Project structure](#project-structure)
- [Configuration and data](#configuration-and-data)
- [Docker (browser version, optional)](#docker-browser-version-optional)
- [API and tests](#api-and-tests)
- [FAQ](#faq)
- [Third-party resources](#third-party-resources)

## Features

| Feature | Current behavior |
| --- | --- |
| Live2D stage | Built-in Mao / Shizuku; mouse tracking, camera motion tracking, click actions, expressions, zoom and background switching |
| Stage settings | The left asset panel has five categories—character, background, effects, widgets and templates; the right panel switches between chat, history, camera and live mode. Conversation and stage state are preserved while switching |
| Canvas ratio and templates | Adaptive plus fixed ratios 9:16, 16:9, 1:1, 4:3, 3:4, 21:9; hide surrounding buttons; save and restore local stage templates |
| Free canvas widgets | Insert titles and HTML / CSS widgets, drag, resize, layer, show/hide and lock; one widget can bind multiple shared counters |
| Counter data | Manual increment/decrement, custom step, auto accumulation, pause, reset; counters and layout saved on the current device |
| Background assets | Import, apply and delete local images / GIF / MP4 / WebM / HTML; background dimming, image and video fit, video mute/loop and pause |
| Overlay effects | Sakura, starlight, fireflies, glow, snow—combinable with adjustable intensity; custom image / video overlays with blend modes |
| Character management | Import Cubism models via ZIP / folder; character config, voice, motion naming and memory; model workbench for persona, voice, motions and expressions, memory and stage |
| Text chat | OpenAI Chat Completions compatible API, SSE streaming, Markdown, stop generation |
| Coding mode | Pi coding session, read-only planning, project file editing, Git changes |
| Local Ollama | Auto-detects installed models, search by name, one-click select, shows parameter size / quantization / file size; used for connection test and streaming chat after saving |
| Agent | Optional agentcore ADK tool loop: time lookup by timezone, character expressions, arithmetic, character memory search / save, and updating the current character's name, introduction and persona. Tool execution status is saved with replies |
| Character memory | Add, edit and delete preferences and facts per character; new sessions can reference them |
| Session history | Gorm + pure-Go SQLite; auto titles, rename, search, refresh 