# Daily Workbench 插件库

工作台从固定 Git 提交读取清单并校验脚本。每个插件由同目录的 plugin.json 和 collector.py 组成。宿主提供 scripts.sync.social.common。采集器向标准输出写入一份 social.posts.v1 JSON。

- x/ 提供指定 X 账号的公开推文和指标。
- xhs/ 提供当前小红书账号的公开笔记和互动。
- .github/workflows/collectors.yml 在公开工作台依赖下验证采集器与发布时间。
- README.md 说明安装与配置。CHANGELOG.md 记录发布内容。

[PROTOCOL]: Update this header on change, then check AGENTS.md
