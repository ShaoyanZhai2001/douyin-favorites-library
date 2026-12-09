# Douyin Favorites Library

**把收藏变成找得到、看得懂、用得上的个人视频资料库。**

收藏夹越积越长，真正需要某个教程、灵感或生活建议时，却很难想起它在哪条视频里。Douyin Favorites Library 是一份基于开放 `SKILL.md` 格式的 Agent Skill：它借助抖音官方 `douyin-open-cli` 整理你自己的收藏，生成带原链接的本地清单，让“先收藏再说”变成之后真的找得回来。核心工作流不绑定单一模型，可安装到支持 Agent Skills 的多个编程 Agent。

> 非抖音或字节跳动官方项目，与其没有隶属或背书关系。项目不会下载视频或音频。

## 能做什么

- **完整盘点收藏**：按官方接口游标逐页同步；把收藏 ID、作品详情和不可读记录合并去重，保存检查点，支持中断后续跑。只有接口确认末页后才报告全量完成。
- **快速理解每条内容**：优先使用 CLI 提供的作品文本；没有文本时，根据收藏文案做简短概括，并注明依据。没有可读内容时只保留 ID 和链接，不猜视频讲了什么。
- **按以后会搜索的主题分类**：支持主类别、子主题和多标签，例如把编程教程、减脂建议、食谱或旅行攻略分别收好；分类用于回找，不强行套一张固定目录。
- **找出各类高赞作品**：用户需要时，按官方接口明确返回的点赞数字段生成每类 Top N。点赞数缺失就不纳入排序，也不会用评论数、收藏数等指标代替。
- **建立可回看的索引**：保留标题、分类、短摘要、点赞数（可用时）和原作品链接；需要制定观看计划时，另给少量、符合用户目标的“接下来看看”，不要求把几百条收藏逐条重看。
- **保留不完整数据**：平台过滤或只返回 ID 的作品仍进入清单，统计覆盖率并单独标出，方便之后回到抖音核对。

## 工作方式

```mermaid
flowchart LR
    A[官方 CLI 分页读取收藏] --> B[合并 ID、去重、保存检查点]
    B --> C{有可用作品文本吗？}
    C -->|有| D[简短概括与灵活分类]
    C -->|没有| E[保留 ID 与原链接]
    D --> F[本地 Markdown / JSON 索引]
    E --> F
    F --> G[搜索、按类别浏览、可选高赞榜]
```

默认只读取用户本人授权账号的收藏，并在本地生成资料库。Skill 不会自动移除收藏、发布内容、评论、私信或把账号数据发送到第三方。

## 使用示例

- “把我的抖音收藏全量整理成资料库，完成后告诉我总数和无法读取的数量。”
- “从收藏里找出适合减脂入门的内容，按有证据的文案做摘要，别替视频补内容。”
- “列出编程类别点赞数最高的 5 条，附原链接，并标明统计日期。”
- “我今晚只有 20 分钟，给我 3 条最值得回看的收藏，并解释为什么选它们。”

## 安装

### 支持的 Agent

核心包使用 `SKILL.md` 和相对路径 references，不绑定特定模型 API。以下产品的官方文档说明支持这种目录式 Skill 或 `SKILL.md`：

| Agent | 安装方式 | 手动调用 | 官方说明 |
|---|---|---|---|
| Codex | 用户级或项目级 `.agents/skills/` | `$douyin-favorites-library` | [OpenAI Skills 文档](https://developers.openai.com/plugins/concepts/skills) |
| Gemini CLI | `~/.agents/skills/`；也可用 `gemini skills install` | 自动发现；用自然语言点名 Skill | [Gemini CLI Agent Skills](https://geminicli.com/docs/cli/skills/) |
| Qwen Code | `~/.agents/skills/` 或项目 `.agents/skills/` | `/douyin-favorites-library` | [Qwen Code Agent Skills](https://github.com/QwenLM/qwen-code/blob/main/docs/users/features/skills.md) |
| Kimi Code CLI | `~/.agents/skills/` 或项目 `.agents/skills/` | `/skill:douyin-favorites-library` | [Kimi Code Agent Skills](https://www.kimi.com/code/docs/en/kimi-code-cli/customization/skills.html) |
| TRAE | 在 Settings → Rule & Skills → Skills 中导入 | 导入后直接描述任务 | [TRAE Skills 指南](https://www.trae.ai/blog/trae_tutorial_0115) |

`agents/openai.yaml` 只提供 Codex 界面元数据；其他 Agent 可以忽略它，读取同一份 `SKILL.md` 和 references。这里的 Gemini 支持指 **Gemini CLI**，不代表 Gemini 网页聊天产品自动加载本地 Skill。

### 安装步骤

1. 按[抖音官方 CLI 安装指南](https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md)安装 `douyin-open-cli` 和随包的 CLI Skill。让所用 Agent 能访问同一 CLI、用户本地文件和已授权的登录状态。
2. 对 Codex、Gemini CLI、Qwen Code 和 Kimi Code CLI，可将本仓库放入共享用户级目录：

   ```text
   Windows: %USERPROFILE%\.agents\skills\douyin-favorites-library\
   macOS/Linux: ~/.agents/skills/douyin-favorites-library/
   ```

   也可按表中的 Agent 文档安装到各自目录。TRAE 使用其设置界面导入 Skill。
3. 刷新或重启 Agent，按上表的方式调用 Skill，或直接描述要整理的收藏。首次使用时由账号所有者按官方 CLI 流程扫码授权；已有有效登录会复用。

**兼容范围说明：** 官方文档确认了这些产品可发现或导入 `SKILL.md`；收藏同步流程目前在 Codex 环境做过实际运行。其他 Agent 的授权、终端权限、二维码展示和安装菜单因产品不同可能需要各自操作，发布后应逐个补充端到端验证。该 Skill 面向 Agent/CLI 客户端，不保证普通网页聊天窗口能访问本地 CLI 或文件。

## 依赖与限制

- 需要支持 Agent Skills 格式的 Codex（或兼容 Agent）以及抖音官方 CLI。
- 可读文案、作品文本和点赞数由接口决定，可能缺失或被平台过滤。文案摘要不等于完整转录，也不表示视频已被观看。
- CLI 和接口会变化；`references/official-cli.md` 记录的是 `douyin-open-cli` 1.0.12 于 2026-12-08 的观察结果。每次使用都以已安装版本的实时帮助和实际响应为准。

## 仓库结构

- `SKILL.md`：触发条件、工作流程和边界。
- `references/`：CLI 说明、分类词表、大收藏回看策略和设计依据。
- `agents/openai.yaml`：Codex 中显示的名称和默认提示。

## 隐私

收藏清单、作品文案、摘要、检查点和点赞数都属于个人数据，默认保存在本地。仓库 `.gitignore` 会排除常见输出目录和本地运行文件；公开仓库前仍应检查暂存区，确认没有自己的收藏数据或账号信息。

## English overview

Douyin Favorites Library is a portable Agent Skill for turning a large personal favorites list into a local, searchable catalog. The shared `SKILL.md` workflow can be used by Codex, Gemini CLI, Qwen Code, Kimi Code CLI, and TRAE. It paginates through the official CLI, deduplicates and checkpoints IDs, summarizes only text that is actually available, groups works into flexible topics, and can rank each topic by an explicit like-count field. Inaccessible works remain visible as IDs and links instead of receiving invented summaries. The skill does not download media or send account data to third parties by default.

## License

Released under the MIT License. Commercial use, modification, redistribution, and resale are permitted, provided copies or substantial portions retain the copyright and license notice. This applies to everyone, including people distributing commercial forks. The license covers the original materials in this repository; Douyin, ByteDance, and third-party marks or materials remain with their respective owners.
