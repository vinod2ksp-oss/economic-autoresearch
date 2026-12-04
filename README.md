# Economic AutoResearch

**面向经济学研究的 Agent Skill。** 从研究问题出发，将理论建模、经验分析、研究纠偏与学术写作组织为一条连贯的研究流程。

适用于产业组织、数字经济、应用微观经济学及其他机制导向的经济学研究，支持新项目立项、已有研究接续与论文审稿。以研究价值与信息增益为优先，兼顾经济学论证、证据质量与执行效率。

## 核心能力

- **研究设计**：从现实经济问题与最近邻文献出发，建立主体决策、理论机制与可检验命题。
- **自主研究**：按任务需要推进理论推导、数据建设、实证分析与受控实验。
- **根因诊断**：针对数据、变量、模型、识别及任务适配问题，选择最有效的修复路径。
- **理论—证据映射**：将经验结果落实到模型变量、反事实及均衡机制。
- **学术写作**：采用经济学问题驱动的章节结构，支持《经济研究》式中文写作、双语摘要、期刊图表与政策含义。
- **投稿准备**：完成参考文献、承重结论、图表、复现材料与投稿格式核验。

## 研究流程

```mermaid
flowchart TD
    A[研究问题与文献对话] --> B[理论模型与研究设计]
    B --> C[最小可行验证]
    C --> D{证据能否解释核心机制?}
    D -->|需要修订| E[根因诊断与针对性修复]
    E --> C
    D -->|可以推进| F[理论与经验研究]
    F --> G[经济学论证与论文写作]
    G --> H[终稿审查与投稿准备]
```

各模块按需调用，支持接续已有研究、并行开展独立任务和基于新增证据迭代设计。

## 安装

将仓库中的 `econ-auto-research/` 安装到 Codex 的用户级 Skill 目录，供不同研究项目复用。也可放入项目的 `.agents/skills/` 目录。

### macOS / Linux

```bash
git clone https://github.com/vinod2ksp-oss/economic-autoresearch.git
cd economic-autoresearch
mkdir -p ~/.agents/skills
cp -r econ-auto-research ~/.agents/skills/
```

### Windows (PowerShell)

```powershell
git clone https://github.com/vinod2ksp-oss/economic-autoresearch.git
Set-Location economic-autoresearch
$root = Join-Path $HOME '.agents\skills'
New-Item -ItemType Directory -Force -Path $root | Out-Null
Copy-Item -LiteralPath '.\econ-auto-research' -Destination $root -Recurse
```

安装后打开 Codex，在目标研究项目中调用 `$econ-auto-research`。

## 使用示例

### 新研究

```text
$econ-auto-research
研究方向：……
目标期刊或会议：……
截止日期：……
请自主开展选题、理论建模、数据分析与论文写作，
以研究价值和信息增益为优先。
```

### 接续已有研究

```text
$econ-auto-research
接续当前项目的模型、数据、代码及稿件。
定位承重问题，执行针对性补充研究并完善论文。
```

### 论文写作与审稿

```text
$econ-auto-research
调用写作与审稿模块，检查全文逻辑、理论与证据映射、
摘要、图表、文献及政策含义，按目标期刊规范修订。
```

## 目录

| 文件 | 功能 |
| --- | --- |
| [SKILL.md](econ-auto-research/SKILL.md) | 主入口与执行规则 |
| [Research strategy](econ-auto-research/references/research-strategy.md) | 选题、文献、诊断与效率 |
| [Evidence and model](econ-auto-research/references/evidence-and-model.md) | 理论、数据、识别、实验 |
| [Manuscript](econ-auto-research/references/manuscript.md) | 经济学论文结构与表达 |
| [Submission](econ-auto-research/references/submission.md) | 终稿审查与投稿材料 |
| [Case study](econ-auto-research/references/case-open-weights.md) | 技术开放研究中的通用方法示例 |
| [Assets](econ-auto-research/assets/) | 研究契约、结论台账、研究决策模板 |

采用 Agent Skills 的 Markdown 指令与参考资源结构；研究所需计算工具与数据依具体项目配置。

**Research value → Economic mechanism → Credible evidence → Clear argument.**

## License

本项目采用 [MIT License](LICENSE) 开源许可证。
