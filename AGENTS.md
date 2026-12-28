# Daily Workbench 插件库

工作台按固定提交读取声明包和采集包。选题库由支持对应版本的宿主安装或导入。采集包由同目录的 plugin.json 和 collector.py 组成。宿主提供 scripts.sync.social.common。采集器向标准输出写入一份 social.posts.v1 JSON。

- ai-writing.wbplugin.json 为内置创作中心提供九步纯文本提示词。
- ai-collab.wbplugin.json 声明协作视图、助手别名、预览条数与分析顺序。
- ai-rework.wbplugin.json 声明本机会话来源、纠正词与只读示例。
- workflows.wbplugin.json 定义工作流视图、来源和初始布局。
- 四个声明包由宿主校验和安装。禁止放入用户记录、路径、凭据和可执行代码。
- topics.wbplugin.json 包含版本、HTML 工具页和摘要。工作台校验后隔离运行。

- ai-collab/ 展示协作开关，链接根目录的协作声明包。
- ai-rework/ 展示只读示例，链接根目录的返工声明包。
- ai-writing/ 展示创作中心九步流程，链接根目录的写作声明包。
- topics/ 展示内置关键词示例，说明安装、备份和可选的联网搜索。
- workflows/ 展示视图和来源设置，说明内置版与独立版的切换。
- x/ 提供指定 X 账号的公开推文和指标。
- xhs/ 提供当前小红书账号的公开笔记和互动。
- .github/workflows/collectors.yml 检查声明包、选题库摘要和七个目录的入口。在公开工作台依赖下验证采集器与发布时间。
- README.md 列出七个插件的目录、预览、安装文件和配置方法。
- CHANGELOG.md 记录发布内容。LICENSE 指定 MIT 许可。
- .gitignore 排除本机凭据、运行数据与缓存。

[PROTOCOL]: Update this header on change, then check AGENTS.md
