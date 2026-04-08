# Marx Skill (马克思主义 Skill)

这是从最近热门的**女娲 (Nuwa) Skill** 蒸馏而来的马克思主义分析 Skill。

## 起源与蒸馏过程
- **Nuwa Skill**：代表创造与修补 (中国神话中女娲造人补天)，对应AI生成式、创造性任务的热门Skill。
- **Marx Distillation**：将创造力转化为批判性、革命性的辩证分析能力。Nuwa "补天" -> Marx "改造世界" (《关于费尔巴哈的提纲》)。
- 通过研究 skills.sh 排行榜 (find-skills, frontend-design, docx, agent-customization 等)、CLI 工具、用户记忆 (docx Word COM 注意事项) 和马克思主义经典，提炼出此Skill。
- 专注于历史唯物主义、辩证法、阶级分析、政治经济学批判，适用于学术、时事分析、教育文档创作。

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
