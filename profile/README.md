<div align="center">

<img src="https://charactercenter.github.io/icon.png" alt="CharacterCenter" width="88" height="88" />

# CharacterCenter · 角色中心

**专业影视人设外观 AIGC 生成软件**
为 CG 影视角色卡工作流与三视图而设计

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](https://github.com/CharacterCenter/CharacterCenter/blob/main/LICENSE)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-lightgrey.svg)](https://github.com/CharacterCenter/CharacterCenter/releases)
[![Website](https://img.shields.io/badge/Website-charactercenter.github.io-blue.svg)](https://charactercenter.github.io)

**本软件为开源免费软件，请勿相信任何收费行为。**

</div>

## 简介

**CharacterCenter（角色中心）** 是一款面向创作者、影视与游戏美术的角色外观创作软件。围绕「参考图 + 参数化搭配」展开：上传或选择角色参考图，按角色属性与外观参数自由搭配，即可生成角色设定图、角色卡与三视图，让同一个角色在不同造型下保持稳定的外观一致性。

短剧、影视、模特、游戏、CG、同人、插画、电商主图……凡是需要统一角色形象与多角度设定的创作场景，都可以用它轻松完成。工程、素材与生成历史全部保存在本机，日常使用可完全离线。

![CharacterCenter 角色工程界面](https://charactercenter.github.io/hero-turnaround-cg.jpg)

## 核心功能

### 自定义素材与预设生态

上传自己的图片素材，或直接选用线上预设库中的服装与外观预设，快速搭建出各种不同的人物穿搭造型。

- 预设按物料分类管理：头饰、发型、脸、上身服装、下身服装、裙子、腿部穿着、鞋子、动作等，一目了然。
- 每个预设都可编辑名称与提示词关键词，也可直接导入自己的预设图片。
- 官方预设独立托管、持续更新，软件内一键拉取；支持自定义预设仓库地址，自己上传的素材不会被拉取覆盖。

![预设管理界面](https://charactercenter.github.io/feature-preset-lib.jpg)

### 自由动作，不被限制

自带动作库功能，可以自己调整出想要的动作姿势，并保存成素材自由使用。

- 动作选择面板同时提供预设动作列表、我的上传与动作库三类来源。
- 在动作库中摆出任意姿势并保存，之后即可反复调用到不同角色工程中。
- 动作参数会展示对应的姿势缩略图，挑选动作直观高效。

![动作库面板](https://charactercenter.github.io/feature-pose-library.png)

### 轻松制作 AIGC Galgame 插画

内置的动作库与预设可满足大部分 Galgame 动作需求，轻松制作游戏立绘与角色素材，让游戏美术量产不再困难。

### 图片逆向拆解，美术功底不够也不怕

选中一张图片，软件会自动逆向识别图中的角色属性（年龄、性别、人种、肤色、地区、身高）与穿搭部件（发型、脸、上身服装、裙子、腿部穿着、鞋子等），把每一件单品提取成干净的素材，自动写入「我的上传」并套用到当前角色工程上。

- 看到的穿搭可以直接「拆」下来复用，不必从零搭配。
- 提取出的单品素材可继续用于其他角色工程，越用素材库越丰富。

![图片逆向拆解界面](https://charactercenter.github.io/feature-ai-decompose.png)

### 角色属性与参数化搭配

- **角色属性**：年龄、性别等基础设定置顶显示，是角色的外观基调。
- **角色参数**：头饰、发型、脸部、服装类型、上身服装、下身服装、裙子、腿部、腿部穿着、鞋子、动作，逐项单选、可按需留空。
- 卡片式选择、选中即生效；部分参数会随前置条件联动，只展示合理的搭配；所有修改自动保存，无需手动操作。

### 参考图驱动与微调提示词

- **我的上传**：上传自己的角色参考图或素材，用于生成时的参考输入。
- **预设参考图**：官方预设库提供的分类参考图。
- **微调提示词**：可为选中的参考图补充外观细节描述（如颜色、领型、配饰），进一步校准生成效果。
- 参考图按固定优先级加入生成，且每张图的用途都会写入提示词，确保「图」与「词」对得上。

### 实时提示词预览

工程页常驻「浏览提示词」入口，参数怎么调、提示词就怎么变：

- 实时查看完整的正向提示词与负向提示词，以及当前使用的生成方案。
- 展示提示词字符数，支持一键复制。
- 列出参考图的引用顺序与用途说明，所见即所得。

### 多规格输出

- 输出尺寸支持 **2K / 1K** 两档，在工程页顶部栏一键切换。
- 输出类型支持全身正视图、三视图等多种角色设定图。
- 预览区展示成图、像素尺寸、高宽比与生成耗时，并支持导出当前图片。

### 生成历史与回溯

- 历史记录以卡片列表展示每次生成的缩略图、输出尺寸与生成耗时。
- 点击即可查看详情，回溯当时的参数设定，方便对比不同造型、单张重做。

### 本地数据与隐私

- 所有工程、上传素材与生成历史都保存在本机 `CharacterCenterData` 目录中，不会上传云端。
- 每个角色工程独立成一个文件夹，便于备份、迁移与清理。
- 日常创作可完全离线进行。

## 界面一览

- **启动页**：以封面卡片或行视图展示最近的工程，支持新建角色工程、打开已有工程或工程文件夹。
- **工程页**：左侧预览成图与提示词入口，右侧角色属性与参数面板，顶部切换历史记录、输出尺寸、动作与输出类型。
- **预设管理**：查看、拉取、上传与编辑各类预设素材。
- **设置**：连接本地生成引擎、查看生成方案、配置预设仓库地址。
- **帮助与关于**：新手引导、模型清单、常见问题与版本信息。

## 快速开始

1. 前往 [Releases](https://github.com/CharacterCenter/CharacterCenter/releases) 下载并安装 Windows 桌面版。
2. 启动后按帮助页指引完成本地生成引擎的连接配置。
3. 首次安装不携带预设，请在「预设管理」页或「设置 → 高级设置 → 预设仓库」一键拉取官方预设。
4. 新建角色工程，填写角色名并选择真人 / CG 类型，挑选参考图、调整参数、选定动作与输出类型，点击生成即可。

## 开源与免费

- 本项目基于 **GNU General Public License v3.0（GPL-3.0）** 开源。
- **本软件为开源免费软件，请勿相信任何收费行为。** 任何以本软件名义要求付费下载、付费激活或付费解封的行为均与项目无关。
- 欢迎通过 Issue 反馈问题，或提交 Pull Request 一起完善软件与预设库。

## 仓库导航

| 仓库 | 说明 |
| --- | --- |
| [CharacterCenter](https://github.com/CharacterCenter/CharacterCenter) | 桌面端主程序 |
| [CharacterCenter-Preset](https://github.com/CharacterCenter/CharacterCenter-Preset) | 官方预设库，存放内置参考图与预设清单 |
| [charactercenter.github.io](https://github.com/CharacterCenter/charactercenter.github.io) | 项目官网 |
| [.github](https://github.com/CharacterCenter/.github) | 组织主页说明 |

## 相关链接

- 项目官网：[https://charactercenter.github.io](https://charactercenter.github.io)
- 下载与更新：[GitHub Releases](https://github.com/CharacterCenter/CharacterCenter/releases)
- 问题反馈：[GitHub Issues](https://github.com/CharacterCenter/CharacterCenter/issues)
- 作者 GitHub：[https://github.com/weivis](https://github.com/weivis)
- 作者 Bilibili：[https://space.bilibili.com/4028423](https://space.bilibili.com/4028423)
- 交流群：QQ 群 1130531420
