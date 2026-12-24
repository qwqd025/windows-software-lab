# GitHub Pages 工作台修复记录

- 日期：2026-12-24
- 类型：工作台入口、数据读取与协作规则修复

## 原因
GitHub Pages 已启用并从 main 根目录发布，但仓库根目录没有首页入口；原工作台仅支持手动选择本地 JSON，无法自动显示仓库数据库。README、manifest、总规则和团队总指挥仍保留禁用 Pages 的旧说明。

## 变更文件
- 新增根目录 `index.html`，作为 Pages 首页入口并跳转到 `dashboard/`。
- 更新 `dashboard/index.html`：自动读取三个公开 JSON 索引，增加重新加载按钮、读取失败提示，保留手动导入备用功能和清除当前页面数据功能。
- 更新 `README.md`、`manifest.json`、`dashboard/README.md`，统一说明 Pages 发布和普通网页对话协作流程。
- 更新 `rules/总规则.md`、`rules/数据管理规则.md`、`ai-team/总指挥.md`，明确 ChatGPT 网页普通对话 + GitHub 仓库规则/专家职责 + 结果写回仓库 + Pages 展示的流程。

## 数据安全
未修改创意、竞品、研究索引和现有档案。网页只读取公开 JSON，不具备写回仓库的功能。未使用 GitHub Actions、服务器或 API 服务。未删除、清空或重命名任何现有文件。

## 验证
- 自动读取路径使用 dashboard 相对路径 `../database/*.json`，适配项目 Pages 子路径。
- 前端保留本地 JSON 手动导入作为备用方案。
- 需要在 GitHub Pages 完成部署后通过浏览器检查线上入口和数据展示；提交本记录时不将线上验证标记为已完成。
