# Daily Workbench 插件库

工作台按固定提交读取插件。根目录的 AI 声明包只含数据。采集包由同目录的 plugin.json 和 collector.py 组成。宿主提供 scripts.sync.social.common。采集器向标准输出写入一份 social.posts.v1 JSON。

- ai-writing.wbplugin.json 为内置创作中心提供九步纯文本提示词。
- ai-collab.wbplugin.json 声明协作视图、助手别名、预览条数与分析顺序。
- ai-rework.wbplugin.json 声明本机会话来源、纠正词与只读示例。
- 三个声明包由宿主校验和安装。禁止放入用户记录、路径、凭据和可执行代码。

- x/ 提供指定 X 账号的公开推文和指标。
- xhs/ 提供当前小红书账号的公开笔记和互动。
- .github/workflows/collectors.yml 检查声明包的字段和版本。在公开工作台依赖下验证采集器与发布时间。
- README.md 说明安装与配置。CHANGELOG.md 记录发布内容。
- .gitignore 排除本机凭据、运行数据与缓存。

[PROTOCOL]: Update this header on change, then check AGENTS.md
