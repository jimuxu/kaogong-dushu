# 架构设计（草案 v0.1）

> 目标：小资源自托管（NAS / 迷你主机 / 旧电脑），Docker 一键起，手机/平板/网页一致体验，数据可备份到 WebDAV，支持多人与学习小组。

## 1. 总体结构

```text
┌────────────────────────────── 客户端 ──────────────────────────────┐
│  PWA（电脑 / 手机 / iPad 双栏）   Android 壳（可选，Capacitor）      │
└───────────────────────────────┬────────────────────────────────────┘
                                │ HTTPS（Lucky / Caddy 反代，可选 STUN 公网）
┌───────────────────────────────▼────────────────────────────────────┐
│                      Docker Compose（单机）                         │
│                                                                    │
│  ┌──────────────┐   ┌──────────────┐   ┌────────────────────────┐  │
│  │  Web + API   │──▶│   SQLite     │◀──│  备份任务               │  │
│  │  FastAPI或   │   │  data.db     │   │  sqlite3 .backup       │  │
│  │  Node 核心   │   │  (WAL)       │   │  → WebDAV / 本地快照    │  │
│  └──────┬───────┘   └──────────────┘   └───────────┬────────────┘  │
│         │                                          │               │
│         ├──▶ AI Gateway（OpenAI 兼容）─────▶ DeepSeek / 通义 / Ollama │
│         ├──▶ 督学面板 sidecar（读库 / 统计 API）                      │
│         └──▶ 通知任务（Webhook → tuisong / QQ / TG / 邮箱 / 微信）    │
└────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
                    WebDAV（备份 / 迁移包 / 错题卷 PDF）
```

## 2. 组件职责

### 2.1 核心服务（Web + API）

- 账号与鉴权：注册/登录、会话/Token、游客模式；小组邀请码。
- 题库：只读题库 + 用户导入题库；模块树、考点标签、试卷结构。
- 刷题与判分：客观题判分、主观题保存草稿；答题卡与计时。
- 学习记录：作答流水、错题本、收藏、笔记、SM-2 排程、打卡。
- 统计：每日/每周、模块正确率、薄弱点、热力图。
- 设置：每日目标、考试倒计时目标、AI 配置、通知配置。
- 导出：错题卷 PDF / Markdown / 数据快照。

> 底座选项：复用 `wookat/daan` 或 `ERRRC/kaogong-shuati` 的核心（见 `docs/ECOSYSTEM.md`），本仓库提供整合层与督学/备份/通知扩展；若最终选择 fork，会保留上游 LICENSE 与版权声明。 

### 2.2 督学面板 Sidecar（本项目特色）

- 只读访问核心 SQLite（或核心 API），定时聚合：
  - 成员今日题量 / 正确率 / 学习时长 / 连续打卡；
  - 小组周榜、薄弱模块对比；
  - 目标倒计时（国考 / 省考 / 事业单位）。
- 暴露只读页面和 JSON API；支持学习小组邀请与隐私开关（成员可决定是否共享）。
- 通过通知任务发送每日早报 / 晚报 / 周报，可 @ 未打卡成员。
- 设计原则：**数据最小化、互相可见范围可控、不制造焦虑**（用“今日目标完成度”而非单纯排名）。

### 2.3 AI Gateway

- 统一 OpenAI 兼容协议（`base_url` + `api_key` + `model`），可接 DeepSeek、通义、GLM、OpenAI、Ollama。
- 预设智能体：
  1. **行测解析**：考点 → 正确项思路 → 错误项排除 → 技巧/易错坑；
  2. **申论/综应批改**：按题干分值提取采分点，逐条对照给定材料评分 + 修改建议 + 范文片段；
  3. **错题追问**：基于原题 + 用户选项 + 解析对话；
  4. **学习顾问**：输入近 N 天做题数据，输出薄弱项与下一步计划；
  5. **题目清洗**：导入题库时把杂乱文本/OCR 内容拆分结构化。
- 所有 Prompt、评测样例与失败回退策略纳入版本管理；未配置 Key 时功能隐藏/降级，不影响刷题。

### 2.4 WebDAV 同步与备份策略

**不建议**把在线 SQLite 直接放到 WebDAV 挂载目录。推荐：

```text
*/10 min 或每日： sqlite3 data.db ".backup '/tmp/data-$(date).db'"
                → gzip → rclone copy / curl PUT 到 WebDAV /kaogong-dushu/backups/
                → 本地保留最近 N 份，WebDAV 保留 30 天
每日：           错题卷 PDF、申论草稿、统计报告 → WebDAV /reports/
换机恢复：       下载最近备份 → 校验 sha256 → 放入数据卷 → 启动
```

- 多端实时同步依靠中心服务与账号，不依赖 WebDAV；
- WebDAV 用于备份、恢复、迁移包与团队共享资料，避免冲突和锁库；
- 多实例双向同步（离线场景）列为探索项：通过导出的用户快照（非裸 SQLite）在 WebDAV 交换并按时间戳合并，需解决冲突。

### 2.5 题库与数据模型（草案）

```text
users(id, username, password_hash, created_at)
groups(id, name, invite_code, owner_id)
group_members(group_id, user_id, share_progress)
questions(id, source, module, subtype, stem, options_json, answer, analysis, difficulty, exam_tags)
papers(id, name, province, year, exam_type, question_ids_json)
attempts(id, user_id, question_id, chosen, correct, mode, duration_ms, created_at)
wrong_book(user_id, question_id, wrong_count, ease, interval_days, due_at, last_result, note)
favorites(user_id, question_id, created_at)
notes(id, user_id, question_id, content, updated_at)
goals(user_id, exam_name, exam_date)
settings(user_id, daily_target, ai_config_encrypted, notify_config)
```

### 2.6 部署拓扑建议

- 单机 Docker Compose：`web`、`backup`、`supervisor`、`notifier`；数据卷 `kaogong-data:/data`。
- 对外：本机 Nginx/Caddy 或已有 Lucky 反代（HTTPS），PWA 需要 HTTPS（或 localhost）才能安装到主屏。
- 通知：复用已有通知网关（例如 `tuisong`）的 Webhook，不强制绑定单一渠道。
- 资源基线：2C/2G 可运行；题库图片建议按需加载/独立卷。

## 3. 安全与隐私

- 密码使用 bcrypt/argon2；管理接口独立鉴权；
- AI Key 在服务端加密存储或仅保存于客户端；支持完全不启用 AI；
- 学习小组内数据只读共享、可随时退出/关闭共享；
- 不在日志中输出题目隐私、Token、Key；
- 备份文件可选加密后上传 WebDAV。
