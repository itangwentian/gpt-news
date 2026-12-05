# GPT News · 全球早知道

以日期为主线的个人 AI 新闻日报存档与网站项目。

## 目标

- 每天保存一份完整的 Markdown 日报，尽量保留 ChatGPT 新闻报告的层次、分组、加粗、来源链接等阅读体验。
- 网站首页展示**最新可用日报**；按日期浏览往期内容。
- 内容、网页展示、服务器同步解耦。服务器可通过 Git 拉取更新，也可在未来接入 GitHub Webhook。
- 不依赖数据库即可运行首个版本；未来可增加搜索、索引与结构化元数据。

## 目录约定

```text
gpt-news/
├── content/
│   └── daily/
│       └── YYYY/
│           └── MM/
│               └── YYYY-MM-DD.md      # 每日新闻，一日一文件
├── src/                        # 网站前端源码（由后续开发 AI 实现）
├── server/                     # 服务端 API / 同步任务（由后续开发 AI 实现）
├── scripts/                    # 内容校验、同步、构建等辅助脚本
├── docs/
│   ├── CONTENT_FORMAT.md       # 日报 Markdown 规范
│   └── DEVELOPMENT.md          # 开发与自动化交接说明
└── README.md
```

空目录使用 `.gitkeep` 保留。新闻日期统一使用 **Asia/Shanghai（北京时间）** 的日历日期，若更改时区应统一调整生产和展示端。

## 内容文件

示例路径：`content/daily/2026/12/2026-12-05.md`。文件路径与 front matter 中的 `date` 必须对应。

编辑或新增新闻时，请遵守 [内容规范](docs/CONTENT_FORMAT.md)。

## 同步与部署

预期工作流：

1. ChatGPT 定时任务生成日报。
2. 经**实际验证可用**的自动提交环节将日报写入此仓库对应日期的 Markdown 文件。
3. 服务器定期执行 `git fetch` / `git pull`，或在未来通过带签名校验的 Webhook 收到事件。
4. 网站解析 Markdown，渲染最新日报和历史归档。

**注意：ChatGPT 定时任务的后台 GitHub 写入能力目前尚未验证。** 不能把该流程描述成已完成自动化，也不应让网站直接依赖 ChatGPT 通知内容。优先完成一次实际后台运行测试。

## 开发入口

后续让代码 Agent 先阅读 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)，再实现前端、服务端与同步部署。不要将私人令牌、SSH 私钥或服务器凭证提交到公开仓库。

## 状态

当前只包含目录结构和规范；前端、服务端、自动提交及部署尚未实现。
