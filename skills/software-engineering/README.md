# 开发工程

**[HaogeTruth](https://haogetruth.com)** · [返回总目录](../../README.md)

把 AI 辅助写代码时最容易出事故的几个环节——改前不看业务背景、自己写自己审有盲区、代码改完文档就过时、同一个坑反复踩——收口成可复用的工程工作流技能。

我是 [浩哥 / @haogetruth](https://x.com/haogetruth)。`haoge-skills` 聚焦实用的 AI 应用工作流，开发工程是其中最核心的研发质量模块。这套流程最初是我自己在多仓、多 Agent 并行开发里反复踩坑磨出来的，涵盖**代码契约检查**、**业务红线锚定**和**文档/清单持续演进**三个层面，不绑定特定工具，拿去就能套进自己的项目里。

## 这一组做什么

如果你已经在用 Claude Code、Codex、Cursor、Antigravity 等 AI 编程工具写代码，但经常遇到下面这些问题，这一组就是为你准备的：

- AI 在当前对话里改了半天，自己复核时因为“确认偏误”漏掉明显逻辑 Bug；
- AI 改代码只看局部语法，不顾仓库既有的业务红线、模块边界或刚合并的他人提交；
- 项目文档写完两周就和真实代码脱节，下次新开对话 AI 又按旧文档乱改；
- 线上踩过一次的坑，换个新会话 AI 又原样踩一遍。

## 选哪个

| 技能 | 名称 | 适用场景 |
|---|---|---|
| [开发盲审：代码契约与业务红线双轨审查](hgs-blind-code-review/SKILL.md) | `hgs-blind-code-review` | 代码/脚本/配置合并前 4 层盲审、`AGENT_CONTEXT.md` 1 页纸业务不变量防过时门禁、`REVIEW_CHECKLIST.md` 踩坑反哺闭环 |

## 核心设计（三层闭环）

1. **代码层（4 层盲审）**：Layer 0 风险分流（纯问答免审，高危动作人工门禁）→ Layer 1 确定性检查先行（lint / typecheck / 单测全绿）→ Layer 2 全新空白上下文只读白盒盲审（屏蔽试错记忆，只喂最小 4 件套，按风险分档模型强度）→ Layer 3 低误报 Blocker 过滤与最多 2 轮自愈。
2. **业务层（改前必读 + 审前必读）**：每个仓库根目录放一页纸 `AGENT_CONTEXT.md`，写清定位、模块地图、绝不能碰的红线和验收命令，改代码与审代码共同对齐同一份真相。
3. **持续更新层（防过时 + 反哺）**：凡改动涉及结构性变化但没同步更新 `AGENT_CONTEXT.md`，盲审直接判 `BLOCKER` 打回；每次漏过真实 Bug，往 `REVIEW_CHECKLIST.md` 补 1 条防呆规则，永久免疫。

## 直接用

### 方式一：给现有改动做一次合并前盲审

下载 [`SKILL.md`](hgs-blind-code-review/SKILL.md)，放入你的 AI 编程工具或对话中，发送：

> 请按 `hgs-blind-code-review` 的流程，对当前分支改动执行 Layer 1 检查与空白上下文盲审。

如果你的工具支持子代理（如 Antigravity / Claude Code / Codex），AI 会自动拉起一个全新空白、严格只读的审稿子代理；如果不支持子代理，AI 会按内置模板生成现成的最小 4 件套提示词，你直接复制进一个新对话窗口即可完成盲审。

### 方式二：3 步为你的仓库冷启动这套护栏

1. 让 AI 读取本技能里的 `AGENT_CONTEXT.md` 模板，结合你当前仓库目录，生成一份 **1 页纸不变量文档** 放到仓库根目录；
2. 把内置的 `REVIEW_CHECKLIST.md` 起步清单落盘到仓库或团队公共配置目录；
3. 以后每次准备合入 `main` 前，调用 `hgs-blind-code-review` 跑完 4 层盲审，再合并推送。

## 下载与安装

到 [最新下载页](https://github.com/haogetruth/haoge-skills/releases/latest) 下载独立 ZIP（`hgs-blind-code-review`），内含同名技能目录、`SKILL.md` 和 `LICENSE`，按你用的工具导入即可。

支持技能安装的工具，也可以直接指向下面路径：

```text
skills/software-engineering/hgs-blind-code-review
```

例如在 Codex 使用 skill-installer 时：

```text
请使用 skill-installer，从 https://github.com/haogetruth/haoge-skills 安装 skills/software-engineering/hgs-blind-code-review。
```

## 注意事项

- 本技能只提供审查流程、提示词模板与文档规范，不会主动联网上传你的代码，也不要求绑定特定云服务或模型。
- 往自己仓库提交 `AGENT_CONTEXT.md` 和 `REVIEW_CHECKLIST.md` 时，请勿写入真实密码、API Key、私有 Webhook URL 或个人账户凭据。

作者：**浩哥**（[HaogeTruth](https://haogetruth.com)）· 官网：[haogetruth.com](https://haogetruth.com) · X：[@haogetruth](https://x.com/haogetruth)

技能指令与文档采用 [CC BY-NC 4.0](../../LICENSE) 许可：个人日常开发与学习免费使用和修改，仅禁止未经授权直接打包商用。使用中遇到问题，欢迎到 [Issues](https://github.com/haogetruth/haoge-skills/issues) 留言，请勿上传私密信息。
