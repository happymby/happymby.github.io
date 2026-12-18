# 秦鑫兴 · 个人主页

单文件静态站点（`index.html`，约 24 KB），无构建、无外部依赖、无追踪脚本。

## 上线到 GitHub Pages（约 5 分钟）

### 1. 注册 / 登录 GitHub
https://github.com/signup

### 2. 新建仓库
- 仓库名**必须**为 `<你的用户名>.github.io`
  例：用户名 `qinxinxing` → 仓库 `qinxinxing.github.io`
- 设为 **Public**
- 不要勾选 "Add a README file"

### 3. 上传三个文件
网页版最快：
1. 进入仓库 → **Add file → Upload files**
2. 拖入 `index.html`、`.nojekyll`、`README.md`
   （`.nojekyll` 是空文件，Windows 资源管理器默认隐藏以点开头的文件，
   可在地址栏输入完整路径 `...\personal-site\.nojekyll` 再拖入；或见下方 Git 方式）
3. **Commit changes**

### 4. 开启 Pages
仓库 → **Settings → Pages**
- Source: `Deploy from a branch`
- Branch: `main`，目录 `/ (root)`
- **Save**

### 5. 访问
等 1–2 分钟，打开：
```
https://<你的用户名>.github.io
```

### 6. 填进 OpenReview（可选）
Profile → Homepage 填上面的网址。**留空也完全不影响投稿。**

---

## 用 Git 上传（若已装 Git）

```bash
cd personal-site
git init
git add index.html .nojekyll README.md
git commit -m "personal homepage"
git branch -M main
git remote add origin https://github.com/<用户名>/<用户名>.github.io.git
git push -u origin main
```

## 本地预览
双击 `index.html` 即可，无需服务器。

## 维护提示
- 修改后重新 commit 即可，Pages 会在一分钟内自动更新。
- `.nojekyll` 必须保留，否则 GitHub 的 Jekyll 处理会忽略部分文件。
- 若仓库名不是 `<用户名>.github.io`，网址会变成
  `https://<用户名>.github.io/<仓库名>/`，也能用，只是不好看。

## 内容说明
站内所有事实性陈述（年级、排名、奖学金、竞赛、科研经历）均来自作者本人提供的材料；
技能程度按「可独立完成 / 学习中 / 尚未接触」三档如实标注，不写无法兑现的「精通」。
