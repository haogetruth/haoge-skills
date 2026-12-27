# haoge-skills

**[Haoge Truth · 浩哥的真话圈](https://x.com/haogetruth)**

[许可：CC BY-NC 4.0](LICENSE)

我是 [浩哥 / @haogetruth](https://x.com/haogetruth)。这里沉淀了我平时高频实战的 **AI 应用 Skills**——覆盖 AI 编程工程护栏、深度研究分析等真实工作流，投资研究只是其中的一个落地场景。把反复踩坑打磨出的框架、质量门禁和具体要求写成独立 skill，每次直接复用，不用重新解释一遍，也能让 AI 的产出更稳定。

你可以搭配自己的 AI Agent 来用。做开发工程时，把代码盲审技能接入你的编程工作流，在合并代码前跑完确定性检查与空白上下文白盒盲审，并持续维护项目业务红线和踩坑反哺清单。

做研究分析时，可以给一个想研究的 idea、想了解的行业，或者一家公司，再把对应的 skill 一起交给 AI，让它按框架查找资料、展开分析。

现在先分享下面这三个，后面还会继续补充更多实用 AI 应用技能。

## 先选你要做的事

### [开发工程](skills/software-engineering/README.md)

已经在用 AI 辅助写代码、改脚本或并行维护多仓项目，希望在合并前建立**代码契约 + 业务红线**双轨盲审、防止项目文档过时和重复踩坑，优先选这一组。

**默认拿到：** 4 层盲审裁决（仅报带实锤触发路径的 `BLOCKER` 或 `VERDICT: PASS`），内置可直接落盘的 1 页纸 `AGENT_CONTEXT.md` 与 `REVIEW_CHECKLIST.md` 模板。

### [研究分析](skills/research-analysis/README.md)

给一个公司名或行业主题，希望 AI 主动查资料、拆商业模式并对比分析，选这一组。

**默认拿到：** 中文 HTML 深度研究报告；行业版另附简短聊天摘要。

![行业深度研究 HTML 报告示例：目录、关键数据与核心结论](docs/hgs-research-analysis-example.png)

*行业研究 HTML 报告示例，展示内容与呈现方式；实际样式可以调整，图中数据和观点不代表最新情况。*

简单说，**用 AI 写代码、希望在合并前做盲审并沉淀业务上下文与防呆清单，选开发工程；有研究想法、希望 AI 查资料做系统分析，选研究分析。**

## 目前有哪些

| 分类 | 技能 | 安装与调用名称 |
|---|---|---|
| 开发工程 | [开发盲审：代码契约与业务红线双轨审查](skills/software-engineering/hgs-blind-code-review/SKILL.md) | `hgs-blind-code-review` |
| 研究分析 | [公司深度研究](skills/research-analysis/hgs-company-deep-research/SKILL.md) | `hgs-company-deep-research` |
| 研究分析 | [行业深度研究](skills/research-analysis/hgs-industry-deep-research/SKILL.md) | `hgs-industry-deep-research` |

每个技能都能单独使用，选你需要的就好，不用全部安装。`hgs-` 是 Haoge Skills 的前缀，两组目录只是方便查找。想看详细用法、核心流程和交付形式，点进对应分类的 README 就行。

## 先试一下

1. 选一个技能，下载对应的 `SKILL.md`。
2. 把文件放进自己的 AI 编程工具或对话里。做代码盲审就说明目标分支/改动范围；做深度研究就写清公司、行业或想研究的问题，有相关资料也可以一起附上。
3. 告诉 AI：“请按这份 SKILL.md 的要求执行”，再说你希望它做什么。

例如：“按开发盲审要求对当前分支改动执行 Layer 1 检查与空白上下文盲审。”或者：“按公司深度研究要求研究【公司与代码】，生成 HTML 报告。”

不一定要先安装才能用。如果平台不支持上传 Markdown，直接粘贴文件全文也行。没有安装技能时，换一个新对话要重新提供文件；支持安装的 AI Agent，也可以安装后反复调用。

能做到哪一步，也取决于你用的 AI：代码盲审在支持子代理的工具里可自动拉起空白只读审稿代理，不支持时可使用内置模板手动粘贴到新对话；深度研究需要能查资料或读取你提供的材料。HTML 报告可以在浏览器里打开，但不会自动变成在线网站。

## 下载与安装

- **只试一个**：打开上面的技能文件，直接下载 `SKILL.md`。
- **长期安装一个**：可直接用工具指向技能路径安装，或前往 [最新下载页](https://github.com/haogetruth/haoge-skills/releases/latest) 获取已打包发布的独立 ZIP（刚新增尚未打 Release 包的技能，请直接下载 `SKILL.md` 或使用 `git clone` / `skill-installer`）。
- **一次下载全部文件**：首页 `Code > Download ZIP`，或 `git clone https://github.com/haogetruth/haoge-skills.git`。

GitHub 自动提供的 `Source code` 是整个仓库，不是单个技能安装包。平时看用法，就看首页和分类 README。

Codex 使用 skill-installer 时，提供仓库地址与具体路径，例如：

```text
请使用 skill-installer，从 https://github.com/haogetruth/haoge-skills 安装 skills/software-engineering/hgs-blind-code-review。
```

不同工具的安装入口和调用方式不一样，按你所用工具的说明操作。两组 README 都列出了各技能的完整路径。

## 输出和署名

开发工程默认输出结构化盲审裁决与配套 Markdown 模板，**默认不附品牌宣传**。

研究分析默认是 HTML 报告，也可指定 Markdown、长文或其他语言。HTML 最后默认有一行低调的 `Powered by @haogetruth`，没有顶部落款、二维码或社群广告；你可以要求去掉这行。它只说明所用技能来源，不代表报告经我审阅或背书。

实际效果取决于你使用的 AI 模型与工具能力，不绑定特定平台或付费终端。

## 反馈与贡献

用了之后觉得流程不够顺手、规则有误报，或者安装时遇到了麻烦，欢迎到 [Issues](https://github.com/haogetruth/haoge-skills/issues) 留言，也欢迎提 Pull Request。告诉我用了哪个技能、原本希望得到什么、实际哪里不对。能用脱敏片段说明的，就不用上传完整源码或报告。

不要在公开 Issue、PR 或提交里放密钥、密码、私人路径、未公开代码或私人账户信息。AI 产出的重要结论与关键数字仍需回查原材料，研究内容不是收益保证，也不是个性化交易建议。

想贡献新技能，可以在对应分类下新建独立目录，入口文件用 `SKILL.md`，同时更新总 README、分类 README 和 `.gitignore` 白名单。不要把私人数据、敏感配置或生成的报告一起提交。

## 作者与支持

作者：**[浩哥 / Haoge Truth](https://x.com/haogetruth)** · [X：@haogetruth](https://x.com/haogetruth) · [小红书：浩哥的真话圈](https://xhslink.cn/o/8LW3ZvQOqWR)

想交流 AI 应用工作流、工程实践与深度研究，可以来 [Discord：浩哥的真话圈](https://discord.gg/QzSrHk3Rsf)。

![浩哥的真话圈 Discord 社群二维码](docs/hgs-discord-community-qr.png)

不关注、不进群，也能照常使用。你用自己的 AI 和材料就好，不需要把账号、密码或 API Key 发给我，也不会自动把任何内容发送到这些平台。商业授权可以通过 [X](https://x.com/haogetruth) 联系我。

## 许可证

技能指令和文档采用 [CC BY-NC 4.0](LICENSE)。在许可允许的非商业用途下，可以使用、修改和分享。对外分享原文或改编版时，请注明 Haoge Truth / 浩哥的真话圈与项目来源，附上许可链接；有修改就说明修改，不要暗示作者为改编内容背书。商业用途需要另外授权。

完整条件以 [Creative Commons 许可正文](https://creativecommons.org/licenses/by-nc/4.0/legalcode) 为准。这个许可不包含第三方材料的版权，也不要求每份生成结果都带品牌。这里是带非商业限制的公开分享，不是允许自由商用的软件开源许可。
