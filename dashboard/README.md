# 个人工作台

本工作台是本地静态网页，不使用 GitHub Pages，不部署到互联网，不需要服务器或 GitHub Actions。

打开 `index.html`，通过文件选择控件导入仓库中的 `database/software-index.json`、`database/idea-index.json` 和 `database/competitor-index.json`。网页仅在当前浏览器页面读取所选文件，不上传、不持久化、不修改源文件。更新数据库后重新导入即可刷新视图。

注意：浏览器本地文件访问限制意味着首版采用手动选择 JSON 的方式，不会假装能自动读取整个仓库目录。
