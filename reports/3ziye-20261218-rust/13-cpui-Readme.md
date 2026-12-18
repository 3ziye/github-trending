<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-dark.svg">
    <img src="docs/images/logo.svg" width="72" alt="CPUI">
  </picture>
  <h1>CPUI</h1>
  <p>Native desktop apps in Rust, rendered on the CPU.</p>
  <p>
    <a href="https://cpui.io">Website</a> ·
    <a href="https://cpui.io/guides/guide/">Documentation</a> ·
    <a href="https://cpui.io/components/">Components</a> ·
    <a href="README.zh-CN.md">简体中文</a>
  </p>
  <p>
    <a href="https://github.com/DEEIX-AI/cpui/actions/workflows/ci.yml"><img src="https://github.com/DEEIX-AI/cpui/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue.svg" alt="License"></a>
    <a href="Cargo.toml"><img src="https://img.shields.io/badge/rust-1.89%2B-orange.svg" alt="Rust 1.89+"></a>
  </p>
</div>

CPUI is a native UI framework for Rust desktop applications. It renders entirely on the CPU, requires no GPU, and an 800×600 window uses only 28 MB of memory.

<p>
  <img src="docs/images/gallery-light.png" width="49%" alt="The widget gallery in the light theme">
  <img src="docs/images/gallery-dark.png" width="49%" alt="The widget gallery in the dark theme">
</p>

> **CPUI 0.4** is the current release series. Support for each platform is listed under [Platforms](#platforms).

## Features

- **Native.** Applications compile to machine code, with no browser or script runtime. Windows, input methods, the clipboard, file dialogs and accessibility use the operating system's own interfaces.
- **Lightweight.** An idle 800×600 window uses 28 MB of memory. The `hello` example builds to a 3 MB executable and opens its window within 100 ms on macOS.
- **Fast.** An idle window draws nothing, and a change redraws only the affected region. A full 800×600 frame takes about 0.1 ms; scrolling a 100,000-row list takes about 0.2 ms per frame. See [Performance](https://cpui.io/guides/performance/).
- **Immediate mode.** The interface is a function of the application's state. Widgets return their results where they are called, so `if ui.button("Save").clicked()` is a complete click handler, and application data never needs to be synchronized with the interface.
- **Chained styling.** Layout and appearance are set with chained methods such as `.p(24).gap(12)`. A theme is a set of named colors and sizes, with light and dark variants and five gray scales.
- **40+ UI widgets**, including sortable tables with multiple selection, trees, virtual lists, searchable selects, date and color pickers, dialogs, sheets, menus and toasts.

## Quick start

```toml
[dependencies]
cpui = "0.4.0"
```

```rust
use cpui::{App, Options, Ui};

#[derive(Default)]
struct Counter {
    count: u32,
    name: String,
}

impl App for Counter {
    fn ui(&mut self, ui: &mut Ui<'_>) {
        ui.column().p(24).gap(12).children(|ui| {
            ui.heading(format_args!("Clicked {} times", self.count));
            if ui.button("Click").primary().clicked() {
                self.count += 1;
            }
            ui.text_input(&mut self.name).placeholder("Name");
            ui.progress((f64::from(self.count) / 10.0).min(1.0)).w(200);
        });
    }
}

fn main() -> Result<(), cpui::Error> {
    cpui::run(Options::default(), Counter::default())
}
```

[Getting started](https://cpui.io/guides/guide/) builds a first application step by step.

## Widgets

| Group | Widgets |
|---|---|
| Text and display | Text, Icon, Image, Avatar, Badge, Alert, Kbd, Skeleton, Spinner, Progress, Empty |
| Inputs and controls | Button, Toggle, Toggle Group, Checkbox, Radio, Switch, Slider, Range Slider, Color Picker, Number Input, Text Input, Textarea, Select, Combobox, Date Picker, Calendar, Tabs, Sidebar Item, Collapsible, Accordion |
| Forms | Field, Form |
| Data | List, Table, Tree |
| Popups and menus | Popover, Dialog, Sheet, Drawer, Alert Dialog, Dropdown Menu, Context Menu, Menu Bar, Toast, Tooltip |
| Layout | Row, Column, Flow, Grid, Stack, Available Width, Container, Card, Resizable, Scroll, Overlay, Separator, Spacer |
| Custom drawing | Canvas, Custom |

Each widget is shown live, with its code and options, at [cpui.io/components](https://cpui.io/components/). On the desktop, run the `catalog` example.

The built-in icons are browsable at [cpui.io/icons](https://cpui.io/icons/). They are also published on their own as [`cpui-icons`](crates/cpui-icons), a crate with no dependencies that provides each icon as geometry or SVG for use with any renderer.

## Documentation

The full documentation is published at [cpui.io](https://cpui.io).

Guides:

- [Getting started](https://cpui.io/guides/guide/)
- [Layout](https://cpui.io/guides/layout/)
- [Theming](https://cpui.io/guides/theming/)
- [Internationalization](https://cpui.io/guides/i18n/)
- [Custom widgets](https://cpui.io/guides/widgets/)
- [Packaging and distribution](https://cpui.io/guides/distribution/)

Project:

- [Design](https://cpui.