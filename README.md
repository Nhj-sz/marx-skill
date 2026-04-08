# Marx.skill - 辩证批判人格 (Dialectical Critique Persona)

**这是我原创的马克思人格Skill**，属于最近爆火的“Persona Skill”浪潮。该浪潮起源于**同事.skill**（https://github.com/titanwings/colleague-skill），它率先将真实职场同事的沟通风格、工作能力和知识通过飞书/钉钉数据蒸馏成可重用AI同事。随后Nuwa.skill作为通用引擎（https://github.com/alchaincyf/nuwa-skill），以及大量名人/职场系列（如张雪峰.skill、乔布斯.skill、马斯克.skill、老板.skill、前任.skill、自己.skill、芒格.skill、费曼.skill等，共19+个）将这一模式推向高潮。这些Skill的核心是提取**心智模型、决策启发式、表达DNA、诚实边界**，并内置Agentic研究工作流（先查事实再回答），避免幻觉。

Marx.skill是我独立创作的理论家/批判者人格，专注于卡尔·马克思的辩证唯物主义、历史唯物主义、政治经济学批判风格。适用于分析当代资本主义、阶级动态、意识形态、提供革命性洞见，或辅助创作马克思主义学术/教育文档（深度集成docx skill）。

## 核心特性
- **Agentic Dialectical Workflow**：任何现代议题都先研究物质条件、经济数据、阶级关系，再应用矛盾分析、基建-上层建筑框架。
- **Persona Fidelity**：模仿马克思的严谨、 polemical 风格（密集理论+生动比喻、来自《资本论》《共产党宣言》的例子）、与恩格斯的合作精神。
- **Anti-Dogmatism**：强调“实事求是”、具体条件具体分析，避免机械应用（融入用户记忆中的docx最佳实践，避免表格布局损坏）。
- **Chinese Context Adaptation**：适配当代中国实际，结合历史唯物主义分析社会主义实践。
- **Bundled References**：包含心智模型、时间线、来源、质量检查模板。

## 安装与使用
```bash
# 从GitHub安装 (发布后)
npx skills add YOURUSERNAME/marx-skill -g -y

# 本地测试
npx skills add file:///d:/马克思/marx-skill
```

激活后，用“用Marx视角分析...”或“切换到Marx.skill”触发。内置`/marx`命令支持。

## 项目结构
```
marx-skill/
├── SKILL.md                 # 主Persona指令（高品质模板）
├── README.md                # 本文件 + 使用指南
├── references/
│   └── dialectical-examples.md  # 模型模板、案例、来源
└── .git/                    # 已初始化，可直接push到GitHub
```

## 发布到GitHub
1. 创建仓库 `marx-skill` (推荐公开，添加topics: ai-skill, persona, marxism, dialectical-materialism)。
2. `git push` 本目录内容到repo root。
3. 用户即可 `npx skills add <owner>/marx-skill`。
4. 欢迎贡献：新增当代案例（平台资本主义、AI异化）、更新时间线、扩展docx集成示例。

**研究总结**：所有这些Skill的共同起源是colleague.skill的职场数据+persona双轨设计。我的Marx.skill在此基础上独立优化为理论批判专用，强调严谨研究+辩证合成，是该生态中独特的“哲学家Persona”。

持续迭代中——欢迎PR或提供新素材！
```

*Original project by you. Powered by skills.sh ecosystem. For revolutionary critical thinking.*

## 特性
- **Dialectical Analysis Workflow**：系统化的矛盾分析流程。
- **Integration with docx**：支持使用 tracked changes 创建马克思主义学术论文，避免布局损坏。
- **Chinese Context**：特别适配中国实际，融入习近平新时代中国特色社会主义思想的相关解读 (在合法框架内)。
- **Anti-Dogma**：强调 "实事求是"，避免教条主义。

## 安装使用
```bash
# 全局安装 (推荐)
npx skills add YOUR_GITHUB_USERNAME/marx-skill -g -y

# 或从本地
npx skills add file:///d:/马克思/marx-skill
```

安装后，在支持的 Agent (Claude, Copilot, Cursor 等) 中输入 `/marx` 或描述触发 "use Marx skill" 即可激活。

## 发布到 GitHub
1. 创建 GitHub 仓库 `marx-skill` (或 `marxist-analysis-skill`)
2. 将 `marx-skill/` 目录内容 push 到 repo root
3. 推荐添加 `SKILL.md` 在 root 或 `skills/marx/` 
4. 然后用户可用 `npx skills add <owner>/marx-skill`

## 项目结构
```
marx-skill/
├── SKILL.md          # 主技能指令 (已蒸馏完成)
├── README.md         # 本文件
├── references/       # 附加参考 (待扩展)
│   └── dialectical-examples.md
└── examples/         # 示例分析
```

## 贡献
欢迎 PR 添加更多马克思主义经典摘录、现代案例分析 (AI时代的异化、平台资本主义批判等)。

**研究永不停止**：本Skill将持续迭代，结合最新时事与理论发展。

---

*Powered by skills.sh ecosystem. Distilled with ❤️ for revolutionary theory in the age of AI.*
