# 开源生态与选型参考

本项目不是从零造题库，而是“整合 + 督学”。以下为调研到的相关开源项目（数据截至 2026-12-25，Star 数会变化），供选型与致谢。

## 候选底座

| 项目 | Star | 技术栈 | 核心能力 | 局限 | 与本项目关系 |
|---|---|---|---|---|---|
| [wookat/daan（答岸）](https://github.com/wookat/daan) | 22 | FastAPI + SQLite + uni-app/PWA + Flutter | 16.5 万行测题、609 套 2012–2026 国考/省考卷、49 套申论 + AI 采分点批改、SM-2 错题本、错题卷 PDF、iPad 双栏、多账号同步、Docker Compose | 事业编公基/综应题库弱；无倒计时与学习小组页；仓库较大 | 候选主站底座 |
| [ERRRC/kaogong-shuati](https://github.com/ERRRC/kaogong-shuati) | 380 | Node ≥22.5 零依赖 + SQLite | 行测六大模块 + 申论 + 综应/事业编题型树；错题本；手机优先 Web + Android(Capacitor)；5 个 AI 智能体（行测解析/申论批改/识图/学习顾问/题目导入）；自定义题库 PDF/Excel/OCR | 无多账号（单 practice.db）；无倒计时/小组；无现成 Dockerfile | 候选主站底座 / AI 批改参考 |
| [BigDog2712/kaogong-naoku-re1.0](https://github.com/BigDog2712/kaogong-naoku-re1.0) | 2（上游 [GongkaoNaoku](https://github.com/jangviktor-web/GongkaoNaoku) 264） | Python 标准库 + SQLite | 27,506 道 2008–2026 行测真题（含陕西 378、国考 2,179）；SM-2；错题本/模考/材料组题/薄弱考点；多账号；**陪伴模式**（互看实时进度、推题、留言）；画笔标注；学习计时 | 仅行测；无申论/事业编；无 AI 批改；无倒计时 | 督学/陪伴与 SM-2 参考 |
| [CHAOYUE116/shangan（上岸）](https://github.com/CHAOYUE116/shangan) | 14 | Android / SQLite | 19.8 万题离线 App：行测/职测/公基/申论/综应；4,632 套卷；按省份/年份/卷型模考；基础测评；AI 讲错题/申论批改 | 仅 Android，无 Web/Docker | 事业编题库与离线端参考 |
| [nghqqa/tizhou（题舟）](https://github.com/nghqqa/tizhou) | 15 | TypeScript / Electron / PWA | 目标考试倒计时；70,368 真题 + 998 行测模考卷 + 3,300+ 申论 + 228 方法文档；AI 助教/申论评估/变式训练；PDF/OCR 导入；薄弱项推荐 | 桌面为主；事业编覆盖弱；公开在线版在第三方服务器 | 倒计时与题库导入参考 |

## 题库与数据

| 项目 | 内容 | 注意 |
|---|---|---|
| [ERRRC/xingcezhenti](https://github.com/ERRRC/xingcezhenti) | 2016–2026 国考+省考行测真题 515 卷 / 58,890 题，Markdown + 本地图片 | 仅个人学习；禁止商用/二次分发 |
| [zzcc-nb/gongkao-tiku](https://github.com/zzcc-nb/gongkao-tiku) | 申论 3,852 题 + 综应 1,034 题（粉笔来源），含答案/答题演示/考点 | 版权归原方；仅个人学习 |
| [Why-com-ui/gongkao-practice.skill](https://github.com/Why-com-ui/gongkao-practice.skill) | AI 出题技能：公基/职测，按考试类型/省份/难度/题型生成；题库标准化脚本 | 是 AI Skill 不是应用 |
| [jiangqiang1996/ai-agent-exam](https://github.com/jiangqiang1996/ai-agent-exam) | 覆盖公务员/事业单位/通信等考试的 7 个 AI 技能：规划/学讲/练复盘/判分/素材/面试/导出 | 是 AI Skill 不是应用 |

## 结论（草案，待社区讨论）

1. **主站底座**优先考虑 `wookat/daan`（功能最全、Docker 现成、多账号 + AI 申论批改 + iPad 双栏）或 `ERRRC/kaogong-shuati`（最贴合事业编题型 + AI 解析 + 移动优先）。
2. **督学/陪伴**参考 `kaogong-naoku-re1.0` 的陪伴模式，做成独立 sidecar，不侵入底座。
3. **倒计时/导入**参考 `tizhou` 与 `kaogong-shuati`。
4. **事业编补全**参考 `shangan` 的题库结构与离线体验，或导入 `zzcc-nb/gongkao-tiku`。
5. **数据层**统一采用 SQLite 单文件 + WebDAV 备份，避免把在线库放网络盘。

> 选型决策请使用 Issue 模板中的「底座选型」或 Discussion 讨论；确定后形成 ADR 存入 `docs/adr/`。
