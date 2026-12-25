# 参与贡献 · Contributing

谢谢愿意一起把「考公督学」做出来！无论代码、文档、设计、题库整理还是备考体验反馈，都非常需要。

## 从哪里开始

1. 先看 [README](README.md)、[PRD](docs/PRD.md) 与 [路线图](docs/ROADMAP.md)，了解目标与边界。
2. 在 [Issues](https://github.com/jimuxu/kaogong-dushu/issues) 找到你感兴趣的任务；标注 `good first issue` 的适合第一次参与。
3. 想先讨论想法？到 [Discussions](https://github.com/jimuxu/kaogong-dushu/discussions) 发帖。
4. 打算做较大的功能或改动，请先开 Issue 对齐方案，再写代码。

## 贡献类型

- **代码**：后端（Python/Node）、前端（PWA）、移动端壳、AI Gateway、督学面板、备份脚本。
- **AI / 内容**：行测解析与申论/综应批改 Prompt、评测题集、失败案例分析。
- **题库**：合规的公开题库整理、导入格式样例、考情资料（省份/年份/题型/岗位）。
- **设计**：手机/平板/网页界面、图标、交互稿。
- **测试与体验**：跨设备验证、部署踩坑、Bug 复现。
- **文档**：使用手册、部署教程、FAQ、英文翻译。

## 提交 Issue

- 使用仓库的 Issue 模板；写清楚**背景 / 期望 / 现状 / 复现步骤**（Bug）。
- 功能建议说明使用场景（例如：陕西省考 + 非应届工科 + 平板刷题）。
- **不要**在 Issue 里贴完整商业题库内容或你的密保/Token。

## 提交 Pull Request

1. Fork 本仓库并新建分支：`feat/xxx`、`fix/xxx`、`docs/xxx`。
2. 一个 PR 只做一件事，描述里关联相关 Issue（如 `Closes #12`）。
3. 代码能跑再提；涉及界面的改动请附手机/平板截图或说明；涉及脚本请附运行记录。
4. 新增依赖需说明理由；前端/后端请保持零多余依赖，优先标准库。
5. 文档与代码同步更新；提交信息清晰即可（推荐 Conventional Commits：`feat:` / `fix:` / `docs:`）。
6. 不提交 Token、密码、个人信息、带有版权的题库文件。

## 代码与文档约定

- 不绑定单一 AI 供应商，统一走 OpenAI 兼容协议；
- 数据默认本地 SQLite，所有迁移可回滚；
- 新功能默认不强制登录、不强制联网；
- 涉及题库导入/抓取的贡献必须遵守 [docs/COMPLIANCE.md](docs/COMPLIANCE.md)；
- 保持中文文档为主，可附英文摘要。

## 开发环境（预计）

```bash
# 待底座选型完成后补充；当前欢迎协助调研与原型
git clone https://github.com/jimuxu/kaogong-dushu.git
cd kaogong-dushu
```

## 行为准则

请遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。我们是一个互相帮助的备考社区，保持友善、就事论事，不制造焦虑。
