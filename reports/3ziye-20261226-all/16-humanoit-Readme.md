<h1 align="center">Humanoit</h1>

<p align="center">Shape, dress and animate 3D characters in your browser.</p>

[![A character’s eyes follow the cursor in Humanoit’s eye motion editor](docs/images/eye-motion.webp)][demo]

<div align="center">

**[▶ Watch the full demo (1:16)][demo]** · [Open the editor](https://humanoit.dev/)

[![Code license MIT](https://img.shields.io/badge/code-MIT-388160?style=flat-square)](LICENSE)
[![Editor built with Three.js](https://img.shields.io/badge/editor-Three.js-c47352?style=flat-square)](#your-first-character)
[![Desktop Chrome and Edge](https://img.shields.io/badge/desktop-Chrome_%C2%B7_Edge-496eaa?style=flat-square)](#run-locally)
[![Node.js 22.12 or newer](https://img.shields.io/badge/Node.js-22.12%2B-567846?style=flat-square)](#run-locally)
[![GLB and OBJ export](https://img.shields.io/badge/export-GLB_%C2%B7_OBJ-82609d?style=flat-square)](#save-and-export)

## Support Humanoit

<a href="https://github.com/azakhary"><img src="https://avatars.githubusercontent.com/u/2115888?v=4&amp;s=240" width="120" height="120" alt="Avetis Zakharyan"></a>

**Hi, I’m Avetis. I built Humanoit myself.**

If it helps you, you can buy me a coffee to help cover server and token costs.<br>
It would mean a lot to me!

### [☕ Buy me a coffee](https://humanoit.dev/donate)

[Run locally](#run-locally) · [简体中文](docs/zh-CN.md) · [First character](#your-first-character) · [Editor guide](docs/editor.md) · [Export](#save-and-export) · [Contribute](CONTRIBUTING.md)

</div>

[demo]: https://video.twimg.com/amplify_video/2133211746189922305/vid/avc1/1920x1080/_6E1hlqokYXMovEn.mp4

## Three creative workflows. One browser tab.

Think of the body and face controls in **MetaHuman Creator**, the strand grooming tools in **Ornatrix** and the pattern-based clothing design in **Marvelous Designer**. Humanoit brings these workflows together in one open-source 3D editor.

Sculpt a smile. Comb and trim individual locks of hair. Draw a 2D pattern, sew the panels together and simulate how the fabric drapes. Then change the character’s proportions and check the fit again without moving files between apps.

**One character. One project. One editor.**

<p align="center">
<a href="docs/images/iris.webp"><img src="docs/images/iris.webp" width="32%" alt="A blue-grey iris, individual lashes and reflections along the lower eyelid"></a>
<a href="docs/images/ribbon.webp"><img src="docs/images/ribbon.webp" width="21.6%" alt="A dark ribbon tied in a bow just above the knee"></a>
<a href="docs/images/stance.webp"><img src="docs/images/stance.webp" width="24%" alt="A relaxed stance with one foot turned slightly outward and soft shadows on the floor"></a>
<a href="docs/images/tiptoe.webp"><img src="docs/images/tiptoe.webp" width="17.2%" alt="Side view of a raised heel with the toes flexed against the floor"></a>
</p>

The local browser preview opens Petite in desktop Chrome or Edge without Companion. You choose where to save your projects. Native tools such as [cloth simulation](docs/companion.md#optional-models-and-solvers) still use Companion.

## Run locally

Use **Node.js 22.12 or newer**. This preview needs a private asset directory. From the repository root, run

```sh
npm ci
npm run setup:local
npm run dev
```

`npm run setup:local` asks where to save the character files, shows the publisher terms, downloads and checks the files after you agree, and sets `HUMANOIT_PREVIEW_HOME` in the ignored `.env.local` file. See [local setup](docs/local-setup.md).

Open [localhost:5848](http://localhost:5848/) and choose **New Project**. The browser downloads about 83 MB of character data on first use. Choose a Projects folder from **Open** or **Save As**.

[First launch and troubleshooting](docs/editor.md#first-launch) · [System requirements](docs/packages.md#what-a-new-computer-still-needs) · [What runs locally](docs/companion.md#what-runs-where)

## Your first character

Start a new **Petite** project. In **Body → Params**, pin **Height** and adjust another measurement. Press <kbd>F</kbd> to frame the body, then hold <kbd>Alt</kbd> and drag to orbit. Each image below opens at full size.

For a stylized character, choose **Explore Templates → Anime**. The [illustrated character guide](docs/editor.md#start-with-anime) covers applying the body and face separately, fitting a drawing set and changing the renderer.

<table>
<tr>
<td width="50%" valign="top">
<a href="docs/images/face.webp"><img src="docs/images/face.webp" alt="Face sculpting landmarks with the nose tip selected" width="100%"></a>
<br><b>01 · Sculpt the face</b>
<p>In <b>Face → Sculpt</b>, turn on <b>Markers</b>. Drag the nose tip, then hold <kbd>Shift</kbd> and drag to change its depth. Try <b>Expression → Smile</b> to check the result.</p>
</td>
<td width="50%" valign="top">
<a href="docs/images/hair.webp"><img src="docs/images/hair.webp" alt="Using the Tint brush to paint violet streaks into a blue bob" width="100%"></a>
<br><b>02 · Groom the hair</b>
<p>Choose <b>Shadow