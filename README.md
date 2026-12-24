# Windows Software Lab

这是个人 Windows 软件研发中心，使用 ChatGPT 网页普通对话与 GitHub 私有仓库协作。

## 核心约定

- 本仓库是唯一正式数据源；所有软件、创意、竞品、研究和项目记录均以仓库文件为准。
- 仓库必须保持 **Private**。不得启用公开 Pages，不得将本仓库数据复制到公开仓库。
- 不使用 GitHub Actions、自动化云构建、服务器或 API 服务。用户在本地完成拉取、构建和发布。
- ChatGPT 每次开展任务前，先阅读 `manifest.json`、`rules/总规则.md`、相关索引和 `database/history/` 中最近记录。
- 更新采用增量方式；先读取旧文件，再按现有格式更新。未经明确授权不得删除、覆盖或重命名已有记录。
- 不得把 AI 岗位描述成独立运行的后台 Agent；岗位由 ChatGPT 在普通对话中按任务顺序执行。

## 目录

- `rules/`：全局研发和数据规则。
- `ai-team/`：总指挥与专家岗位职责。
- `database/`：软件、创意、竞品索引和记录。
- `research/`：市场研究报告。
- `projects/`：已立项软件的生命周期档案。
- `dashboard/`：本地个人工作台，不部署到公开网站。

## 首次使用

1. 将已有软件清单导入 `database/records/software/`，并维护 `software-index.json`。
2. 先完成历史软件查重，再开展新创意推荐。未导入的历史软件不能视为不存在。
3. 通过 `dashboard/index.html` 打开本地工作台，按页面提示导入 JSON 文件查看统计。
4. 所有正式变更提交到本仓库，并在 `database/history/` 记录变更摘要。

## 数据状态

本仓库刚建立基础结构。历史软件清单、创意、竞品和研究数据尚未导入；索引中的空数据不代表用户没有既有软件。
