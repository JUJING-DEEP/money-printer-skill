# 🎬 MoneyPrinterTurbo Skill

<p align="center">
  <img src="assets/demo.gif" alt="MoneyPrinterTurbo Demo" />
</p>

> *AI 一键生成短视频 — 输入主题，自动完成文案、配音、视频素材、字幕。*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Standard-green)](https://agentskills.io)
[![skills.sh](https://img.shields.io/badge/skills.sh-Compatible-blue)](https://skills.sh)
[![Multi-Runtime](https://img.shields.io/badge/Runtime-Claude%20Code%20·%20Codex%20·%20Cursor%20·%20Hermes-blueviolet)](#installation)

<br>

**一句话生成完整短视频，自动配音配乐配字幕。**

<sub>基于开放的 [Agent Skills](https://agentskills.io) 协议，可在 Claude Code、Codex、Cursor、OpenClaw、Hermes Agent 等 50+ 兼容 runtime 中运行。</sub>

<br>

---

## ✨ 功能

- 🤖 **AI 文案生成** — 自动撰写视频脚本
- 🎬 **智能素材匹配** — 自动从 Pexels/Pixabay 匹配视频
- 🎙️ **专业配音** — 多种音色可选
- 📝 **自动字幕** — 精准同步字幕
- 📱 **多平台适配** — 支持抖音、快手、YouTube、TikTok

---

## 🚀 快速开始

### 安装

```bash
# 克隆项目
git clone https://github.com/JUJING-DEEP/money-printer-skill.git
cd money-printer-skill

# 初始化依赖
cd /Users/apple/video-workflow/MoneyPrinterTurbo
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 使用

```
帮我生成一个关于 AI 的视频
```

---

## 📖 使用流程

```
用户：帮我生成一个视频
     ↓
Skill 检测触发词
     ↓
🔴 确认主题和内容类型
     ↓
启动 MoneyPrinterTurbo 服务
     ↓
输入主题 → 选择配置
     ↓
AI 自动生成视频
     ↓
下载结果 → 保存到桌面
     ↓
🔴 询问是否发布到 GitHub
```

---

## 📁 项目结构

```
money-printer-skill/
├── SKILL.md                      # Skill 核心逻辑
├── README.md                     # 本文档
├── README_EN.md                 # English version
└── LICENSE                      # MIT License
```

---

## 🔗 相关链接

**主项目：** [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)

**安装命令：**
```bash
npx skills add JUJING-DEEP/money-printer-skill
```

---

## 👤 作者

**巨鲸r** · 全网同号

---

## 📄 License

MIT — 随便用，随便改，随便分发。

---

<div align="center">

MIT License © [JUJING-DEEP](https://github.com/JUJING-DEEP)

</div>
