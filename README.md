# Gocron Wiki 上传说明

## 问题原因
GitHub Wiki 不支持子目录结构（如 `en/` 和 `zh-CN/`），也不支持中文文件名，这会导致：
- 链接失效
- 页面显示混乱
- 侧边栏目录重复

## 解决方案
已将所有文档扁平化处理：
- 英文文档：`文件名-en.md`（如 `Configuration-en.md`）
- 中文文档：`文件名-zh.md`（如 `Configuration-zh.md`）
- 统一首页：`Home.md`
- 语言首页：`Home-en.md` 和 `Home-zh.md`
- 侧边栏：`_Sidebar.md`

## 上传步骤

1. 进入 gocron.wiki 目录：
```bash
cd gocron.wiki
```

2. 提交所有更改：
```bash
git add .
git commit -m "重构 Wiki 结构：扁平化文件，修复链接"
```

3. 推送到 GitHub：
```bash
git push origin master
```

## 文件清单
- Home.md（主首页）
- Home-en.md（英文首页）
- Home-zh.md（中文首页）
- _Sidebar.md（侧边栏）
- 8个英文文档（*-en.md）
- 8个中文文档（*-zh.md）
