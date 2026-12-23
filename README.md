# MieMie Polisher · 咩咩润色工具

**源码版本 `1.6.1`** · [最新正式版](https://github.com/SheepSheepLab/MieMie-Polisher/releases/latest) · [下载与更新日志](https://github.com/SheepSheepLab/MieMie-Polisher/releases) · [反馈问题](https://github.com/SheepSheepLab/MieMie-Polisher/issues)

> **独立版已弃用。** 本仓保留「润色工具」独立版的源码、历史发行和使用说明。后续功能由[咩咩预设管理](https://github.com/SheepSheepLab/MieMie-Preset-Manager)内置的「润色工具」接续。使用内置版前，请先停用旧独立脚本并刷新酒馆，避免重复处理同一条消息。

点击面板标题或左上角图标，打开「关于与许可」。版本、[贡献者与致谢](AUTHORS.md)、开源许可证、品牌与素材、第三方声明均可离线查看。

### 独立版兼容记录

> **1.6.0** 支持 Hub 0.9.0 的 Extension API2，机器包沿用 Package v1。该版本安装包见 [GitHub Release](https://github.com/SheepSheepLab/MieMie-Polisher/releases/tag/v1.6.0)，运行与安装的独立验证见 [Hub API2 接入说明](docs/HUB-API2.md)。

宿主适配范围为原版 SillyTavern 1.14 至 1.19。验收使用各系列的官方标签与酒馆助手 4.11.3。

浮球可在工具内调整大小并启用潜航模式。潜航后向屏幕内侧拉动可打开，原地长按约 0.9 秒可拖动。面板打开时位于浮球之上，窄屏会模糊背景并挡住下层点击。

咩咩润色工具属于由 SheepSheep 发起和创建的咩咩（MieMie）开源软件与社区生态。SheepSheep 是生态 Founder / 创始人；SheepSheepLab 是官方 GitHub 开发、维护与发布命名空间，本项目通过该命名空间维护和发布，并欢迎社区贡献者共同参与。

MieMie Hub 的原生 Extension，收尾版本为 **1.6.1**，此前正式版本包括 **1.6.0** 和 **1.5.0**，永久 ID **`miemie.polisher`**。完整保留翻译／润色、原 UI、提示词库、API／模型配置、术语、标签保护、备份恢复、发送原文及调试能力。

本项目可在酒馆助手中独立运行，也可通过可选 Launcher 协议接入 Hub。1.2.0 候选版完善独立悬浮球与 Hub 快捷入口，使用同一套原生打开/收起体验；Hub 出现或消失时自动切换，保持一个业务实例。原翻译／润色业务与数据结构不变。以上 1.2.0 阶段描述保留原范围；本分支 2026-10-20 的真实桌面 ST／Safari 证据与物理移动 Pending 见 [Testing](docs/TESTING.md#api2-pre-main2026-10-20)。构建及测试不依赖 Hub 源码或另一个项目目录。

## 翻译／润色提示库

翻译与润色条目在同一列表中管理。新建或编辑时，在条目里选择处理模式和目标语言。自定义条目可排序，内置示例固定在底部供查看。首页和群聊也可管理提示词库，选用条目时仍按单人角色保存。

编辑页显示在工具面板内，提示词输入框随可用空间伸展。发送区和工具面板会显示副 API 的处理状态，包括等待、写回、完成、取消和失败。

## 1.2.1 发布说明

仅统一面板标题中的产品名与版本显示格式，现为“咩咩润色工具 1.2.1”。详见 [1.2.1 发布说明](docs/RELEASE-1.2.1.md)。

## 开发与构建

需要 Node.js 22 或更新版本和 npm。在本目录执行：

```sh
npm ci
npm run build
npm test
```

构建使用 Node 内置工具；DOM 测试使用仅开发依赖 jsdom 26.1.0，不进入发布 JSON。`npm ci` 可独立安装，`npm test` 会先构建。

生成：

```text
build/咩咩润色工具-Extension-1.6.1.json
build/MieMie-Polisher-Extension-1.6.1.json
build/MieMie-Extension-update.json
build/manifest.json
build/miemie-polisher.js
```

前者用于酒馆助手导入，`manifest.json` 是声明副本，JavaScript 文件用于检查。`build/`、`node_modules/`、`test-results/` 均忽略，不是基础构建必须提交的文件。

版本由本项目 `package.json` 与根目录 `manifest.json` 共同声明；更新时二者必须一致，构建会检查。所有新的官方版本必须使用无前导零的 `MAJOR.MINOR.PATCH`，详见 [版本规范](docs/VERSIONING.md)。Hub 版本不参与决定 Polisher 版本；本分支仅依赖 Extension API2，已发布 1.2.1 的 API1 记录保持原版本范围。构建产物 `MieMie-Polisher-Extension-1.6.1.json` 与本地中文文件名的产物内容相同。

## 目录职责

```text
manifest.json                 正式 Extension 身份与 Launcher 声明
polisher.js                   Extension 工厂 activate/open/deactivate
entry.js                      本地脚本启动
launcher-adapter.js            独立球、Hub 接入、重连、撤回
legacy-tool.js                完整业务与 UI
resources.js                  Hook、监听、计时器、请求取消与清理
assets/                       润色专属图片与样式
packaging/script-template.json 酒馆助手导出元数据
tools/build.mjs               只构建 Polisher JSON、JS、Manifest
tests/                        资源、工厂协议、产品／旧版兼容测试
docs/                         数据兼容及验证说明
```

## 使用

将本项目 JSON 导入并启用后，没有 Hub 时自动出现独立球，点击打开原 Polisher UI。有兼容 API2 Hub 时默认收纳为 Hub 的“咩咩润色”入口。两者支持任意启动顺序；Hub 停用后独立球恢复，Hub 再启动后重新收纳。不要同时启用旧工具箱或多个 Polisher 实例。

Hub 仍在运行时，从 Hub 停用/注销 Polisher 不会使其绕过选择、自动转为独立业务。关闭 Polisher 自身脚本则清理来源和全部运行资源。已有数据和备份不随生命周期删除。

- [Launcher 双模式协议与历史示例范围](docs/LAUNCHER-PROTOCOL.md)
- [GitHub Package 与机器更新元数据](docs/PACKAGE.md)
- [数据与历史标识兼容](docs/COMPATIBILITY.md)
- [自身测试与组合测试](docs/TESTING.md)

Polisher 不包含 Registry、Catalog 或自己的在线下载器；包安装和更新由 Hub 从作者 GitHub 完成。

## 授权与来源

Copyright © 2026 SheepSheep（限其依法享有相应权利的原创贡献）。社区贡献者（Community Contributors）保留各自的贡献者身份；除另有说明，贡献内容的版权归相应贡献者所有。

本项目的软件代码采用 **GNU General Public License v3.0 or later**（SPDX：`GPL-3.0-or-later`）。你可以按照 GNU 通用公共许可证第 3 版，或自行选择自由软件基金会发布的任何后续版本，使用、研究、修改、再分发及商业使用软件。在适用法律允许的范围内，除另有明确约定外，本软件不提供任何担保。具体权利与义务见 [LICENSE](LICENSE)。

分发受 GPL 覆盖的软件时，须随附许可副本，并保留适用的版权、许可及无担保声明。分发修改版本时，须显著标明修改事实及相关日期，并按照 GPL 的要求提供对应源码及必要的构建材料。详见[署名与分发](ATTRIBUTION.md)与[项目源码](https://github.com/SheepSheepLab/MieMie-Polisher)。

该授权包括本项目的 JavaScript、CSS、HTML、Manifest、软件配置、构建脚本、测试、历史代码测试基线及内置业务提示词（包括 `WUXIA_EXAMPLE`）。`LICENSE` 是[GNU 官方 GPLv3 完整文本](https://www.gnu.org/licenses/gpl-3.0.txt)的原样副本；“or later”的选择由本声明及包元数据明确，不修改许可证正文。

“咩咩”与“MieMie”分别为地位同级的中文、英文官方品牌；中文语境优先写“咩咩 / MieMie”，英文、GitHub 与技术语境优先写“MieMie / 咩咩”，书写顺序不表示主次。官方品牌身份、Logo、角色形象及指定角色 Icon 不因软件代码采用 GPL 而自动获得同等授权。当前 Reserved Assets 仅为 `assets/icon.png`，目录中的软件代码仍适用 GPL。第三方修改版及商业 Fork 请查看 [BRAND.md](BRAND.md) 与 [ASSETS-LICENSE.md](ASSETS-LICENSE.md)：可使用自己的品牌和视觉资产按 GPL 收费分发代码；新素材政策允许免费原样转载含保留素材的官方包，默认不授权收费转售该含图包，历史版本按其发布时适用的许可处理。

- [品牌身份与正常引用规则](BRAND.md)
- [指定 PNG 的来源与素材使用范围](ASSETS-LICENSE.md)
- [第三方依赖及运行环境说明](THIRD_PARTY_NOTICES.md)

按既有来源记录，原咩咩工具箱及本项目初始创建阶段的需求、功能设计与架构决策由 SheepSheep 提出，初始代码主要由 Codex 按这些需求生成、修改和迭代。此记录说明初始创建来源，不将后续社区贡献归为 SheepSheep 的独占作品。`WUXIA_EXAMPLE` 同样由 Codex 根据需求生成，并非从第三方 Prompt、网站或小说原文复制。当前审计未识别出复制或改写自第三方项目的产品代码。

对外分发时应随附 `LICENSE`、上述品牌／素材说明及适用的第三方声明，并按 GPL 提供对应版本源码和构建材料。当前构建不会把这些文件嵌入酒馆助手 JSON；单独一个 JSON 不能替代完整的授权说明与源码提供安排。

## API2 新版候选审核

最低 Runtime 要求、Standalone 与 Package v1 边界见 [1.6.0 正式发行说明](https://github.com/SheepSheepLab/MieMie-Polisher/releases/tag/v1.6.0)。开发候选的既有结果见 [API2 Pre-Main](docs/TESTING.md#api2-pre-main2026-10-20)，正式在线安装与更新另行验收。
