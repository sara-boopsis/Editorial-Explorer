# Archived historical PRD — v1.6

> This file preserves the original README/PRD snapshot as it existed on main before the v1.14 engineering handoff. It is retained for historical reference only. For current approved product behavior, use [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREments.md) (v1.14). Some requirements below have since been superseded by product and design decisions.

# Editorial Explorer — Product Requirements Document

## Project information

| 项目信息 | 内容 |
|---|---|
| 产品代号 | Editorial Explorer |
| 文档版本 | v1.6 |
| 创建日期 | 2026年12月4日 |
| 产品平台 | iOS |
| 产品状态 | Planning |
| 产品类型 | Apple Music Companion App |
| 产品负责人 | 待填写 |
| 发布目标 | App Store |
| 商业模式 | 待定 |

## 01. Product Overview 产品概述

### 1.1 产品定位

一款以 Apple Music 官方 Editorial 为核心的原生 iOS 多语言阅读 App。用户可以查找专辑和歌单的背景故事，阅读官方原文及翻译，并在听歌时查看对应介绍。

英文定位
A multilingual music editorial companion for Apple Music.

### 1.2 产品愿景

让用户不受设备语言及地区限制，自由探索音乐背后的编辑故事、文化背景及不同地区的音乐视角。

### 1.3 用户痛点

- Apple Music 的部分 Editorial Notes 跟随系统语言或 Storefront 本地化规则。
- 用户无法方便地独立设置 Editorial 阅读语言。
- 不同地区的 Editorial Team 可能针对同一作品提供不同内容，但用户难以跨地区阅读。
- 部分歌曲及专辑名称会被本地化，用户无法方便地查看原始发行名称。
- 现有部分音乐故事 App 使用 AI 生成内容，可能存在事实错误及 AI 幻觉。
- 用户需要在音乐播放、资料查询和翻译工具之间频繁切换。

### 1.4 产品价值

- 保留音乐作品的原始文化及语言语境。
- 减少用户在音乐播放、资料查询和翻译工具之间切换。
- 提供可信的官方来源内容，优于 AI 生成内容。
- 让用户跨地区发现音乐。

### 1.5 产品目标

- 用户一周内至少阅读 3 篇 Editorial 内容。
- 用户使用内置翻译后继续阅读的比例 ≥ 30%。
- 用户一周内至少打开 3 次「正在听」功能。

### 1.6 非目标

- 不提供 AI 生成内容。
- 不提供用户账号系统及云端同步。
- 不提供社交功能。
- 不提供歌词功能。
- 不提供音乐下载功能。
- 不提供安卓版本。

## 02. Goals & Success Metrics 目标与成功指标

### 2.1 关键指标 (KPI)

| 指标 | 目标值 | 说明 |
|---|---|---|
| 周活跃用户 (WAU) | 1,000 | MVP 发布后 3 个月内 |
| 用户留存率 (7-day Retention) | ≥ 30% | 用户在 7 天内再次打开 App |
| Editorial 内容阅读量 | ≥ 3 篇 / 用户 / 周 | 用户一周内阅读的 Editorial 内容数量 |
| 翻译使用率 | ≥ 30% | 用户使用内置翻译后继续阅读的比例 |
| 「正在听」功能使用率 | ≥ 50% | 用户一周内至少打开 3 次「正在听」功能 |

### 2.2 北极星指标

用户在一周内至少阅读 3 篇 Editorial 内容，并使用内置翻译功能。

### 2.3 成功标准

- 正常网络下，首次请求在 2 秒内返回 Editorial 数据。
- 缓存后，专辑/歌单详情页打开即可展示上次内容。
- 用户切换 Storefront 后，内容在 2 秒内更新。
- 用户在无网络时仍可查看上次缓存的 Editorial 内容。
- 连续 7 天无崩溃。
- 页面加载时间 ≤ 2 秒。

## 03. Target Users & User Stories 目标用户与用户故事

### 3.1 目标用户

- 主要用户：Apple Music 订阅用户，希望阅读不同语言及地区的 Editorial 内容。
- 次要用户：音乐爱好者、音乐记者、音乐研究者、语言学习者。

### 3.2 用户画像

| 用户类型 | 年龄 | 特征 | 需求 |
|---|---|---|---|
| 音乐爱好者 | 25–35 岁 | 喜欢探索音乐背后的故事，希望阅读不同地区的 Editorial 内容。 | 希望快速找到专辑及歌单的背景故事。 |
| 语言学习者 | 20–30 岁 | 通过音乐学习外语，希望阅读原文及翻译。 | 希望阅读原文及翻译，并学习新词汇。 |
| 音乐记者 / 研究者 | 30–45 岁 | 需要查找不同地区的音乐资料及文化背景。 | 希望跨地区比较同一作品的 Editorial 内容。 |

### 3.3 用户故事

- 作为一名音乐爱好者，我希望快速找到专辑的背景故事，以便更深入地了解音乐。
- 作为一名语言学习者，我希望阅读原文及翻译，以便学习新词汇及表达。
- 作为一名音乐记者，我希望跨地区比较同一作品的 Editorial 内容，以便撰写报道。
- 作为一名 Apple Music 用户，我希望在听歌时查看对应介绍，以便边听边读。
- 作为一名用户，我希望切换语言及地区，以便阅读不同地区的 Editorial 内容。
- 作为一名用户，我希望离线查看已缓存的内容，以便在无网络时阅读。

## 04. Information Architecture & Navigation 信息架构与导航

### 4.1 导航结构

Tab Bar 包含 4 个标签页：

- 首页 (Home)
- 搜索 (Search)
- 正在听 (Now Playing)
- 我的资料库 (Library)

### 4.2 首页结构

- 推荐阅读流
- 今日推荐
- 热门专辑
- 热门歌单
- 新上架 Editorial

### 4.3 搜索结构

- 搜索框
- 热门搜索
- 搜索历史
- 搜索结果（专辑、歌单、艺人、歌曲）

### 4.4 正在听结构

- 当前播放歌曲
- 专辑封面
- 播放控制
- 对应 Editorial 内容
- 相关推荐

### 4.5 我的资料库结构

- 已保存内容
- 阅读历史
- 下载内容
- 设置

### 4.6 设置结构

- 语言设置
- 地区设置
- 阅读设置
- 通知设置
- 关于

## 05. Functional Requirements 功能需求

优先级说明：P0 = Must Have，P1 = Should Have，P2 = Nice to Have。需求编号为 FR-001 至 FR-020。

### FR-001 — Onboarding （新手引导）

功能需求：

- 展示 App 介绍。
- 引导用户选择语言及地区。
- 引导用户授权 Apple Music。
- 引导用户完成设置。

验收标准：

- 首次启动时，展示引导页。
- 用户完成语言及地区选择后，进入首页。
- 用户授权 Apple Music 后，可播放音乐。
- 用户完成设置后，可正常使用 App。

优先级：P0

### FR-002 — Home （首页）

功能需求：

- 展示推荐阅读流（Feed），包含 Editorial 内容卡片。
- 展示今日推荐（Today's Pick）。
- 展示热门专辑及歌单。
- 展示新上架 Editorial 内容。
- 支持下拉刷新。
- 支持点击卡片进入详情页。

验收标准：

- 首页在 2 秒内加载完成。
- 推荐内容与用户语言及地区设置相关。
- 下拉刷新后，内容更新。
- 点击卡片后，进入对应详情页。

优先级：P0

### FR-003 — Today's Pick （今日推荐）

功能需求：

- 每天展示一则精选 Editorial 内容。
- 展示封面、标题、简介及来源。
- 支持点击进入详情页。
- 支持分享。

验收标准：

- 每天更新一次。
- 内容与用户语言及地区设置相关。
- 点击后，进入对应详情页。

优先级：P0

### FR-004 — Search （搜索）

功能需求：

- 支持关键词搜索专辑、歌单、艺人及歌曲。
- 支持按类型筛选（专辑 / 歌单 / 艺人 / 歌曲）。
- 支持按语言筛选。
- 展示搜索结果列表，包含封面、标题及简介。
- 支持搜索历史记录。

验收标准：

- 搜索结果在 2 秒内返回。
- 搜索结果按相关性排序。
- 搜索结果包含封面、标题及简介。
- 搜索历史最多保存 20 条记录。

优先级：P0

### FR-005 — Album / Playlist Detail （专辑 / 歌单详情）

功能需求：

- 展示专辑 / 歌单封面、标题、艺人、发行日期及曲目列表。
- 展示 Editorial 内容（原文及翻译）。
- 展示相关推荐。
- 支持播放专辑 / 歌单（通过 MusicKit）。
- 支持保存 / 收藏。
- 支持分享。

验收标准：

- 详情页在 2 秒内加载完成。
- Editorial 内容完整展示。
- 播放功能正常工作。
- 保存 / 收藏功能正常工作。

优先级：P0

### FR-006 — Apple Music Playback （播放）

功能需求：

- 通过 MusicKit 播放专辑 / 歌单 / 歌曲。
- 支持播放 / 暂停、上一首、下一首。
- 支持进度条拖动。
- 展示当前播放歌曲信息。
- 支持后台播放。

验收标准：

- 播放功能正常工作。
- 播放 / 暂停、上一首、下一首功能正常。
- 进度条拖动功能正常。
- 后台播放功能正常。

优先级：P0

### FR-007 — Editorial Content Display （内容展示）

功能需求：

- 展示 Editorial 原文。
- 支持原文与翻译切换。
- 支持字体大小调整。
- 支持深色模式。
- 支持段落排版优化。

验收标准：

- 原文完整展示。
- 翻译切换功能正常。
- 字体大小调整功能正常。
- 深色模式下，内容可读性良好。

优先级：P0

### FR-008 — Editorial Content Translation （翻译）

功能需求：

- 支持将 Editorial 内容翻译为用户选择的语言。
- 支持原文与翻译对照查看。
- 支持翻译缓存。
- 支持翻译语言选择。

验收标准：

- 翻译结果在 2 秒内返回。
- 翻译结果准确。
- 翻译缓存功能正常。
- 翻译语言选择功能正常。

优先级：P0

### FR-009 — Now Playing （正在听）

功能需求：

- 展示当前播放歌曲信息。
- 展示专辑封面。
- 支持播放 / 暂停、上一首、下一首。
- 展示对应 Editorial 内容。
- 支持相关推荐。

验收标准：

- 当前播放歌曲信息正确展示。
- 播放控制功能正常。
- 对应 Editorial 内容正确展示。
- 相关推荐正确展示。

优先级：P0

### FR-010 — Library （我的资料库）

功能需求：

- 展示已保存内容。
- 展示阅读历史。
- 展示下载内容。
- 支持管理已保存内容。

验收标准：

- 已保存内容正确展示。
- 阅读历史正确展示。
- 下载内容正确展示。
- 管理功能正常。

优先级：P1

### FR-011 — Translation （翻译）

功能需求：

- 支持将 Editorial 内容翻译为用户选择的语言。
- 支持原文与翻译对照查看。
- 支持翻译缓存。
- 支持翻译语言选择。

验收标准：

- 翻译结果在 2 秒内返回。
- 翻译结果准确。
- 翻译缓存功能正常。
- 翻译语言选择功能正常。

优先级：P0

### FR-012 — Language & Storefront Settings （语言与地区设置）

功能需求：

- 支持选择 Editorial 阅读语言。
- 支持选择 Storefront 地区。
- 支持切换语言及地区后，内容自动更新。
- 支持保存语言及地区设置。

验收标准：

- 语言及地区设置保存后，内容自动更新。
- 切换语言后，内容在 2 秒内更新。
- 切换地区后，内容在 2 秒内更新。

优先级：P0

### FR-013 — Offline & Caching （离线与缓存）

功能需求：

- 支持离线查看已缓存的 Editorial 内容。
- 支持缓存专辑 / 歌单详情页。
- 支持缓存翻译结果。
- 支持清除缓存。

验收标准：

- 无网络时，可查看上次缓存的内容。
- 缓存内容在 7 天内有效。
- 清除缓存后，缓存内容被删除。

优先级：P1

### FR-014 — Sharing （分享）

功能需求：

- 支持分享 Editorial 内容链接。
- 支持分享专辑 / 歌单链接。
- 支持分享到社交媒体。
- 支持复制链接。

验收标准：

- 分享链接可正常打开。
- 分享到社交媒体功能正常。
- 复制链接功能正常。

优先级：P1

### FR-015 — Feed （推荐阅读流）

功能需求：

- 展示推荐阅读流，包含 Editorial 内容卡片。
- 支持按类型筛选（专辑 / 歌单 / 艺人）。
- 支持按语言筛选。
- 支持下拉刷新。
- 支持点击卡片进入详情页。
- 暂定筛选入口。

验收标准：

- 推荐内容与用户语言及地区设置相关。
- 筛选功能正常。
- 下拉刷新后，内容更新。
- 点击卡片后，进入对应详情页。

优先级：P1

> 注：原文第 05 节此处有两张流程图图片，文字无法提取，未包含在本文件中。

### FR-016 — Onboarding （新手引导）

功能需求：

- 首次启动时，展示引导页。
- 引导用户选择语言及地区。
- 引导用户授权 Apple Music。
- 引导用户完成设置。

验收标准：

- 首次启动时，展示引导页。
- 用户完成语言及地区选择后，进入首页。
- 用户授权 Apple Music 后，可播放音乐。
- 用户完成设置后，可正常使用 App。

优先级：P0

### FR-017 — Settings （设置）

功能需求：

- 支持语言设置。
- 支持地区设置。
- 支持阅读设置（字体大小、深色模式）。
- 支持通知设置。
- 支持关于页面。

验收标准：

- 设置保存后，立即生效。
- 阅读设置调整后，内容排版更新。
- 通知设置调整后，通知状态更新。

优先级：P1

### FR-018 — Search History （搜索历史）

功能需求：

- 支持保存搜索历史记录。
- 支持查看搜索历史记录。
- 支持清除搜索历史记录。
- 支持点击历史记录重新搜索。

验收标准：

- 搜索历史最多保存 20 条记录。
- 清除搜索历史后，历史记录被删除。
- 点击历史记录后，重新搜索。

优先级：P2

### FR-019 — Deep Link （深层链接）

功能需求：

- 支持通过深层链接打开专辑 / 歌单详情页。
- 支持通过深层链接打开 Editorial 内容页。
- 支持通过深层链接打开搜索结果页。

验收标准：

- 深层链接可正常打开对应页面。
- 深层链接参数正确。

优先级：P2

### FR-020 — Localization （本地化）

功能需求：

- 支持 App 界面本地化（英文、中文、日文）。
- 支持 Editorial 内容本地化。
- 支持日期及数字格式本地化。

验收标准：

- App 界面语言与系统语言一致。
- Editorial 内容语言与用户设置一致。
- 日期及数字格式与地区设置一致。

优先级：P1

## 06. UI/UX & Visual Design 界面与视觉设计

### 6.1 设计原则

- 简洁、清晰、易用。
- 以内容为核心，减少干扰。
- 遵循 Apple Human Interface Guidelines。
- 支持深色模式。

### 6.2 配色方案

- 主色：Apple Music 红色 (#FA2D48)。
- 背景色：白色 (#FFFFFF) / 深色模式黑色 (#000000)。
- 文字颜色：黑色 (#000000) / 深色模式白色 (#FFFFFF)。
- 次要文字颜色：灰色 (#8E8E93)。

### 6.3 字体

- 系统字体：San Francisco。
- 标题字体大小：20pt。
- 正文字体大小：16pt。
- 次要文字大小：14pt。

### 6.4 界面布局

- 首页：顶部搜索框，下方推荐阅读流。
- 搜索页：顶部搜索框，下方搜索历史及热门搜索。
- 详情页：顶部封面，下方 Editorial 内容。
- 正在听：底部播放控制，上方 Editorial 内容。

### 6.5 交互设计

- 支持手势操作（滑动、点击、长按）。
- 支持下拉刷新。
- 支持上拉加载更多。

### 6.6 无障碍设计

- 支持 VoiceOver。
- 支持动态字体大小。
- 支持高对比度模式。

## 07. Data Model & API Design 数据模型与 API 设计

### 7.1 数据模型

EditorialContent

- id: String
- title: String
- description: String
- content: String
- language: String
- storefront: String
- imageUrl: String
- source: String
- publishedDate: Date
- relatedAlbums: [Album]
- relatedPlaylists: [Playlist]

Album

- id: String
- title: String
- artist: String
- releaseDate: Date
- coverUrl: String
- editorialContent: EditorialContent
- tracks: [Track]

Playlist

- id: String
- title: String
- curator: String
- coverUrl: String
- editorialContent: EditorialContent
- tracks: [Track]

Track

- id: String
- title: String
- artist: String
- duration: Int
- albumId: String

### 7.2 API 设计

Apple Music API

- GET /v1/catalog/{storefront}/albums/{id} — 获取专辑详情
- GET /v1/catalog/{storefront}/playlists/{id} — 获取歌单详情
- GET /v1/catalog/{storefront}/search — 搜索专辑、歌单、艺人及歌曲
- GET /v1/catalog/{storefront}/charts — 获取热门专辑及歌单

翻译 API

- POST /translate — 翻译 Editorial 内容
- GET /translate/languages — 获取支持的翻译语言列表

### 7.3 数据缓存

- 使用 Core Data 或 Realm 存储缓存数据。
- 缓存有效期为 7 天。
- 缓存内容包括：专辑详情、歌单详情、Editorial 内容、翻译结果。

### 7.4 数据同步

- 用户切换语言及地区后，自动重新请求数据。
- 用户下拉刷新后，重新请求数据。

### 7.5 错误处理

- 网络错误时，展示错误提示，并提供重试按钮。
- API 返回错误时，展示错误提示。

### 7.6 性能要求

- 首次请求在 2 秒内返回数据。
- 缓存后，页面打开即可展示上次内容。

### 7.7 安全性

- 使用 HTTPS 进行数据传输。
- 不存储用户敏感信息。

### 7.8 隐私

- 不收集用户个人信息。
- 不追踪用户行为。

## 08. Non-Functional Requirements 非功能需求

### 8.1 性能

- 页面加载时间 ≤ 2 秒。
- 首次请求在 2 秒内返回数据。
- 缓存后，页面打开即可展示上次内容。

### 8.2 可靠性

- 连续 7 天无崩溃。
- 网络错误时，展示错误提示，并提供重试按钮。

### 8.3 可用性

- 支持 iOS 16 及以上版本。
- 支持 iPhone 及 iPad。
- 支持深色模式。
- 支持 VoiceOver。

### 8.4 可维护性

- 代码结构清晰，易于维护。
- 使用 SwiftUI 进行开发。

### 8.5 可扩展性

- 支持新增语言及地区。
- 支持新增内容类型。

### 8.6 安全性

- 使用 HTTPS 进行数据传输。
- 不存储用户敏感信息。
- 遵循 Apple App Store 审核指南。

## 09. Error Handling & Edge Cases 错误处理与边界情况

### 9.1 网络错误

- 无网络时，展示错误提示，并提供重试按钮。
- 网络超时时，展示错误提示，并提供重试按钮。

### 9.2 API 错误

- API 返回 404 时，展示「内容不存在」提示。
- API 返回 500 时，展示「服务器错误」提示，并提供重试按钮。

### 9.3 内容缺失

- 专辑 / 歌单无 Editorial 内容时，展示「暂无介绍」提示。
- 翻译失败时，展示原文，并提供重试按钮。

### 9.4 边界情况

- 搜索结果为空时，展示「未找到相关内容」提示。
- 用户未授权 Apple Music 时，展示授权提示。
- 用户未订阅 Apple Music 时，展示订阅提示，并引导用户订阅。

## 10. Privacy, Legal & Compliance 隐私、法律与合规

### 10.1 隐私

- 不收集用户个人信息。
- 不追踪用户行为。
- 不分享用户数据给第三方。

### 10.2 版权

- 所有 Editorial 内容版权归 Apple Music 所有。
- 不得复制、转载或用于商业用途。
- 展示内容时，需注明来源为 Apple Music。

### 10.3 合规

- 遵循 Apple App Store 审核指南。
- 遵循 Apple Human Interface Guidelines。
- 遵循 GDPR 及相关隐私法规。

### 10.4 数据存储

- 用户数据存储在本地设备。
- 不使用云端存储。

## 11. Risks & Open Questions 风险与未决问题

### 11.1 风险

- Apple Music API 可能存在限制或变更。
- 翻译 API 可能存在费用或限制。
- 不同地区的 Editorial 内容可能存在差异。
- 用户可能对翻译质量不满意。
- App Store 审核可能存在风险。

### 11.2 未决问题

- 是否需要支持 Apple Music 订阅购买功能？
- 是否需要支持用户账号系统？
- 是否需要支持社交功能？
- 翻译 API 选择哪家供应商？
- 是否需要支持更多语言？
- 是否需要支持 iPad 版本？

## 12. Release Plan & Roadmap 发布计划与路线图

### Phase 1 — MVP (v1.0)

- 首页、搜索、详情页、正在听、我的资料库。
- Apple Music 播放功能。
- Editorial 内容展示及翻译功能。
- 语言及地区设置功能。
- 离线缓存功能。

### Phase 2 — v1.1

- 推荐阅读流优化。
- 搜索历史功能。
- 深层链接功能。
- 本地化优化。

### Phase 3 — v1.2

- 社交分享优化。
- 通知功能。
- 更多语言支持。
- iPad 版本支持。

## 13. Appendix 附录

### 13.1 参考资料

- Apple Music API 文档
- Apple MusicKit 文档
- Apple App Store Review Guidelines
- Apple Human Interface Guidelines

### 13.2 术语表

- Editorial — Apple Music 官方编辑内容，包括专辑介绍、歌单描述、艺人故事等。
- Storefront — Apple Music 地区商店（如 US、TW、JP 等），决定内容语言及地区。
- Catalog — Apple Music 音乐目录，包含专辑、歌曲、歌单、艺人等数据。
- MusicKit — Apple 提供的音乐播放及授权框架。
- Editorial Notes — 专辑或歌单的编辑注释。

## 14. Change Log 变更记录

| 版本 | 日期 | 变更内容 |
|---|---|---|
| v1.0 | 2026年12月4日 | 初始版本。 |
| v1.1 | 2026年12月4日 | 新增 03. Target Users & User Stories 目标用户与用户故事。 |
| v1.2 | 2026年12月4日 | 新增 04. Information Architecture & Navigation 信息架构与导航。 |
| v1.3 | 2026年12月4日 | 新增 06. UI/UX & Visual Design 界面与视觉设计、07. Data Model & API Design 数据模型与 API 设计、08. Non-Functional Requirements 非功能需求、09. Error Handling & Edge Cases 错误处理与边界情况、10. Privacy, Legal & Compliance 隐私、法律与合规。 |
| v1.4 | 2026年12月4日 | 新增 11. Risks & Open Questions 风险与未决问题、12. Release Plan & Roadmap 发布计划与路线图、13. Appendix 附录。 |
| v1.5 | 2026年12月4日 | 新增 15. Out of Scope （本版本不做）。 |
| v1.6 | 2026年12月4日 | 新增 05. Functional Requirements 功能需求、14. Change Log 变更记录。 |

## 15. Out of Scope （本版本不做）

- 不提供用户账号系统及云端同步。
- 不提供歌词、音乐播放器核心功能（除 MusicKit 播放外）。
- 不提供社交功能（评论、关注、分享动态）。
- 不提供离线下载音乐。
- 不提供 Apple Music 订阅购买功能。
- 不提供 AI 生成内容。
- 不提供安卓版本。
- 不提供 iPad / macOS 版本。

---

*来源：Notion — Editorial Explorer Product Requirements Document（v1.6，2026年12月4日）。原文第 05 节的两张流程图为图片，无法以文字提取，未包含在本文件中。*
