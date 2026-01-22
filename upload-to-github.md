# 上传到 GitHub 的步骤

## 方法一：网页上传（推荐）

1. 访问 https://github.com/lidong492987680
2. 点击 "New repository" 创建新仓库
3. 仓库名建议：`neon-tetris`
4. 选择 Public，勾选 "Add a README file"
5. 创建仓库后，点击 "uploading an existing file"
6. 拖拽上传 `index.html` 和 `README.md`
7. 提交更改

## 方法二：Git 命令行

```bash
# 1. 在 GitHub 上创建新仓库 neon-tetris

# 2. 在本地执行以下命令
git init
git add .
git commit -m "Initial commit: NEON TETRIS game"
git branch -M main
git remote add origin https://github.com/lidong492987680/neon-tetris.git
git push -u origin main
```

## 启用 GitHub Pages（可选）

上传后可以启用 GitHub Pages 让游戏在线可玩：

1. 进入仓库设置 (Settings)
2. 找到 Pages 选项
3. Source 选择 "Deploy from a branch"
4. Branch 选择 "main"
5. 保存后会生成访问链接

游戏将可以通过以下链接访问：
`https://lidong492987680.github.io/neon-tetris/`