# Meshmo Universe · meshmo-web

一个 GitHub Pages 仓库，收藏单文件 HTML5 网页、小游戏与互动工具。

## 本地打开
解压 ZIP 后，双击 `index.html` 即可在浏览器中浏览总导航。无需服务器、安装或联网。初始的 12 个项目卡片都是拟迁移项目，仅用于规划，未包含对应项目 HTML，不会生成无效链接。

## 零命令行部署

### 1. 创建仓库
在 GitHub 登录后打开 https://github.com/new 。
- Repository name：`meshmo-web`
- Visibility：Public（公开）
- 建议勾选 Add a README file，创建后确保有 main 分支。
- 点击 Create repository。

### 2. 上传文件
先解压 ZIP。进入解压后的 `meshmo-web` 文件夹，选中**其中的内容**（index.html、README.md 与九个分类文件夹），不要直接上传 ZIP 或再套一层 meshmo-web 目录。
在 GitHub 仓库的 Code 页面选择 Add file → Upload files，将这些文件和文件夹拖到上传区域。
在支持文件夹拖拽的桌面浏览器中，GitHub 会保留目录结构；如果浏览器无法上传文件夹，可在 Code 页面选择 Add file → Create new file，在文件名处填写 `games/README.md` 等含斜线的路径来创建各目录，再逐个进入目录上传文件。
如果创建时已有 README，可用包中的 README 覆盖或手动更新。
确认仓库首页能直接看到 index.html 和九个目录，然后点击 Commit changes。
每个目录附一个 README.md，因此即使暂时没有项目也能保留目录。GitHub 不会保存空文件夹。

### 3. 打开 GitHub Pages
仓库 Settings → Pages → Build and deployment → Source 选择 Deploy from a branch。
Branch 选择 main，文件夹选择 /(root)，点击 Save。
等部署完成，在同一页面查看实际访问地址，通常为：
`https://你的GitHub用户名.github.io/meshmo-web/`
若尚未出现链接，请等待部署完成，并查看仓库 Actions 页面是否有失败的部署。
官方指南：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
文件上传指南：https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository

## 如何添加作品（只需上传 + 编辑清单）
例：发布 English Brain。
1. 进入仓库的 languages 目录，选择 Add file → Upload files，将文件命名为 english-brain.html 并上传，提交变更。
2. 等 Pages 部署完成，先直接访问 `https://你的GitHub用户名.github.io/meshmo-web/languages/english-brain.html`，确认项目可以打开并正确加载资源。
3. 回到仓库根目录，打开 index.html，点击铅笔编辑按钮。找到代码中「统一项目清单」下方 English Brain 记录，将该项的 `status:"planned"` 改为 `status:"ready"`，再次 Commit changes。
4. 重新打开总导航，确认作品显示「已上线」并可打开。

添加全新项目时，在 PROJECTS 数组的已有记录末尾加逗号，并添加例如以下记录（请先上传实际文件）：

```js
{title:"我的新作品",category:"games", description:"这是什么作品",path:"games/my-new-project.html",tags:["小游戏"],status:"ready"}
```

- title：作品标题；category：九个目录选一；description：简介；path：实际相对路径；tags：搜索/筛选标签；status：状态。
- planned：筹备中，不链接；draft：草稿，不链接；ready：已确认上线，生成相对路径链接。
- 支持一个目录加文件名，或一个目录、一层项目子目录、文件名（如 games/clisson/index.html）。
- 导航页的上线状态来自清单，不扫描仓库，也不自动探测网络文件。删除或移动已发布作品时，请同步更新路径或先改回 planned，避免失效链接。
- 项目可以跨类别添加标签，但只归入一个主要目录。更新时保留文件名，避免旧链接失效。
- 公开仓库和 Pages 都不适合存放私人日记、凭证、API 密钥或敏感草稿。放入 drafts 也不会自动变成私密。
- HTML、CSS 和 JavaScript 都在 index.html 内。单机工具按需使用 localStorage；如果以后需要多人联机、AI 服务或跨设备同步，需要另外部署后端。

## 文件命名
推荐小写英文 + 短横线：`english-brain.html`。
不要使用空格。共享资源放 assets；有大量独立资源的项目使用一层专属子目录。
保持目录浅，使用相对路径。
