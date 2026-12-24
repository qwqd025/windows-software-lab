# 本地只读工作台

本工作台是本地静态网页，不使用 GitHub Pages、服务器、API 服务或 GitHub Actions。

打开 `index.html`，手动导入以下 JSON 索引：
- `database/idea-index.json`：软件创意
- `database/competitor-index.json`：竞品资料
- `database/research-index.json`：市场研究

支持数据查看、关键词搜索、类别/状态筛选和基础统计。页面只读取当前会话中用户选择的文件，不上传、不写回、不持久化，也不会自动访问整个仓库目录。更新仓库数据后，重新选择对应 JSON 文件即可刷新。

工作台只负责展示。新增、修改、删除记录必须通过 ChatGPT 对话和 GitHub 仓库文件完成。