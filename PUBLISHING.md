# 发布到 GitHub

1. 确认 `README.md` 的署名/安装命令为 `FCstalker/wrath-character-porting`。
2. 确认 `LICENSE` 的版权为 `2026 FCstalker`。
3. 在仓库根目录执行：

```bash
git init
git add SKILL.md README.md LICENSE PUBLISHING.md references/
git commit -m "Initial release: wrath-character-porting v1.0.0"
git remote add origin https://github.com/FCstalker/wrath-character-porting.git
git branch -M main
git push -u origin main
```

或使用 GitHub CLI：

```bash
gh repo create FCstalker/wrath-character-porting --public --source=. --remote=origin --push
```

4. 发布前确认仓库中没有游戏资产、`Backups/`、私密源码或本地绝对路径。