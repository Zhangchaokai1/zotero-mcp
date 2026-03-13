# Fork 改动说明

本仓库基于原项目 [cookjohn/zotero-mcp](https://github.com/cookjohn/zotero-mcp) 进行调整。

## 核心增强

### 1. 创建条目时支持 `collectionKeys`

原版在创建条目时，无法稳定把新条目直接放入指定 Zotero 分类。

本版本补充后，可以在创建条目时直接指定：

- `collectionKeys`

从而让大模型把条目直接存入目标文件夹。

### 2. 支持 `create_from_url`

本版本补充了：

- `write_item`
- `action = "create_from_url"`

这样大模型可以直接给一个 URL，让 Zotero 创建条目。

### 3. URL 导入优先使用 translator 识别

对于论文页、出版社摘要页、arXiv 页面、会议页面等，本版本会优先尝试使用 Zotero translator 自动识别条目类型。

识别成功时，尽量保留为：

- `journalArticle`
- `conferencePaper`
- `preprint`
- `webpage`

等更合理的条目类型。

### 4. translator 失败时回退为 `webpage`

如果页面无法被 translator 正确识别，本版本不会直接失败，而是回退为普通网页条目，保证资料至少可以被归档。

## 这版改动解决了什么问题

这版主要解决的是：

- 大模型搜到网页后，无法直接入库
- 创建条目后，无法直接进入目标 Zotero 分类
- 从 URL 导入时，条目类型识别不稳定

现在的工作流可以变成：

1. 大模型搜索相关网页或论文
2. 直接把 URL 存入 Zotero
3. 直接归档到指定 collection
4. 后续再用于写作、引用或 Word 插入

## 配套项目

如果还需要把这些 Zotero 条目进一步插入 Word 原生动态引文，可以配合使用：

- [zotero-word-mcp](https://github.com/Zhangchaokai1/zotero-word-mcp)
