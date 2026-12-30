<div align="center">

<img src="icon.svg" width="88" alt="Win10 Fluent 主题" />

# Win10 Fluent 主题

**为 DeepSeek Harness 带来 Windows 10 亚克力壁纸、Reveal 光效与 3D 实体按压手感。**

[![npm version](https://img.shields.io/npm/v/@shellraining/dsh-fluent-theme?style=flat-square&color=0078d4)](https://www.npmjs.com/package/@shellraining/dsh-fluent-theme)
[![DSH](https://img.shields.io/badge/DSH-0.2.2%2B-1f2328?style=flat-square)](https://github.com/omdsh-dev/dsh-fluent-theme)
[![License: MIT](https://img.shields.io/badge/License-MIT-2ea043?style=flat-square)](LICENSE)

[English](README.md) · **简体中文**

<br />

<img src="docs/assets/demo-showcase.webp" width="100%" alt="Win10 Fluent 主题完整效果演示" />

<sub>本地壁纸 · Reveal 追随光效 · 3D 按压倾斜 · 丝滑侧栏 · 实时磨砂调节 · 明暗双主题</sub>

</div>

---

## 一眼对比

<img src="docs/assets/compare-before-after.webp" width="100%" alt="默认 DSH 与 Win10 Fluent 主题前后对比" />

---

## 核心效果一览

### ✨ Reveal 光效 & 3D 实体按压
鼠标划过侧栏、按钮、代码块和行内代码胶囊时，柔和照亮边缘与表面；按下控件时随按压位置自然 3D 微倾，带来标志性的 Win10 交互手感。

<img src="docs/assets/demo-reveal.webp" width="100%" alt="Reveal 光效与 3D 方向性按压倾斜演示" />

### 🎨 本地壁纸 & 实时亚克力调教
选择任意本地 **PNG / JPEG / WebP** 图片（最大 20 MiB），实时拖动调节**模糊、遮罩、颗粒与填充方式**。图片仅保存在本机，不上传云端。

<img src="docs/assets/demo-acrylic.webp" width="100%" alt="设置面板中实时调节亚克力模糊与遮罩" />

### 🪟 丝滑侧栏、亚克力弹层与文本引用
侧栏收放丝滑且不反复重排正文；会话/工作区悬浮卡、右键菜单、更新面板与选中文本弹出的「引用文本」按钮一并焕新为 Win10 亚克力质感。

<img src="docs/assets/demo-motion.webp" width="100%" alt="侧栏丝滑开合、亚克力悬浮卡与文本引用气泡" />

---

## 明暗双色 · 随系统切换

自动跟随 DSH 的明暗主题、中英文界面与系统无障碍设置（减少动态效果、高对比度、减少透明度）。

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/hero-dark.webp" alt="深色模式亚克力壁纸效果" />
      <br /><sub><b>深色模式</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/hero-light.webp" alt="浅色模式亚克力壁纸效果" />
      <br /><sub><b>浅色模式</b></sub>
    </td>
  </tr>
</table>

<details>
<summary><b>查看设置面板实景</b></summary>
<br />
<img src="docs/assets/settings-dark.webp" width="100%" alt="Win10 Fluent 主题设置面板" />
</details>

---

## 快速安装

**Web 端（CLI）：**

```sh
dsh plugin --profile web add @shellraining/dsh-fluent-theme
```

**桌面端（Electron）：** 在应用内打开 **插件 → 添加插件**（或使用桌面端自带 CLI），搜索安装 `@shellraining/dsh-fluent-theme` 并启用即可。

> 支持 DSH `>=0.2.2-rc.1 <0.5.0`（已适配 DSH 0.4.0-rc.2），完美搭配 [Mermaid 图表](https://github.com/omdsh-dev/dsh-mermaid)、[行内代码复制](https://github.com/omdsh-dev/dsh-inline-code-copy) 与 [工作区文件夹](https://github.com/shellRaining/dsh-workspace-folders/tree/main/packages/client/ui-workspace/fork) 插件。

---

## 常用设置

前往 **设置 → Win10 Fluent 主题**：

| 选项 | 说明 |
| --- | --- |
| **壁纸与亚克力** | 选择本机 PNG / JPEG / WebP（≤ 20 MiB），自由调整填充、模糊、遮罩与颗粒，同源窗口自动同步。 |
| **Win10 风格** | 直角外观、半透明代码块、输入区亚克力底板、3D 按压倾斜与丝滑侧栏动效。 |
| **悬停与按压光效** | 独立开关鼠标追随的 Reveal 边缘/表面光与按压扩散光。开启时滚动中光效贴着边框移动，并像 Windows 10 一样关闭纵向弹性回弹。 |
| **隐藏变更文件悬浮预览** | 位于「偏好」下的独立开关（默认开启），关闭即可恢复宿主悬浮 diff 预览。 |

<details>
<summary><b>从旧包 <code>@shellraining/dsh-acrylic-wallpaper</code> 迁移？</b></summary>
<br />
备份 profile 配置后移除旧包，再安装 <code>@shellraining/dsh-fluent-theme</code>（请勿同时启用两者）。保持浏览器来源和站点数据不变，已有壁纸与设置会自动沿用，无需重新导入。
</details>

---

<div align="center">
<sub>
开发、兼容边界与发布维护文档请见 <a href="CONTRIBUTING.md">CONTRIBUTING.md</a>。
<br />
MIT 许可 © shellRaining · 独立社区插件，与 DeepSeek 或 Microsoft 无官方关联。
</sub>
</div>
