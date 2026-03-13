# Zotero MCP

本仓库是基于原项目 [cookjohn/zotero-mcp](https://github.com/cookjohn/zotero-mcp) 进行调整和二次开发的发布版本，不是从零开始重写。

原版项目保留了：

- Zotero 插件内集成 MCP Server 的整体架构
- Streamable HTTP 通信方式
- 文献搜索、内容提取、分类浏览、语义搜索、写入操作等核心能力

我发布的这个版本，主要是在原版基础上补充了更适合大模型自动搜集文献的写入能力。

## 本版本新增/调整内容

这版重点增强了让大模型把“搜寻到的网页或论文页面”直接写入 Zotero 的能力，主要包括：

- `write_item` 创建条目时支持 `collectionKeys`
  也就是可以在创建条目的同时，直接放进指定 Zotero 分类
- `write_item` 支持 `action = "create_from_url"`
  可以直接给一个 URL 创建条目
- URL 导入时优先尝试 Zotero translator 自动识别
  能识别期刊论文、会议论文、预印本、网页等时，尽量保留正确条目类型
- 如果 translator 无法识别，则自动回退为 `webpage`

这意味着大模型可以完成这样的工作流：

1. 搜索网页或论文页面
2. 判断是否与你当前写作任务相关
3. 把相关条目直接写入指定 Zotero 分类
4. 后续再配合 `zotero-word-mcp` 插入 Word 原生引文

## 与原版项目的关系

为了避免误解，这里明确说明：

- 原版项目链接：
  [cookjohn/zotero-mcp](https://github.com/cookjohn/zotero-mcp)
- 本仓库是基于原版进行的调整版 / fork 版
- 原版作者和原始架构设计应当被保留和致谢
- 本仓库主要聚焦于 AI 自动搜集资料时的“网页直存 Zotero 分类”能力增强

## 适用场景

这版更适合下面这类工作流：

- 让大模型帮你搜索政策网页、论文摘要页、出版社页面、arXiv 页面
- 把检索结果直接归档到指定 Zotero 文件夹
- 先完成文献搜集，再进一步用于综述、申报书、论文写作

## 相关项目

如果你还需要把 Zotero 条目进一步插入 Word 原生动态引文，可以配合使用：

- [zotero-word-mcp](https://github.com/Zhangchaokai1/zotero-word-mcp)

## 安装

1. 前往本仓库的 [Releases 页面](https://github.com/Zhangchaokai1/zotero-mcp/releases) 下载最新 `.xpi`
2. 在 Zotero 中通过 `工具 -> 附加组件` 安装插件
3. 重启 Zotero
4. 在 `首选项 -> Zotero MCP Plugin` 中启用集成服务器

## 开发

```bash
git clone https://github.com/Zhangchaokai1/zotero-mcp.git
cd zotero-mcp/zotero-mcp-plugin
npm install
npm run build
```

## 说明文档

- 详细的中文使用说明可参考：
  [README-zh.md](README-zh.md)
- 本 fork 的改动说明：
  [FORK_CHANGES.md](FORK_CHANGES.md)
- 发布说明：
  [PUBLISHING.md](PUBLISHING.md)

## License

MIT
