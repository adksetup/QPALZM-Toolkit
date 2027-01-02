# QPALZM Toolkit

> **简体中文** | **English** — Dual-language documentation

---

[中文文档](#中文文档) | [English Documentation](#english-documentation)

---

<a id="中文文档"></a>

由 AdkSetup 开发的轻量实用工具集，专注解决日常开发与系统操作中的小问题。提供整套套件 ISO 一键下载，各项目均已发布稳定版本。

## 项目列表

| 项目名称 | 简介 | 支持平台 | 状态 |
|---|---|---|---|
| [Real-Full-Installer](https://github.com/adksetup/Real-Full-Installer) | 完整安装包制作与静默安装工具，自动适配 brew / apt / choco / winget 包管理器（已发布 v0.3） | macOS / Linux / Windows | 已发布 |
| [Pip-GUI](https://github.com/adksetup/Pip-GUI) | 图形化 Pip 包管理工具，可视化执行安装 / 卸载 / 检索（已发布 v0.1） | Windows / macOS / Linux | 已发布 |
| [QPALZM-Web-Search](https://github.com/adksetup/QPALZM-Web-Search) | macOS / Windows 网页搜索 GUI 工具，支持百度、必应检索与自定义网址打开（已发布 v0.3） | macOS / Windows | 已发布 |
| [Brew-GUI](https://github.com/adksetup/Brew-GUI) | macOS / Linux 图形化 Homebrew 管理工具，无需敲终端命令（已发布 v0.1） | macOS / Linux | 已发布 |
| [WinGet-GUI-Basic](https://github.com/adksetup/WinGet-GUI-Basic) | Windows 图形化 WinGet 包管理工具，可视化搜索 / 安装 / 卸载 / 更新（已发布 v0.1） | Windows | 已发布 |
| [QPALZM-Dependencies-Installer](https://github.com/adksetup/QPALZM-Dependencies-Installer) | Toolkit 通用依赖安装器，一键安装全部工具的 Python 依赖（已发布 v0.1） | macOS / Windows / Linux | 已发布 |

## 套件一键下载

不想逐个下载？[Releases](../../releases) 提供 **QPALZM Toolkit Suite ISO**（v0.2，约 279MB），包含全部五款工具的安装包，一次获取整套工具。

## 设计理念

- **极简高效**：只做核心功能，拒绝臃肿复杂的界面，用最简单的方式解决实际问题
- **开箱即用**：所有项目均提供二进制包，无需复杂配置，下载即可运行
- **持续迭代**：根据实际使用场景不断优化功能，修复问题，保持长期维护

## 使用说明

1. **获取工具**：点击项目列表中的链接，进入对应仓库
2. **下载版本**：在仓库的「Releases」页面，选择对应平台的最新版本二进制包下载
3. **查看文档**：每个项目的 README.md 中都有详细的使用说明和依赖信息

## 注意事项

- **Real-Full-Installer** 与 **Brew-GUI** 需系统已预先安装对应的包管理器（brew / apt / choco / winget）
- **QPALZM-Web-Search** 与 **Real-Full-Installer** 在安装 / 卸载时会提示选择操作系统
- **Pip-GUI** 在 Windows 下建议以管理员权限运行，以确保文件读写等操作正常
- 依赖可使用 [QPALZM-Dependencies-Installer](https://github.com/adksetup/QPALZM-Dependencies-Installer) 一键安装
- 所有工具均为个人开发，若遇到问题可在对应仓库提交 Issue

## 关于作者

**AdkSetup** — 专注于开发实用、轻量的小工具，解决日常开发与系统使用中的各种小痛点。

---

<a id="english-documentation"></a>

A lightweight collection of practical utilities by AdkSetup, focused on solving small but annoying problems in everyday development and system operations. A full suite ISO is available for one-click download, and every project has reached a stable release.

## Project List

| Project | Description | Platforms | Status |
|---|---|---|---|
| [Real-Full-Installer](https://github.com/adksetup/Real-Full-Installer) | Complete installer builder and silent installation tool, auto-adapts to brew / apt / choco / winget package managers (v0.3 released) | macOS / Linux / Windows | Released |
| [Pip-GUI](https://github.com/adksetup/Pip-GUI) | Graphical Pip package manager for visual install / uninstall / search (v0.1 released) | Windows / macOS / Linux | Released |
| [QPALZM-Web-Search](https://github.com/adksetup/QPALZM-Web-Search) | macOS / Windows web search GUI tool with Baidu, Bing search and custom URL opening (v0.3 released) | macOS / Windows | Released |
| [Brew-GUI](https://github.com/adksetup/Brew-GUI) | Graphical Homebrew manager for macOS and Linux — no terminal required (v0.1 released) | macOS / Linux | Released |
| [WinGet-GUI-Basic](https://github.com/adksetup/WinGet-GUI-Basic) | Graphical WinGet package manager for Windows — visual search / install / uninstall / upgrade (v0.1 released) | Windows | Released |
| [QPALZM-Dependencies-Installer](https://github.com/adksetup/QPALZM-Dependencies-Installer) | Universal dependency installer for the Toolkit — one click to install every tool's Python dependencies (v0.1 released) | macOS / Windows / Linux | Released |

## One-Click Suite Download

Don't want to download one by one? The [Releases](../../releases) page provides a **QPALZM Toolkit Suite ISO** (v0.2, ~279MB) containing the installers for all five tools — get the whole suite at once.

## Design Philosophy

- **Minimal and efficient**: core features only, no bloated interfaces, solving real problems the simplest way possible
- **Ready out of the box**: every project ships as a binary package — download and run, no complex setup
- **Continuous iteration**: features are refined and bugs are fixed based on real usage, with long-term maintenance

## Usage

1. **Get the tool**: click a project link in the table above to visit its repository
2. **Download a release**: go to the repository's **Releases** page and download the latest binary for your platform
3. **Read the docs**: each project's `README.md` contains detailed usage instructions and dependency information

## Notes

- **Real-Full-Installer** and **Brew-GUI** require the corresponding package manager (brew / apt / choco / winget) to be installed beforehand
- **QPALZM-Web-Search** and **Real-Full-Installer** will prompt you to select your operating system when installing / uninstalling
- **Pip-GUI** is recommended to run with administrator privileges on Windows to ensure normal file read/write operations
- Dependencies can be installed in one click with [QPALZM-Dependencies-Installer](https://github.com/adksetup/QPALZM-Dependencies-Installer)
- These are personal projects — if you run into a problem, please open an issue in the corresponding repository

## About the Author

**AdkSetup** — focused on building practical, lightweight tools that solve the small everyday pains of development and system use.

---

## License

This project is licensed under the [MIT License](./LICENSE).
