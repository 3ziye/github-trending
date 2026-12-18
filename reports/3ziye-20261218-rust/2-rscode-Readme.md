<h1 align="center">
  <img src="port/assets/readme-banner.png" alt="RSCode — Visual Studio Code, rebuilt in Rust" width="100%">
</h1>

<p align="center">
  <a href="#download"><b>Download</b></a>
  &nbsp;·&nbsp;
  <a href="#benchmark">Benchmark</a>
  &nbsp;·&nbsp;
  <a href="#coverage">Coverage</a>
  &nbsp;·&nbsp;
  <a href="#translation">Translation</a>
  &nbsp;·&nbsp;
  <a href="#build">Build</a>
</p>

<p align="center">
  Use your VS Code settings, shortcuts and extensions on macOS, Linux and Windows.
</p>

## Benchmark

[Compare RSCode with VS Code and Zed in the latest release notes](https://github.com/rokartur/rscode/releases/latest).

![RSCode editing its own Rust source in the Dark Modern theme](port/assets/readme-editor.png)

## Coverage

<!-- coverage:start -->
![650 of 678 items done. 414 of the 442 parts of VS Code 1.151.0 the port covers match upstream 1:1.](port/assets/coverage.svg)

The [ledger](port/ledger.md) tracks 442 parts and 236 milestone tasks. A part matches VS Code 1:1 when upstream tests or a named check against VS Code pass. The count excludes 156 parts left out by design.

<details><summary>28 parts with open gaps · Area and milestone details</summary>

Each part counts once, even when several issues describe its gaps.

- `workbench/contrib/webview` · 8 gaps · [#595](https://github.com/rokartur/rscode/issues/595), [#444](https://github.com/rokartur/rscode/issues/444), [#414](https://github.com/rokartur/rscode/issues/414), [#402](https://github.com/rokartur/rscode/issues/402), [#864](https://github.com/rokartur/rscode/issues/864), [#366](https://github.com/rokartur/rscode/issues/366), [#14](https://github.com/rokartur/rscode/issues/14)
- `editor/browser` · 5 gaps · [#526](https://github.com/rokartur/rscode/issues/526), [#477](https://github.com/rokartur/rscode/issues/477), [#455](https://github.com/rokartur/rscode/issues/455), [#421](https://github.com/rokartur/rscode/issues/421), [#420](https://github.com/rokartur/rscode/issues/420)
- `workbench/contrib/scm` · 3 gaps
- `platform/files` · 2 gaps · [#631](https://github.com/rokartur/rscode/issues/631), [#301](https://github.com/rokartur/rscode/issues/301)
- `platform/globalKeybindings` · 2 gaps
- `workbench/contrib/codeEditor` · 2 gaps · [#370](https://github.com/rokartur/rscode/issues/370), [#326](https://github.com/rokartur/rscode/issues/326)
- `workbench/parts/editor` · 2 gaps · [#601](https://github.com/rokartur/rscode/issues/601), [#341](https://github.com/rokartur/rscode/issues/341)
- `workbench/parts/titlebar` · 2 gaps · [#282](https://github.com/rokartur/rscode/issues/282), [#564](https://github.com/rokartur/rscode/issues/564)
- `workbench/services/views` · 2 gaps · [#464](https://github.com/rokartur/rscode/issues/464), [#634](https://github.com/rokartur/rscode/issues/634)
- `extension/typescript-language-features` · 1 gap · [#422](https://github.com/rokartur/rscode/issues/422)
- `mainthread/MainThreadTextEditors` · 1 gap · [#601](https://github.com/rokartur/rscode/issues/601)
- `mainthread/MainThreadTreeViews` · 1 gap · [#241](https://github.com/rokartur/rscode/issues/241)
- `platform/dialogs` · 1 gap · [#394](https://github.com/rokartur/rscode/issues/394)
- `platform/environment` · 1 gap · [#352](https://github.com/rokartur/rscode/issues/352)
- `platform/launch` · 1 gap · [#161](https://github.com/rokartur/rscode/issues/161)
- `platform/markdown` · 1 gap · [#454](https://github.com/rokartur/rscode/issues/454)
- `platform/window` · 1 gap · [#393](https://github.com/rokartur/rscode/issues/393)
- `platform/workspaces` · 1 gap · [#368](https://github.com/rokartur/rscode/issues/368)
- `seam/bun-runtime` · 1 gap · [#226](https://github.com/rokartur/rscode/issues/226)
- `workbench/contrib/markers` · 1 gap · [#451](https://github.com/rokartur/rscode/issues/451)
- `workbench/contrib/terminal` · 1 gap · [#897](https://github.com/rokartur/rscode/issues/897)
- `workbench/contrib/testing` · 1 gap · [#466](https://github.com/rokartur/rscode/issues/466)
- `workbench/parts/views` · 1 gap · [#452](https://github.com/rokartur/rscode/issues/452)
- `workbench/services/contextmenu` · 1 gap · [#716](https://github.com/rokartur/rscode/issues/716)
- `workbench/services/history` · 1 gap · [#173](https://github.com/rokartur/rscode/issues/173)
- `workbench/services/storage` · 1 gap · [#240](https://github.com/rokartur/rscode/issues/240)
- `workbench/services/textfile` · 1 gap · [#719](https://github.com/rokartur/rscode/issues/719)
- `workbench/services/themes` · 1 gap · [#367](https://github.com/rokartur/rscode/issues/367)

**Parts by area**

- Built-in extensions: languages, themes, Git, Markdown, npm · 89 verified, 1 with gaps, 6 left out
- Workbench features: debug, Git, terminal, search, settings, extensions view · 67 verified, 6 with gaps, 34 left out
- Platform services: files, configuration, keybindings, windows, updates · 61 verified, 8 with gaps, 43 left out
- Workbench services: editors, views, layout, themes, storage · 61 verified, 6 wit