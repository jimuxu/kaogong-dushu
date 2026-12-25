# 考公督学 · Kaogong Dushu

> **自托管的公考备考与学习监督工作台** —— 把刷题、错题、模考、AI 讲题与批改、考试倒计时、多端同步、WebDAV 备份，以及“互相监督、共同进步”的学习小组，装进一个 Docker。

[![Status](https://img.shields.io/badge/status-v0.1%20提案征集-2ea043)](#路线图)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/deploy-Docker%20Compose-2496ed?logo=docker&logoColor=white)](docs/ARCHITECTURE.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Discussions](https://img.shields.io/badge/discussions-open-8250df?logo=github)](https://github.com/jimuxu/kaogong-dushu/discussions)

> 面向国考、省考、选调、事业单位联考/单招；以**陕西**等省份考生为典型场景（行测 / 申论 / 职测 / 公基 / 综应），也适用于通信工程等工科专业、非应届的备考者。

---

## 💡 这个项目想解决什么

备考工具很多，但真正用起来往往是这样的：

- 题库在 A 网站，错题本在 B 软件，申论批改在 C 平台，倒计时靠手机备忘录；
- 手机刷的题，平板上看不到记录；网页端做完的错题，换设备又丢；
- 一个人备考容易懈怠，想找个研友互相监督，只能靠微信对暗号；
- 想知道“我的薄弱模块是什么、今天该刷什么”，只能自己猜；
- 题库、错题、笔记都锁在别人的服务器上，会员到期就白学了。

**考公督学不打算重复造题库。** 我们把已有的开源刷题系统、间隔重复算法和 AI 讲题能力整合起来，在其上补一层真正影响“坚持到上岸”的能力：

1. **一个服务，多端同步**：网页、手机、平板打开浏览器即用，PWA 安装到主屏，进度实时同步；
2. **查漏补缺闭环**：刷题 → 自动判分 → 错题本 → SM-2 间隔复习 → 薄弱考点推荐；
3. **AI 讲题与批改**：行测逐选项解析、申论/综应按采分点批改、错题追问，可完全关闭或接自有模型； 
4. **考试倒计时与计划**：国考、陕西省考、陕西事业单位等多个目标日期，每日目标与学习热力图；
5. **共同进步**：2～N 人的学习小组，队友能看见彼此的今日进度、准确率、连续打卡，可互相推题、留言、发周报；
6. **数据属于你**：Docker 自托管、本地 SQLite，**WebDAV 定时备份 / 换机迁移**，支持导出错题卷 PDF。

---

## ✨ 核心特性规划

| 模块 | 说明 | 状态 |
|---|---|---|
| 刷题引擎 | 行测六大模块、申论、职测、公基、综应；专项 / 随机 / 整卷模考；自动判分与答题卡 | 🟡 设计中 |
| 错题本 & 间隔复习 | 自动收录错题，SM-2 排程到期复习，收藏与错因标签 | 🟡 设计中 |
| 薄弱点诊断 | 模块正确率、考点雷达、每日/每周学习报告、学习热力图 | 🟡 设计中 |
| AI 讲题 & 批改 | OpenAI 兼容接口：行测解析、申论/综应采分点批改、错题追问、变式训练 | 🟡 设计中 |
| 考试倒计时 | 多考试目标倒计时、每日目标题量、日历 | 🟡 设计中 |
| 多端同步 | 网页 PWA + 手机 + 平板响应式（iPad 双栏）；账号登录，服务端实时同步 | 🟡 设计中 |
| 督学 · 共同进步 | 学习小组、今日进度实时可见、排行榜、打卡、互推题与寄语；定时推送提醒 | 🟡 设计中 |
| 通知推送 | Webhook 通知（可对接 tuisong、QQ、Telegram、邮箱、企业微信等） | 🟡 设计中 |
| 题库导入 | PDF / Excel / Markdown / JSONL / 图片 OCR 导入；公开题库一键导入 | 🟡 设计中 |
| WebDAV 同步 | 定时 `sqlite3 .backup` 上传 WebDAV；错题卷 PDF、笔记、题库快照；换机恢复 | 🟡 设计中 |

状态图例：🟢 已实现 · 🟡 设计中 · ⚪ 规划中。本仓库当前为 **v0.1 构想与方案阶段**，欢迎通过 Issue / PR / Discussion 参与共建。

---

## 🏗️ 整体架构（草案）

```mermaid
flowchart LR
    subgraph Clients["多端"]
        W["网页 PWA<br/>电脑 / 手机 / iPad 双栏"]
        A["Android App<br/>(可选封装)"]
        L["学习小组队友"]
    end

    subgraph Server["Docker · 自托管（NAS / 小主机）"]
        RP["Lucky / Caddy 反向代理 + HTTPS"]
        APP["考公督学 Core<br/>FastAPI / Node + SQLite<br/>账号 · 题库 · 刷题 · 错题 · SM-2"]
        AI["AI Gateway<br/>OpenAI 兼容：讲题 / 批改 / 学情"]
        SUP["督学面板 Sidecar<br/>今日进度 · 打卡 · 小组对比"]
        SYNC["备份任务<br/>sqlite3 .backup + rclone"]
        PUSH["通知任务<br/>每日提醒 / 周报"]
    end

    subgraph Storage["存储与外部"]
        DB[("SQLite 数据卷")]
        WEBDAV[("WebDAV<br/>备份 / 迁移包 / 错题卷 PDF")]
        LLM["DeepSeek / 通义 / GLM / Ollama"]
        IM["QQ / Telegram / 邮箱 / 微信"]
    end

    W --> RP
    A --> RP
    L --> RP
    RP --> APP
    APP --> AI
    APP --> DB
    APP --> SUP
    SUP --> PUSH
    AI --> LLM
    SYNC --> DB
    SYNC --> WEBDAV
    PUSH --> IM
```

更完整的模块拆分、数据模型与 WebDAV 策略见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。

> **关于 WebDAV 的定位**：不把正在读写的 SQLite 直接放到 WebDAV 挂载盘上（网络文件系统不可靠，容易锁库/损坏）。本项目采用 **服务端数据卷 + 定时一致性备份到 WebDAV**；多端实时进度由服务端账号同步负责，WebDAV 负责备份、换机迁移、错题卷 PDF 与团队共享资料。

---

## 🧩 与现有开源项目的关系

我们不重复造轮子，优先复用和整合以下项目（各有侧重，感谢所有作者）：

| 项目 | 定位 | 本项目的用法 |
|---|---|---|
| [wookat/daan](https://github.com/wookat/daan) | 16.5 万行测题、609 套真题卷、49 套申论 + AI 批改、iPad 双栏、Docker Compose | 候选主站底座 / 功能参考 |
| [ERRRC/kaogong-shuati](https://github.com/ERRRC/kaogong-shuati) | Node 全栈，行测/申论/事业编综应，5 个 AI 智能体，移动优先 | 候选主站底座 / AI 批改参考 |
| [BigDog2712/kaogong-naoku-re1.0](https://github.com/BigDog2712/kaogong-naoku-re1.0) | 2.75 万行测真题、SM-2、多账号、陪伴模式 | 间隔复习与“陪伴监督”参考 |
| [CHAOYUE116/shangan](https://github.com/CHAOYUE116/shangan) | Android 离线 19.8 万题，行测/职测/公基/申论/综应 | 事业编题库与离线端参考 |
| [nghqqa/tizhou](https://github.com/nghqqa/tizhou) | 目标考试倒计时、AI 讲题、申论评估、PDF 题库导入 | 倒计时与导入能力参考 |
| [ERRRC/xingcezhenti](https://github.com/ERRRC/xingcezhenti) | 2016–2026 国考+省考行测真题 Markdown 库 | 行测题库数据源 |
| [zzcc-nb/gongkao-tiku](https://github.com/zzcc-nb/gongkao-tiku) | 申论 3,852 + 综应 1,034 题库 | 申论/综应题库数据源 |

完整对比与选型记录见 [docs/ECOSYSTEM.md](docs/ECOSYSTEM.md)。

---

## 🗺️ 路线图

| 阶段 | 目标 | 关键产出 |
|---|---|---|
| **Phase 0 · 提案征集（当前）** | 明确需求边界，选定 MVP 底座 | PRD、架构草案、选型结论、贡献者招募 |
| **Phase 1 · 部署原型** | 在 NAS 上跑起可用的刷题 + 同步服务 | Docker Compose、PWA 访问、题库导入、账号同步 |
| **Phase 2 · 督学与 AI** | 把“坚持”和“讲题”补齐 | 学习小组督学面板、考试倒计时、AI 讲题/申论批改、每日推送 |
| **Phase 3 · 数据与生态** | 数据完全属于用户 | WebDAV 定时备份/恢复、错题卷 PDF、题库导入规范、多题库 |
| **v1.0** | 稳定版 | 一键部署、文档完善、测试覆盖、示例题库合规说明 |

详细任务拆分与验收标准见 [docs/ROADMAP.md](docs/ROADMAP.md) 与 [Issues](https://github.com/jimuxu/kaogong-dushu/issues)。

---

## 🤝 如何参与

无论你是**前端、后端、AI Prompt、UI 设计、题库整理、测试**，还是正在备考的**考生**，都欢迎加入：

- 🐛 **提需求 / 报问题**：使用 [Issue 模板](https://github.com/jimuxu/kaogong-dushu/issues/new/choose)
- 💬 **聊想法**：到 [Discussions](https://github.com/jimuxu/kaogong-dushu/discussions) 发起讨论
- 🔧 **贡献代码 / 文档**：先看 [CONTRIBUTING.md](CONTRIBUTING.md)
- 🎯 **不知道从哪开始**：筛选 [`good first issue`](https://github.com/jimuxu/kaogong-dushu/labels/good%20first%20issue) 或 [`help wanted`](https://github.com/jimuxu/kaogong-dushu/labels/help%20wanted)
- ⭐ **点个 Star**：让更多备考的人看到

尤其需要：正在备考**陕西省考 / 国考 / 陕西事业单位**的同学，帮忙校验题库、考情、岗位与使用体验。

---

## ⚖️ 合规与声明

- 本项目代码以 [MIT](LICENSE) 许可开源；**不提供、不分发盗版题库，不附带针对商业题库平台的爬虫**。
- 题库内容版权归原命题机构 / 原整理方所有，仅限个人学习备考使用，请勿商用或二次分发。
- 参见 [docs/COMPLIANCE.md](docs/COMPLIANCE.md) 与 [免责声明](docs/COMPLIANCE.md#免责声明)。

## 📄 许可

[MIT License](LICENSE) © 2026 jimuxu and contributors
