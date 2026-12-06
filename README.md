# 眠声 · 助眠白噪音

> 六种温柔声波，伴你沉入深眠。

**眠声** 是一个极简、无广告、完全离线的助眠白噪音网页应用。它基于低频节律与双音拍频（binaural beats）原理，为你提供 6 种经过设计的助眠声波，配合睡眠定时，帮助放松、专注与入睡。

打开网页、选一种声音、设定时间，然后闭上眼睛——就这样简单。

> 🌙 **在线体验**：[https://thanchris.github.io/sleep-soundscape/](https://thanchris.github.io/sleep-soundscape/)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Platform: Web](https://img.shields.io/badge/platform-Web%20%7C%20PWA-orange.svg)](#)
[![No dependencies](https://img.shields.io/badge/dependencies-none-green.svg)](#)

---

## ✨ 特性

- 🎧 **6 种助眠声波** —— 双频脉动、深海之息、雨夜低鸣、蜂巢嗡鸣、星海漂浮、大地脉动，覆盖 4–16 Hz 的 θ / δ 脑波节律区间。
- ⏱️ **睡眠定时** —— 15 分钟 / 30 分钟 / 1 小时 / 2 小时 / 不限时，到点自动停止，并显示「定时结束 · 晚安」。
- 🔀 **平滑切换** —— 切换声音时淡出淡入，不会有突兀的爆音。
- 🌙 **前后台自适应** —— 切到后台自动静音、回到前台平滑淡入，避免打扰。
- 📱 **PWA 支持** —— 可「添加到主屏幕」像原生 App 一样全屏使用，支持锁屏 / 通知栏媒体控制（Media Session API）。
- 🔒 **隐私优先** —— 纯前端实现，无账号、无追踪、无网络请求；声音由浏览器实时合成，断网也能用。
- 🪶 **零依赖 · 超轻量** —— 整个应用约 20 KB，无需音频文件、无需构建、无需服务器。

---

## 🚀 快速开始

### 在线使用

直接打开 [https://thanchris.github.io/sleep-soundscape/](https://thanchris.github.io/sleep-soundscape/)，无需安装。手机上可用浏览器的「添加到主屏幕」把它变成全屏应用。

### 方式一：下载本地用

下载 [`index.html`](./index.html)，双击在浏览器中打开即可使用。声音由浏览器实时合成，无需联网、无需下载音频。

### 方式二：本地预览

```bash
git clone https://github.com/Thanchris/sleep-soundscape.git
cd sleep-soundscape
python3 -m http.server 8000
```

然后访问 <http://localhost:8000>。

### 方式三：部署到自己的网站

把仓库里的文件整体丢到任意静态托管（GitHub Pages、Netlify、Vercel、对象存储等）即可。

以 GitHub Pages 为例：仓库 → **Settings** → **Pages** → Source 选择 `main` 分支 → 保存。稍等片刻即可在线访问。

---

## 🎵 六种声音

| 声音 | 频率 / 节律 | 设计意图 |
| --- | --- | --- |
| 双频脉动 | 626 / 674 Hz · 16 Hz 脉动 | 经典双音拍频，帮助进入专注与放松状态 |
| 深海之息 | 180 / 213 Hz · 6 Hz 呼吸 | 缓慢起伏，模拟深呼吸节奏 |
| 雨夜低鸣 | 320 / 360 Hz · 8 Hz θ 波 | 雨夜般的包裹感，适合入睡 |
| 蜂巢嗡鸣 | 220–330 Hz · 10 Hz 谐波 | 稳定的谐波层，掩盖环境噪音 |
| 星海漂浮 | 440 / 494 Hz · 12 Hz | 明亮而柔和，适合放松与冥想 |
| 大地脉动 | 110 / 138 Hz · 4 Hz δ 波 | 深沉低频，贴近深睡节律 |

### 为什么会有效？

这些声音遵循相同的声学原理：**稳定的低频节律**（4–16 Hz，接近 θ / δ 脑波）配合**双音拍频**，引导大脑从清醒的 β 波过渡到放松的 α 波与入睡的 θ 波；**柔和的中低频音色**（110–674 Hz）像摇篮曲般包裹感官，掩盖环境中的突发噪音；**平稳无突峰的振幅**不会触发惊觉反射，让神经系统慢慢放下戒备。

> 💡 建议配合定时功能使用，避免整夜播放影响深睡周期。

> ⚠️ 本应用用于放松与助眠辅助，不替代任何医疗诊断或治疗。

---

## 🛠️ 技术实现

- **单文件应用**：HTML / CSS / 原生 JavaScript，无框架、无依赖、无构建步骤。
- **实时合成**：6 种声音由 Web Audio API 振荡器实时生成（左右声道双音拍频 + LFO 节律调制），切换时淡出淡入无爆音；无需加载任何音频文件，页面仅约 20 KB。
- **PWA**：`manifest.webmanifest` + SVG 图标，支持「添加到主屏幕」独立窗口与系统媒体控制。
- **响应式设计**：手机 2 列、桌面 3 列的自适应卡片布局，深色主题。

### 文件结构

```
.
├── index.html            # 完整应用（音频实时合成，约 20 KB）
├── manifest.webmanifest  # PWA 配置
├── icon.svg              # 矢量图标
├── LICENSE               # MIT 许可证
└── README.md             # 本文档
```

---

## 🤝 贡献

欢迎 Issue 与 Pull Request：新增声波、改进交互、修复兼容性问题都很有帮助。若想新增声音，按现有 `SOUNDS` 数组格式填写左右载波频率（l/r）与节律（beat）即可，无需准备音频文件。

## 📄 许可证

[MIT](./LICENSE) © 2026 Robin Xie

---

如果「眠声」让你睡得更好一点点，欢迎点个 ⭐ Star，让更多人发现它。
