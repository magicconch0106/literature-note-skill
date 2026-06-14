# literature-note · 文献精读笔记生成器

把一篇学术论文转化为一份**可学习、可复述、可迁移**的 Obsidian 文献笔记的 Claude Code / Claude Agent Skill。

它不是泛泛摘要，而是像资深研究助理做研究卡片那样工作，并在此之上叠加一层**学习脚手架**——让笔记不仅告诉你"文章讲了什么"，更帮你"真正读懂、记住、并迁移它的研究方法"。

## 它能做什么

- **自动判型**：纯理论 / 理论建模 / 实证 / 混合四类范式，套用对应模板，不强行套用实证术语。
- **三层产出**：
  1. 复述层——精准提取数字、设定、命题、识别、证据，不编造。
  2. 框架层——刻画研究框架、研究思路、研究设计与现实意义。
  3. 学习层——直觉先行、术语表、关键图表精读、论证逐步拆解、费曼复述与自测。
- **Obsidian-ready**：YAML frontmatter + `##` 结构 + Callout + LaTeX 公式，可直接入库。
- **可迁移**：每篇笔记都收尾于"我可以借鉴什么"（理论/变量/识别/写法/选题）与可复现性评估。

## 相比普通摘要的增量

| 普通摘要 | 本 skill |
|---|---|
| 告诉你结论 | 直觉先行，讲清结论为何成立 |
| 罗列方法名 | 拆解识别逻辑、命门假设、如何排除替代解释 |
| 堆术语 | 术语与记号表 + 通俗解释 |
| 读完即止 | 费曼复述脚本 + 自测题 + 易误解点，主动回忆 |
| 不管能不能复现 | 标注数据/代码可得性与复现难度 |

## 安装

把整个目录复制到 Claude Code 的 skills 目录，目录名即技能名 `literature-note`：

```bash
# Windows (PowerShell)
Copy-Item -Recurse . "$env:USERPROFILE\.claude\skills\literature-note"

# macOS / Linux
cp -r . ~/.claude/skills/literature-note
```

或在仓库内：克隆后将 `literature-note-skill` 内容置于 `~/.claude/skills/literature-note/`（确保 `SKILL.md` 在该目录根部）。

## 使用

在 Claude Code 中提供论文并请求做笔记，例如：

- 「帮我精读这篇论文并做文献笔记」+ 粘贴正文 / PDF 路径
- 「读一下 arXiv:2401.12345 做成文献笔记」
- 「这篇文章做个精读笔记，重点把识别策略讲清楚」

skill 会按流程：取正文 → 判型 → 加载对应模板 + 学习脚手架 → 输出一份完整 Markdown 笔记。

### 配合其它 skill 取正文

- `arxiv`：按 ID / 关键词检索并取 arXiv 论文正文。
- `markitdown`：把 PDF / Office 文件转成 Markdown 文本。
- `web-access`：抓取需要登录或动态渲染的网页正文。

## 目录结构

```
literature-note/
├── SKILL.md                          # 路由 + 角色 + 流程 + 通用区块 + 输出结构
├── README.md
└── references/
    ├── template-pure-theory.md       # 模板 A 纯理论
    ├── template-modeling.md          # 模板 B 理论建模
    ├── template-empirical.md         # 模板 C 实证
    ├── learning-scaffolds.md         # 学习层五大模块（始终加载）
    └── output-skeleton.md            # 完整输出骨架与示例
```

## 设计原则

- **只基于原文**，不补背景、不编造；未涉及处写"本文未涉及"。
- 严格区分【作者结论】与【读者二次提炼/推测】。
- 保留关键具体信息（数字、样本、参数、成立条件）——这是学习的抓手。
- 抓三件高价值的事：谜题/张力、缺口→贡献的逻辑、承重假设。

## 适用领域

经济学、管理学、政治经济学、社会科学等领域的中英文文献。对纯理论、理论建模、实证三类范式均有判型与对应模板。

## 许可

MIT
