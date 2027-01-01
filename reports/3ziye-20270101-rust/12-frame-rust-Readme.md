<p align="center">
  <a href="https://github.com/aliumutidiz/frame-rust/releases/latest"><img src="docs/assets/hero.webp" alt="Six desktops, one after another: an enchanted forest with glass widgets, a cafe at night with a nixie clock, a field of red flowers with paper scenes, a cable car over city lights, a blue night with thin white lines, and a cat at a window" width="100%" /></a>
</p>

<h1 align="center">frame-rust</h1>

<p align="center">
  Live wallpapers and desktop widgets for Windows, written in Rust.<br />
  It plays the Wallpaper Engine scenes you already have. Free and open source.
</p>

<p align="center">
  <a href="https://github.com/aliumutidiz/frame-rust/releases/latest"><img src="docs/assets/button-windows.svg" alt="Download for Windows" height="46" /></a>
  &nbsp;
  <a href="#linux-experimental"><img src="docs/assets/button-linux.svg" alt="Get it for Linux, experimental" height="46" /></a>
</p>

<p align="center">
  <a href="https://github.com/aliumutidiz/frame-rust/releases/latest"><img src="https://img.shields.io/github/v/release/aliumutidiz/frame-rust?style=flat&amp;logo=github&amp;logoColor=ffffff&amp;label=release&amp;labelColor=20242b&amp;color=c84b14" alt="Latest release" height="26" /></a>&nbsp;
  <a href="https://github.com/aliumutidiz/frame-rust/releases"><img src="https://img.shields.io/github/downloads/aliumutidiz/frame-rust/total?style=flat&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmZmZmIiBzdHJva2Utd2lkdGg9IjIuNCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgM3YxMm0wIDBsLTUtNW01IDVsNS01TTQgMjBoMTYiLz48L3N2Zz4%3D&amp;label=downloads&amp;labelColor=20242b&amp;color=15803d" alt="Total downloads" height="26" /></a>&nbsp;
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--only-1d4ed8?style=flat&amp;logo=opensourceinitiative&amp;logoColor=ffffff&amp;labelColor=20242b" alt="License: GPL-3.0-only" height="26" /></a>&nbsp;
  <a href="https://rustyard.store/apps/frame-rust/"><img src="https://rustyard.store/badge.svg" alt="Listed on Rustyard" height="26" /></a>
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/426431?utm_source=trendshift-badge&amp;utm_medium=badge&amp;utm_campaign=badge-trendshift-426431" target="_blank" rel="noopener noreferrer">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://trendshift.io/api/badge/trendshift/repositories/426431/daily?language=Rust&amp;theme=dark" />
      <img src="https://trendshift.io/api/badge/trendshift/repositories/426431/daily?language=Rust" alt="frame-rust on Trendshift: Rust repository of the day" width="250" height="55" />
    </picture>
  </a>
</p>

Everything in the picture above was drawn by frame-rust: the scenes, the rain on the cafe window, and the widgets on top. The glass clock blurs the forest that is really behind it.

## Your wallpapers

If you use Wallpaper Engine, your Steam subscriptions are already in the library when you open the app. Scenes keep their particles, puppets, 3D models, scripts and sound. If you don't, videos, pictures, web pages, Live2D models and even whole programs work without it, and Discover finds free ones on Wallhaven, NASA, Wikimedia Commons and MotionBGs.

<p align="center">
  <img src="docs/assets/library.webp" alt="The library, with a wallpaper picked and its settings beside it" width="100%" />
</p>

You can try a wallpaper on the real desktop before keeping it; after a minute it goes back by itself. Each monitor can have its own, or one can stretch across all of them. Playlists change them on a timer or by the time of day, and OLED care moves on to the next one before any has been up too long. While music plays, the wallpaper can become the record that is spinning.

Want to keep your favourite scene behind the song? In **Music → Appearance → Background**, pick a Wallpaper Engine scene from your library. The scene stays silent while the album cover, track details and visualizer appear over it. [How to use scenes in Music](docs/music/README.md).

## Your desktop

There are 119 widgets: clocks, weather, music players, calendars and system meters. They are drawn after real things, so a pilot's watch, a till receipt and a neon sign can hang on the same wall.

<p align="center">
  <img src="docs/assets/widgets.webp" alt="Seventeen of the widgets on a desert at night: a pilot's watch, a turntable, a nixie clock, a tear-off calendar, an enamel street sign, a cassette, a floating pixel island, a receipt and more" width="100%" />
</p>

Move them around on a picture of your desktop, change their colours and typefaces, or write one yourself: a widget is a folder with [one JSON file](docs/widgets/FORMAT.md), and saving it updates the desktop. Widgets are on Windows only for now.

## And then it gets out of the way

A wallpaper should not cost you a game or an hour of battery. It pauses 