# Publishing

## 1. 创建 GitHub 仓库

先在 GitHub 上创建一个空仓库：

- `zotero-mcp`

不要勾选初始化 README、`.gitignore` 或 License。

## 2. 初始化本地仓库

```powershell
git init
git add .
git commit -m "Initial fork release"
git branch -M main
git remote add origin git@github.com:Zhangchaokai1/zotero-mcp.git
git push -u origin main
```

## 3. 发布插件 Release

在 `zotero-mcp-plugin` 目录内执行：

```powershell
npm install
npm run build
node scripts/prepare-release.js
```

构建产物与更新清单会在：

- `.scaffold/build/`
- `update.json`
- `update-beta.json`

发布 GitHub Release 时，至少上传：

- `zotero-mcp-plugin-<version>.xpi`
- `update.json`

## 4. 本 fork 的额外改动

详见：

- [FORK_CHANGES.md](FORK_CHANGES.md)
