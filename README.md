# 工作1

桌面上的工作目录，已经初始化成 Git 仓库。

## 使用

```
git status               # 看改动
git add -A               # 暂存
git commit -m "说明"     # 提交
git push                 # 推到 GitHub
```

## 首次推送到 GitHub（还没做）

先在 GitHub 上建一个空仓库 `work-1`（不要勾选 README / .gitignore / license），然后用 SSH：

```
git remote add origin git@github.com:<你的用户名>/work-1.git
git branch -M main
git push -u origin main
```

用 SSH 之前，要把 `C:\Users\FLL\.ssh\id_ed25519.pub` 的内容贴到
GitHub → Settings → SSH and GPG keys → New SSH key，然后 `ssh -T git@github.com` 应显示
`Hi <用户名>! You've successfully authenticated`。

用 HTTPS + Personal Access Token 也可以：

```
git remote add origin https://github.com/<你的用户名>/work-1.git
git push -u origin main     # 用户名填 GitHub 账号，密码填 PAT
```
