# Ye1 医学论文返修

[`0.4.3-dev`](skills/ye1-paper-revision/SKILL.md) · [`CC BY-NC 4.0`](LICENSING.md) · [源码](#source) · [更新](#changelog) · [反馈](https://github.com/Nzjye1/ye1-paper-revision/issues)

将编辑、审稿人、导师意见或 Word 批注逐条对应到稿件。根据已有证据修改正文、表图与引文，整理逐点回复，并按最终稿核对每一处修改位置。

[**安装**](#install) · [补分析与引文](#additional) · [交付与复核](#delivery) · [相关 Skill](#related)

## 每条意见怎样处理

期刊返修优先使用审稿人看到的版本作为基准。已有后续改稿时，先区分原稿、作者已做的修改和本轮仍需处理的部分。无法确认基准版本时，明确标记实际使用的文件。

| 判断 | 稿件和回复的处理 |
| --- | --- |
| 现有材料足以修改 | 直接改写对应段落、表注或图注，回复中说明修改依据与位置。一次修改涉及多条意见时，分别交代对应关系。 |
| 需要补分析 | 对照原方案和已有统计结果，明确新增计算的目标。实际结果返回后，更新方法、结果、相关图表及回复。 |
| 需要补文献 | 查证意见涉及的具体论述，确认文献实际支持的范围，再调整正文、引文和回复。 |
| 需要作者确认 | 标出无法从材料判断的事实、分歧及受影响的位置。其余有依据的部分继续修改。 |
| 有依据保留原处理 | 结合研究设计、实际数据或相关文献解释理由，必要时在稿件里补充说明或限制。 |

<a name="additional"></a>

## 补分析和补文献如何回到稿件

可用时，[Ye1 临床分析](https://github.com/Nzjye1/ye1-clinical-analysis-python) 沿用原分析和本条意见，在数据所在电脑补做计算。患者明细留在本机，带回稿件的是实际方法、汇总结果和限制。未完成的计算保留在待办里。

[Ye1 医学文献调研](https://github.com/Nzjye1/ye1-medical-literature-research) 可围绕争议点定向补查。新增文献先核对题录与原文，再检查回复中的论述是否有对应依据。后续重排段落或修改语言时，同步回查引文和回复定位。

<a name="delivery"></a>

## 交付与最后复核

- **可编辑修改稿**　保留原文件、已有批注和其他人的未决修订。按需提供清洁稿及带 Word 原生插入、删除痕迹的版本。
- **逐点回复信**　按意见说明实际改动、理由和最终位置。期刊返修逐条回复，少量导师批注可附简短处理说明。
- **待办与分歧**　单列尚未返回的分析、需确认的研究事实和无法安全合并的修改。

交付前将回复中的每项改动与最终稿对照。页码、行号尚未稳定时，用章节、图表编号或准确原句定位。[回复辅助检查脚本](skills/ye1-paper-revision/scripts/check_response_claims.py) 只覆盖部分英文引用片段，仍需逐条核实。

### 用三份文件核对 Word 修订

基准稿和本轮修改稿均无其他未决修订时，可用 [修订检查工具](skills/ye1-paper-revision/scripts/ye1_revision_check.py) 辅助核对三个版本。

| 核对动作 | 对照目标 |
| --- | --- |
| 接受本轮修订 | 检查主文档文字与本轮修改稿是否相符。 |
| 拒绝本轮修订 | 检查主文档文字是否回到基准稿。 |
| 复核文档结构 | 对照表格数量、已有普通批注和可核对的批注位置。 |

原稿已有其他作者未决修订时，保留这些修改，并说明本轮能够安全合并的范围。复杂域、图件或分页还需在兼容的文档工具里查看。

<a name="install"></a>

## 安装

### 方式一 · 执行命令

```bash
npx skills add Nzjye1/ye1-paper-revision
```

### 方式二 · 直接交给 Agent

```text
请安装这个 Skill https://github.com/Nzjye1/ye1-paper-revision
```

命令行需要 [Node.js 22.20.0 或更高版本](https://github.com/vercel-labs/skills#readme)。交给 Agent 时，需要它能访问 GitHub 并导入 Skill。[指定 Agent](https://github.com/Nzjye1/ye1-clinical-article-assistant#agents) · [检查与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#manage)

<details>
<summary>手动导入</summary>

[下载通用 ZIP](https://raw.githubusercontent.com/Nzjye1/ye1-paper-revision/main/downloads/ye1-paper-revision-skill.zip)，解压后导入完整的 `ye1-paper-revision` 文件夹。

</details>

## Word 和引用工具

[Word 脚本](skills/ye1-paper-revision/scripts/ye1_word.py) 可处理普通正文和表格中的准确文字片段。复杂域、脚注、图片或跨段修订依赖可用文档工具。合并不安全时分开交付。完成返修后，如需重新提交，可将确认过的版本交给 [Ye1 医学论文投稿助手](https://github.com/Nzjye1/ye1-journal-submission)。

[Word 处理与环境](skills/ye1-paper-revision/references/Word处理与环境.md) · [引用核对](skills/ye1-paper-revision/references/引用核对.md) · [第三方说明](skills/ye1-paper-revision/licenses/THIRD-PARTY.md)

<a name="related"></a>

## 相关 Skill

| 项目 | 可接续的工作 |
| --- | --- |
| [Ye1 医学文献调研](https://github.com/Nzjye1/ye1-medical-literature-research) | 补查指定文献和可以支撑回复的证据。 |
| [Ye1 临床分析](https://github.com/Nzjye1/ye1-clinical-analysis-python) | 对照基准稿和审稿意见，在本地执行必要的补分析。 |
| [Ye1 医学论文检查](https://github.com/Nzjye1/ye1-paper-review) | 复查修订后受影响的段落、表图和引用。 |
| [Ye1 医学论文投稿助手](https://github.com/Nzjye1/ye1-journal-submission) | 使用本轮确认稿和回复信准备重新提交。 |

[临床文章助手 · 全部 15 项](https://github.com/Nzjye1/ye1-clinical-article-assistant#tools) · [安装与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#install)

<a name="source"></a>

## 仓库目录

[指引与工具](https://github.com/Nzjye1/ye1-paper-revision/tree/main/skills/ye1-paper-revision)位于 `skills/ye1-paper-revision/`。

- [`SKILL.md`](skills/ye1-paper-revision/SKILL.md)　基准版本、逐条回复与本轮修改的核对顺序。
- [`references/返修要点.md`](skills/ye1-paper-revision/references/返修要点.md)　审稿意见、修改依据与回复定位。
- [`scripts/check_response_claims.py`](skills/ye1-paper-revision/scripts/check_response_claims.py)　对照回复中的部分英文引用片段。
- [`scripts/ye1_revision_check.py`](skills/ye1-paper-revision/scripts/ye1_revision_check.py)　核对修订稿、基准稿和应用本轮修改后的文件。

<a name="changelog"></a>

## 更新记录

- [2026-11-11](https://github.com/Nzjye1/ye1-paper-revision/commit/bfee84c6f8dc424f5380b7a404ac236f7eb3ca09)　为 SkillHub 导入保留完整的许可文本。
- [2026-11-11](https://github.com/Nzjye1/ye1-paper-revision/commit/3ff37bf7b421f3ef03414d0703d93ca458db0ad3)　同步 Skill 内容与对应的独立导入包。

[查看完整提交记录](https://github.com/Nzjye1/ye1-paper-revision/commits/main/)

## 许可

Ye1 有权授权的自有内容采用 [CC BY-NC 4.0](LICENSE)（署名、非商业性使用）。第三方材料保留原许可，历史 MIT 授权继续有效。详见[许可说明](LICENSING.md)。

反馈请附系统、Agent、版本和脱敏后的问题描述。请勿提交患者记录、未公开稿件、账号信息或原始日志。

[查看仓库](https://github.com/Nzjye1/ye1-paper-revision/tree/main) · [浏览 Issues](https://github.com/Nzjye1/ye1-paper-revision/issues) · [报告问题或建议功能](https://github.com/Nzjye1/ye1-paper-revision/issues/new) · [Ye1 主页](https://github.com/Nzjye1/Nzjye1)
