# Publishing

本仓库已经按 Agent Skill 的形式组织，可以直接推送到 GitHub。

## 推送到已有 GitHub 仓库

在仓库根目录执行：

```bash
git remote add origin <github-repo-url>
git push -u origin main
```

示例：

```bash
git remote add origin https://github.com/<owner>/geo-agent-skill.git
git push -u origin main
```

## 更新后再次推送

```bash
git add .
git commit -m "Update GEO agent skill"
git push
```

