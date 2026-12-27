# CharacterCenter · 角色中心

> 基于 AI 的虚拟角色外观创作工具 —— 从参考图与角色参数出发，生成角色设定图、三视图与游戏角色平面素材。

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](https://github.com/CharacterCenter/CharacterCenter/blob/main/LICENSE)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-lightgrey.svg)](https://github.com/CharacterCenter/CharacterCenter/releases)

## 简介

**CharacterCenter（角色中心）** 是一款面向创作者与游戏美术的桌面端角色外观创作软件。你可以上传或选择角色参考图，按年龄、性别、脸型、发型、服饰、动作等维度自由搭配参数，软件会把你的选择整理成提示词与生成工作流，交由本地生成引擎输出角色设定图与三视图。

所有素材、参数与生成记录都保存在本地数据目录，工程可随时打开继续编辑，方便长期维护同一角色在不同造型下的外观一致性。

## 主要特性

- **参考图驱动**：支持「我的上传」自定义素材与官方预设库，画面内容由参考图与参数共同决定。
- **角色属性与参数化搭配**：年龄、性别属于角色属性，头饰、发型、脸部、服装类型、上身服装、下身服装、裙子、腿部、腿部穿着、鞋子、动作等属于角色参数，逐项自由搭配。
- **实时提示词预览**：任意调整参数后，可随时查看当前完整提示词（正向 / 负向）及其引用的参考图顺序。
- **工作流生成**：将参考图、提示词与输出尺寸组合为可复用的生成工作流，兼顾 2K / 1K 输出。
- **本地生成与记录**：对接本地生成引擎，生成耗时、尺寸与记录全部保存在本地工程中，便于回溯与单张重做。
- **预设仓库同步**：内置预设存放在独立的预设仓库，可在软件内填写仓库地址并一键拉取更新。
- **简洁的桌面体验**：扁平化深色界面，工程化目录管理，按「角色」组织素材与历史记录。

## 仓库导航

| 仓库 | 说明 |
| --- | --- |
| [CharacterCenter](https://github.com/CharacterCenter/CharacterCenter) | 桌面端主程序（Electron + Vue 3） |
| [CharacterCenter-Preset](https://github.com/CharacterCenter/CharacterCenter-Preset) | 官方预设库，存放内置参考图与预设清单 |
| [charactercenter.github.io](https://github.com/CharacterCenter/charactercenter.github.io) | 项目官网 |
| [.github](https://github.com/CharacterCenter/.github) | 组织主页说明 |

## 快速开始

1. 前往 [Releases](https://github.com/CharacterCenter/CharacterCenter/releases) 下载并安装桌面端程序。
2. 启动后在「编辑 → 设置」中完成本地生成引擎的连接配置。
3. 首次安装不携带预设，请在「编辑 → 设置 → 高级设置 → 预设仓库」或预设管理页拉取官方预设。
4. 新建角色工程，选择参考图、调整角色属性与参数，即可开始生成你的角色。

## 开源与免费

- 本项目基于 **GNU General Public License v3.0（GPL-3.0）** 开源。
- **本软件为开源免费软件，请勿相信任何收费行为。**
- 欢迎提交 Issue 反馈问题，或通过 Pull Request 参与改进。

## 相关链接

- 项目官网：[https://charactercenter.github.io](https://charactercenter.github.io)
- 作者 GitHub：[https://github.com/weivis](https://github.com/weivis)
- 作者 Bilibili：[https://space.bilibili.com/4028423](https://space.bilibili.com/4028423)
