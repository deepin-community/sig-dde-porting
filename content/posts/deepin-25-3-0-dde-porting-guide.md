---
title: "deepin 25.3.0 正式版 DDE 移植简要指南"
date: 2026-11-27
draft: false
# ↓编辑的话请把自己的名字加到下面的作者名单里↓
authors: [ "BLumia" ]
tags: [ "成果展示" ]
---

deepin 25.3.0 已经发布一段时间了，镜像也会包含对应版本的 DDE 组件。为了方便各个其它发行版的包维护者可以更方便的移植 DDE 到对应的发行版，这里提供一篇简要的移植指南，用以描述常见的移植问题和解决方案。

> 下面对项目名称的称呼均以 GitHub 对应的原始仓库名为准。

## 概览

本阶段中有部分组件的首位版本号存在调整，另存在一些注意事项，详情请参见后续的描述。

由于这些项目的版本间互相影响，我们建议移植人员参照 deepin 25 中实际所使用的包版本进行打包，下面会对主要的部分进行详细说明。

作为额外参考：若您需要获取 ISO 镜像中使用的确切软件版本列表，请挂载 ISO 后参阅 `LIVE/FILESYS{T,0,1}.MAN`/`live/filesystem.manifest` 路径对应的文件的内容。另外，由于前述 manifest 文件包含了 ISO 所附带的所有软件包的版本信息，而 DDE 移植并不需要关注整个列表，你可以参考 [deepin-community/deepin-desktop-environment](https://github.com/deepin-community/deepin-desktop-environment/) 提供的几个 Meta 包中描述的依赖关系，来了解哪些软件包和 DDE 有关。

## 主要组件

### DTK 与 DTK6

DTK 是 DDE 组件与应用的基础依赖，适用于deepin 25 正式版的版本参照如下：

project         | package name[^1] | version
----------------|---------------|--------
dtkcommon       | libdtkdata    | 6.7.52
dtklog          | libdtklog     | 6.7.52
dtkcore         | libdtkcore5   | 6.7.52
dtkgui          | libdtkgui5    | 6.7.52
dtkwidget       | libdtkwidget5 | 6.7.52
dtkdeclarative  | libdtkdeclarative5 | 6.7.52
qt5integration  | dde-qt5integration | 6.7.52
qt5platform-plugins | dde-qt5xcb-plugin | 6.7.52
dtk6core        | libdtk6core   | 6.7.52
dtk6gui         | libdtk6gui    | 6.7.52
dtk6widget      | libdtk6widget | 6.7.52
dtk6declarative | libdtk6declarative | 6.7.52
qt6integration  | dde-qt6integration | 6.7.52
qt6platform-plugins | dde-qt6xcb-plugin | 6.7.52

[^1]: 一个项目可能有多个软件包，此处的包名仅列出了此项目在 deepin 发行版中具有代表性的包名

本次 DTK 组件所有版本号以及相对应的平台插件等版本号均已对齐。可参照上表进行打包。另外，实际发布的 ISO 中并未预装 libdtkdeclarative5。

关于 qt5platform-plugins，现有的 dwayland 插件可能对非 DDE 环境（例如 KDE）的 wayland 用户存在影响，可参照 [linuxdeepin/developer-center#7217](https://github.com/linuxdeepin/developer-center/issues/7217) 打对应的 patch 规避影响。

另外，如之前的移植指南所提到的，我们曾有使用相同仓库构建适用于不同 Qt 版本的 DTK 的计划，现此计划目标也已达成，也就是说同一组件的 dtk5 与 dtk6 版本使用的仓库目前也是完全相同了，例如 dtkcore 与 dtk6core 实际都是 dtkcore 这个代码仓库构建而来，只是构建时传递的参数不同。

### DDE 主要组件

下面仅涉及变化较大或影响较广的组件。其余未涉及的组件可正常参照最新 tag 进行打包与移植。

下面涉及到的组件的版本参照如下：

project         | package name[^1] | version
----------------|---------------|--------
deepin-desktop-schemas | deepin-desktop-schemas | 6.0.13
dde-daemon     | dde-daemon  | 6.1.111
dde-session    | dde-session | 2.0.35
dde-session-ui | dde-session-ui | 6.0.51
dde-session-shell | dde-session-shell | 6.0.71
dde-application-manager | dde-application-manager | 1.2.63
dde-shell      | dde-shell   | 2.0.61
dde-launchpad  | dde-launchpad | 2.0.52
dde-tray-loader | dde-tray-loader | 2.0.44
dde-application-wizard | dde-application-wizard-daemon-compat | 0.1.21
dde-clipboard | dde-clipboard | 6.1.37
deepin-service-manager | deepin-service-manager | 1.0.22
dde-services  | dde-services  | 1.0.50
dde-appearance | dde-appearance | 1.1.86
dde-api        | dde-api        | 6.0.49
treeland-protocols | treeland-protocols | 0.7.0
dde-network-core | libdde-network-core | 2.0.108
dde-control-center | dde-control-center | 6.1.113
dde-file-manager | dde-desktop | 6.6.7
dde-launcher   | 被 dde-launchpad 取代，不再使用
dde-dock       | 被 dde-shell 取代，不再使用
startdde       | 已被废弃，不再使用

#### dde-session-shell

请注意，当前项目获取 tag 的源码仓库现在变为了 https://github.com/linuxdeepin/dde-session-shell-snipe 。

#### dde-launchpad

dde-launchpad 现仅支持以 dde-shell 插件的形式被最终用户使用。因而，打包 dde-launchpad 现需要先打包 dde-shell，并确保用户最终使用的是 dde-shell。

#### dde-session

我们已在 deepin 23 beta3 起放弃了对 deepin-kwin wayland 的支持，DDE 后续所有 wayland 相关的支持均由 treeland 提供。请参见后续的 Treeland 段落。

#### 关于 DDE 的版本号对齐

如上可见，DTK 目前已经完成了版本号对齐，但 DDE 暂时没有。实际上，目前 DDE 也已经完成了版本号对齐，只是暂时还没有进行过新的面向 deepin 社区版的版本发布。

目前，DDE 的版本对齐会使用 https://github.com/linuxdeepin/dde 仓库进行统一治理，仓库中的 `groups.yaml` 定义了多组需要统一进行 tag release 的组件（G1 是 DTK，G2 是 DDE 主要组件），所列出的组件则会作为后续版本发布所需要对齐版本的组件清单。现在我们实际有针对非 deepin 的版本进行过 tag release（UOS 2500U3，最近一次 release 所使用的 tag 为 6.2.1），也可以此进行参照。

预计在后续的 deepin 版本中，DDE 主要组件的 tag 号也将和 DTK 达成一样的“对齐”效果来方便移植时作为参照。

## deepin-kwin 环境

deepin-kwin 无法和上游原版 kwin 共存，且存在一些依赖与 KDE Framework 或 Plasma 组件冲突，并且（仅 deepin-kwin 这个项目的） GitHub 对应的代码仓库仅为不定期同步的状态，所以相对而言不建议移植 DDE 的 x11 会话。

我们建议移植人员尽可能考虑仅支持 treeland 会话。若您确实需要移植 deepin-kwin，请加入移植 SIG 的讨论群（见本文末尾）以供详细交流。

## Treeland 环境

Treeland 环境尽管目前仍然是实验性支持，但目前 treeland 已处于基本可用的状态，绝大部分基本功能已经可用并能够比较稳定的工作。

下面涉及到的组件的版本参照如下。对于位于非 linuxdeepin 组织的软件包，此处一并给出了组织名：

package        | version
---------------|--------
treeland-protocols | 0.7.0
treeland       | 0.11.0
ddm            | 0.4.0

### DDM

尽管 DDM 目前是基本功能可用状态，但目前没有充分测试 DDM 在非 deepin 发行版上的可用性。

对于移植场景，也可以考虑使用其它 DM，只需要打包时安装 `usr/share/wayland-sessions/treeland-user.desktop` 即可（但也未进行充分测试）。

### Qt 补丁

我们假定您要移植的目标发行版使用的 Qt 版本大于 6.8.2，如果早于此小版本，请阅读上一篇（正式版时的）博客来了解相关的补丁信息。

如果你在 Treeland 下遇到小 launchpad 无法输入中文的问题，可以打下面的 patch，但是该 patch 目前尚未进行完整测试，可能存在一些问题。

https://codereview.qt-project.org/c/qt/qtbase/+/611940

## 建议忽略移植的组件

### dde-api-proxy

此组件的存在目的是给部分仍在依赖 deepin 20/23 所提供的 D-Bus 服务的第三方组件提供兼容。DDE 和 deepin 第一方应用均不依赖这些旧的 D-Bus 接口，且此组件目前不被 deepin 自身所需，所以此项目不应当被移植。

### deepin-anything

尽管被部分 DDE 组件依赖，但均为可选。anything 提供了内核模块，对于滚动发行版移植可能不友好，可能移植并不能得到很高的体验改善。

若忽略 deepin-anything 移植，则下列组件也应当被忽略（因为依赖了 deepin-anything）：

- dde-grand-search

### dde-application-wizard

尽管此项目初衷之一是提供可移植的模块化卸载服务，但并未达到理想状态。尽管事实上可被顺利移植，此项目可以考虑忽略。缺失此组件并不会影响 DDE 主要功能。

## 已知问题

下述问题是已知问题，需酌情处理。

### 任务栏托盘部分，插件的背景颜色异常

这个问题是目前移植过程中发现的已知问题，但暂时没有时间定位分析。若您移植过程中遇到此问题，可暂时忽略，当然也欢迎协助定位并提交 PR :)

## 获取移植帮助

如果您希望得到移植相关的帮助，请考虑加入我们 DDE 移植小组的在线交流群（下列房间有桥接，任选其一即可），一起展开相关的交流：

- Matrix 群：`#dde-port:deepin.org`
- Telegram 群：<https://t.me/ddeport>
