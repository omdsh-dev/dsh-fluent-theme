<div align="center">

<img src="icon.png" width="88" alt="Win10 Fluent Theme" />

# Win10 Fluent Theme

**Windows 10 Acrylic wallpapers, Reveal lighting, and tactile 3D press motion for DeepSeek Harness.**

[![npm version](https://img.shields.io/npm/v/@shellraining/dsh-fluent-theme?style=flat-square&color=0078d4)](https://www.npmjs.com/package/@shellraining/dsh-fluent-theme)
[![DSH](https://img.shields.io/badge/DSH-0.2.2%2B-1f2328?style=flat-square)](https://github.com/omdsh-dev/dsh-fluent-theme)
[![License: MIT](https://img.shields.io/badge/License-MIT-2ea043?style=flat-square)](LICENSE)

**English** · [简体中文](README.zh-CN.md)

<br />

<img src="docs/assets/demo-showcase.webp" width="100%" alt="Win10 Fluent Theme full interactive showcase" />

<sub>Custom local wallpaper · Reveal lighting · 3D press feedback · Smooth sidebar · Live blur &amp; tint · Light &amp; dark themes</sub>

</div>

---

## Before & After

<img src="docs/assets/compare-before-after.webp" width="100%" alt="Default DSH compared with Win10 Fluent Theme" />

---

## Highlights in Motion

### ✨ Reveal Lighting & 3D Press Feedback
Move across buttons, sidebar rows, code blocks, and inline chips to light up borders and surfaces. Press anywhere for directional Win10 tilt and expanding press light.

<img src="docs/assets/demo-reveal.webp" width="100%" alt="Reveal lighting and 3D directional press feedback" />

### 🎨 Local Wallpapers & Live Acrylic Tuning
Pick any local **PNG, JPEG, or WebP** wallpaper (up to 20 MiB) and dial in **blur**, **tint**, **noise**, and **fit** in real time. Wallpapers stay strictly on your device.

<img src="docs/assets/demo-acrylic.webp" width="100%" alt="Live acrylic blur and tint tuning in settings" />

### 🪟 Smooth Sidebar, Acrylic Popups & Text Quotes
Sidebar open/close animations stay silky without reflowing long conversations. HoverCards, menus, update panels, and text-quote bubbles all share the crisp Win10 Acrylic look.

<img src="docs/assets/demo-motion.webp" width="100%" alt="Smooth sidebar animation, acrylic hover cards, and text quote controls" />

---

## Dark & Light Themes

Automatically adapts to your DSH color scheme, language (English / 简体中文), and system accessibility settings (reduced motion, high contrast, reduced transparency).

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/hero-dark.webp" alt="Dark mode with acrylic wallpaper" />
      <br /><sub><b>Dark Mode</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/hero-light.webp" alt="Light mode with acrylic wallpaper" />
      <br /><sub><b>Light Mode</b></sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Preview the Settings Panel</b></summary>
<br />
<img src="docs/assets/settings-dark.webp" width="100%" alt="Win10 Fluent Theme settings panel" />
</details>

---

## Install

**DSH Web (CLI):**

```sh
dsh plugin --profile web add @shellraining/dsh-fluent-theme
```

**DSH Desktop (Electron):** open **Plugins → Add Plugin** inside the app (or use its bundled Desktop CLI) and install `@shellraining/dsh-fluent-theme`.

> Requires DSH `>=0.2.2-rc.1 <0.5.0` (adapted to DSH 0.4.0-rc.1). Works seamlessly alongside [Mermaid Diagrams](https://github.com/omdsh-dev/dsh-mermaid), [Inline Code Copy](https://github.com/omdsh-dev/dsh-inline-code-copy), and [Workspace Folders](https://github.com/shellRaining/dsh-workspace-folders/tree/main/packages/client/ui-workspace/fork).

---

## Quick Settings Guide

Open **Settings → Win10 Fluent Theme**:

| Setting | What it does |
| --- | --- |
| **Wallpaper & Acrylic** | Choose a local PNG / JPEG / WebP (max 20 MiB), pick fit mode, and tune blur, tint, and noise. Stored locally and synced across same-origin windows. |
| **Win10 styling** | Sharp corners, translucent code blocks, acrylic composer backing, 3D press feedback, and smooth sidebar motion. |
| **Hover and press lighting** | Toggle pointer-tracking Reveal border/surface light and press glow. While it is on, lights stay on their borders as content scrolls, and vertical rubber-band overscroll is off, as on Windows 10. |
| **Hide changed-file hover previews** | Independent preference under **Preferences** (on by default). Turn off to restore DSH's diff HoverCards. |

<details>
<summary><b>Migrating from <code>@shellraining/dsh-acrylic-wallpaper</code>?</b></summary>
<br />
Back up your profile, remove <code>@shellraining/dsh-acrylic-wallpaper</code>, then install <code>@shellraining/dsh-fluent-theme</code> (never enable both together). Keep the same browser origin and site data—your existing wallpaper and settings carry over automatically.
</details>

---

<div align="center">
<sub>
For development, architecture notes, and release checks, see <a href="CONTRIBUTING.md">CONTRIBUTING.md</a>.
<br />
MIT License © shellRaining · Independent community plugin, not affiliated with DeepSeek or Microsoft.
</sub>
</div>
