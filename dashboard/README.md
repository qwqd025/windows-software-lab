# GitHub Pages 只读工作台

工作台用于展示 Windows 软件市场研究与创意数据库。

## 线上使用
打开：https://qwqd025.github.io/windows-software-lab/

GitHub Pages 从 `main` 分支的 `/(root)` 发布。根目录 `index.html` 会进入 `dashboard/index.html`。

工作台自动读取以下公开 JSON：
- `database/idea-index.json`：软件创意
- `database/competitor-index.json`：竞品资料
- `database/research-index.json`：市场研究

## 功能
支持查看、关键词搜索、类别/状态筛选和基础统计。点击“重新加载仓库数据”可重新读取最新索引。自动读取失败或离线时，可手动选择本地 JSON 文件。

## 数据边界
网页只读取公开仓库文件，不上传、不写回、不持久化正式数据。新增、修改记录必须通过 ChatGPT 网页普通对话与 GitHub 仓库协作完成，并更新索引及 history。

不使用 GitHub Actions、服务器或 API 服务。工作台是静态网页。
