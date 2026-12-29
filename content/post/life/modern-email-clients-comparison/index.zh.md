---
title: "Modern Email Clients Comparison"
description: 
date: 2026-12-29T20:01:45+08:00
lastmod: 
categories:
    - Life
tags:
    - Email
image: 
math: false
license: 
comments: false
draft: false
build:
    list: always
---

# 现代开源桌面邮件客户端对比

这些客户端均为 2025 ~ 2026 年间涌现的新一代开源、本地优先（Local-first）的轻量化桌面邮件客户端，但在核心协议、底层架构、数据加密与日历支持上分化明显。

---

## 一、 综合维度对比总表

| 客户端 | 开源协议 | 作者 / 归属 | 技术栈 | 本地优先 | 加密存储（本地数据库/凭据） | 初次发布时间 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Flectar** (`github.com/flectar/mail`) | AGPL-3.0 | 公司（西班牙数字工作室 Flectar / Tomás Romero） | Rust + Slint UI + Blitz（无 WebView） | **是** | **仅凭据加密**（系统密钥链）；本地邮件库不加密（官方建议开启全盘加密） | 2026 年 9 月 8 日（版本：0.1.0-alpha.1） |
| **Hyperbox** (`github.com/daedlock/hyperbox`) | GPL-3.0 | 个人（daedlock / Hossam Saraya） | Rust + Qt 6 (QML) + litehtml（无完整浏览器引擎） | **是** | **仅凭据加密**（系统密钥链）；本地 SQLite 邮件库不加密 | 2026 年 11 月 30 日（版本：0.1.0） |
| **Nimbra** (`github.com/nimbra-mail/desktop`) | GPL-3.0+（含应用商店例外条款，早期为 MIT） | 个人 / 小团队（nimbra-mail / Luan Gjokaj 等） | Rust + GPUI（Zed 编辑器同款 GPU 渲染引擎） | **是** | **全库加密**（引擎内置 Encrypted Store 加密数据库 + 系统密钥链） | 2026 年 11 月 26 日（版本：0.1.0） |
| **MailCraft** (`github.com/ZIDAN44/mailcraft`) | MIT / Apache-2.0 双协议 | 个人（Zinadin Zidan） | 纯 Rust + egui（无 WebView，支持编译为纯静态 Wasm 网页版） | **是** | **仅凭据加密**（系统密钥链）；本地缓存文件不加密 | 2026 年 10 月 15 日（版本：0.8.0-test.2） |
| **OpenWren** (`github.com/VinceGHER/openwren`) | Apache-2.0 | 个人（VinceGHER） | Rust + Tauri + React | **是** | **全库加密**（SQLCipher 加密数据库，连同 FTS5 索引均加密 + 系统密钥链） | 2026 年 11 月 13 日（版本：0.1.0） |
| **Regards** (`github.com/lucienPochon/regards`) | MIT / Apache-2.0 双协议 | 个人（Lucien Pochon） | Rust（独立守护进程） + Tauri + React | **是** | **仅凭据加密**（系统密钥链）；本地 SQLite 暂未加密（SQLCipher 处于规划中） | 2026 年 10 月 24 日（版本：0.1.0） |
| **Aerion** (`github.com/hkdb/aerion`) | Apache-2.0 | 个人（hkdb） | Go + Wails + Svelte | **是** | **仅凭据加密**（系统密钥链 / 随机密钥加密凭据，支持 S/MIME 本地加密草稿） | 2026 年 1 月 16 日（版本：0.1.0） |
| **Skim** (`github.com/nikserg/skim`) | MIT | 个人（nikserg） | Rust + Tauri 2 + WebView2（仅限 Windows） | **是** | **仅凭据加密**（Windows 凭据管理器）；本地 SQLite FTS5 数据库不加密 | 2026 年 7 月 13 日（版本：0.1.0） |
| **Pelton** (`github.com/peltonapp/Pelton`) | GPL-3.0 | 个人 / 组织（peltonapp / TRC-Loop） | Go + Wails v3 + Svelte | **是** | **仅凭据加密**（本地 SQLite 明文缓存，但支持服务器草稿加密及 PGP/GPG 端到端加密） | 2026 年 7 月 3 日（版本：1.0.0） |

---

## 二、 协议与日历支持明细表

| 客户端 | Gmail OAuth | Microsoft Graph API | IMAP / SMTP | JMAP | 日历 CalDAV |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Flectar** | **支持（需自填 Client ID）**（默认引导用应用密码，需在设置填入自建 Google OAuth 凭据） | **支持**（内置微软应用注册登录 M365/Outlook） | **支持**（含 POP3） | **支持**（含邮件、日历、联系人及文件） | **支持**（内置完整日历与 CardDAV 联系人） |
| **Hyperbox** | **支持**（自带 OAuth 登录，也支持自定义 Client ID） | **支持**（原生接入 M365，支持自定义 Client ID） | **支持** | **支持**（支持自动发现与 JMAP Push） | **支持**（内置日历与预约链接功能） |
| **Nimbra** | **支持**（标准 OAuth 登录） | **不支持**（通过标准 IMAP/SMTP + 微软 OAuth 登录，无 Graph API） | **支持** | **支持**（支持 JMAP Push，自定义域名需手动填地址） | **不支持**（仅支持在邮件内解析并回复 `.ics` 会议邀请，无内置日历视图） |
| **MailCraft** | **支持（需自填 Client ID）**（通过环境变量注入自建 Google OAuth 凭据） | **支持**（原生支持 Graph API、EWS 及 Microsoft To Do 同步） | **支持**（含 POP3 及离线 `.pst` 读取） | **支持**（支持自动发现及 JMAP Push） | **支持**（内置完整日历、任务及 CardDAV 同步） |
| **OpenWren** | **支持**（标准 OAuth 登录） | **不支持**（通过 IMAP/SMTP + 微软 OAuth 登录） | **支持** | **不支持** | **不支持** |
| **Regards** | **支持**（手写 PKCE 流程接入） | **不支持邮件**（仅用于导入联系人和日历，邮件走 IMAP） | **支持** | **不支持** | **仅导入/邀请**（支持 iCalendar/RSVP 响应及导入，非完整日历客户端） |
| **Aerion** | **支持**（内置 OAuth 2.0） | **不支持**（通过 IMAP/SMTP + 微软 OAuth 登录） | **支持**（含 Stalwart 自定义 OAuth2） | **不支持**（GitHub 仍在排期中） | **实验性支持**（内置实验性日历与 CardDAV 联系人扩展） |
| **Skim** | **支持（次选/需自建）**（官方因测试版配额限制主推应用密码，支持自编译或内置 OAuth） | **不支持**（通过 IMAP/SMTP + 微软 PKCE OAuth 登录） | **支持** | **不支持** | **不支持**（仅支持邮件内 `.ics` 邀请卡片 RSVP 回复） |
| **Pelton** | **支持**（内置 OAuth2） | **不支持**（通过 IMAP/SMTP 接入） | **支持** | **不支持**（虽使用 Stalwart 做 Docker E2E 测试，但客户端暂未支持 JMAP） | **不支持** |

---

## 三、 核心差异与避坑提示

1. **真正实现“本地数据库全盘加密”的只有两款：** 绝大多数客户端（Flectar、Hyperbox、MailCraft 等）仅把密码和 Token 放进操作系统的钥匙串（Keychain），本地缓存的 SQLite 邮件正文是明文存放的；只有 **OpenWren**（明确使用 SQLCipher 全库及索引加密）和 **Nimbra**（底层内置加密存储引擎）实现了本地静态邮件数据库的独立加密。
2. **遥测（Telemetry）默认开启情况：** **Pelton**、**Flectar**、**MailCraft**、**Skim** 均声明零遥测；**Nimbra** 默认有极简的匿名启动计数（可在设置中关闭）；**Hyperbox** 因默认开启 PostHog 使用统计且首次启动无法在添加账号前进入设置关闭，在 Hacker News 社区引发过较明显的隐私争议（需通过启动前设置环境变量 `DO_NOT_TRACK=1` 彻底禁用）。
3. **Gmail OAuth 的审核现状：** 由于 Google 对访问 `https://mail.google.com/` 作用域的第三方客户端强制要求每年进行昂贵的 CASA 安全审计，**Flectar**、**MailCraft** 和 **Skim** 都采取了折中方案——要么引导用户使用“应用专用密码”，要么提供入口让你填入自己在 Google Cloud 免费申请的 `Client ID`。
