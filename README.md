# 赵超课题组网站

基于 Jekyll + GitHub Pages 的课题组主页，仅中文。内容全部放在 `_data/` 的 YAML 文件里，改文字不用碰 HTML。

## 日常维护

| 想改什么 | 改哪个文件 |
|---|---|
| 组名、邮箱、导航、部署地址 | `_config.yml` |
| 团队成员 / 照片 | `_data/members.yml`，照片放 `assets/img/members/` |
| 研究方向 | `_data/research.yml` |
| 论文 | `_data/publications.yml` |
| 数据集与代码 | `_data/datasets.yml` |
| 新闻（最新放最前） | `_data/news.yml` |
| 招生文字 | `join.md` |

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库。想要 `https://<用户名>.github.io` 这种根地址，仓库名叫 `<用户名>.github.io`（组织账号同理）。
2. 本地执行：
   ```bash
   cd group-site
   git init -b main
   git add .
   git commit -m "init group website"
   git remote add origin git@github.com:<用户名>/<仓库名>.git
   git push -u origin main
   ```
3. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`，保存。等待约 1–2 分钟。
4. 如果仓库名不是 `<用户名>.github.io`，把 `_config.yml` 里的 `baseurl` 改成 `/仓库名`。

## 本地预览（可选）

```bash
bundle install
bundle exec jekyll serve
# 打开 http://127.0.0.1:4000
```
