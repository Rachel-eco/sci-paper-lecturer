# Sci Paper Lecturer 🎓📄

> An AI agent skill that transforms scientific papers into structured lecture PPTs for undergraduate teaching.

[![CI](https://github.com/Rachel-eco/sci-paper-lecturer/actions/workflows/ci.yml/badge.svg)](https://github.com/Rachel-eco/sci-paper-lecturer/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)]()

---

## Overview

**Sci Paper Lecturer** automatically extracts core information from life science papers and structures it into a **five-segment lecture format**: Background → Scientific Question → Methods → Results → Conclusion. It generates a polished, animation-enhanced PPT suitable for a 45–50 minute undergraduate lecture.

### Key Features

| Feature | Description |
|---------|-------------|
| 📥 **Dual Input** | Accepts PDF uploads or DOI/URL links |
| 🏗️ **Five-Segment Structure** | Background → Question → Methods → Results → Conclusion |
| 🗣️ **Accessible Translation** | Preserves formal terminology while adding plain-language annotations |
| 🎬 **Purposeful Animations** | Step reveals, flow expansions, and data builds — never decorative |
| 🏷️ **Bilingual Terms** | Key terms shown with English originals for cross-reference |
| 💬 **Discussion Prompts** | 2–3 open-ended questions to engage classroom interaction |
| 📚 **Optional Wiki Sink** | Persist core knowledge to Obsidian wiki for cross-paper linking |
| 🔒 **Data Fidelity** | All numbers match the paper exactly — no rounding, no fabrication |

---

## Quick Start

### Prerequisites

- An AI agent runtime that supports the [OfficeClaw skill protocol](https://github.com/OfficeAce) (or compatible)
- The `pptx-craft` skill installed (for PPT generation)
- (Optional) The `obs-wiki` skill installed (for knowledge persistence, Step 6)

### Installation

1. Clone or download this repository into your skills directory:
   ```bash
   git clone https://github.com/Rachel-eco/sci-paper-lecturer.git
   ```
2. Place the `sci-paper-lecturer/` folder under your agent's `skills/` directory.
3. Restart the agent or refresh the skill index.

### Usage

**From a PDF:**
```
User: Help me lecture this paper [upload paper.pdf]
Agent: [Executes Steps 1→7, generates PPT]
```

**From a DOI:**
```
User: Lecture the paper at 10.1111/ele.14029
Agent: [Fetches paper via DOI → Steps 2→7, generates PPT]
```

**With emphasis:**
```
User: Lecture this paper, focus on methods and results [upload paper.pdf]
Agent: [Methods and results get 1–2 extra slides each; other sections condensed]
```

**With wiki persistence:**
```
User: Lecture this paper, and persist to wiki [upload paper.pdf]
Agent: [Steps 1→7 + Step 6 (wiki ingest), generates PPT + wiki pages]
```

---

## Workflow

| Step | Name | Description |
|------|------|-------------|
| 1 | **Receive Paper** | Read PDF or fetch via DOI/URL |
| 2 | **Structured Extraction** | Extract Background, Question, Methods, Results, Conclusion |
| 3 | **Accessible Translation** | Convert academic prose to undergraduate-friendly language |
| 4 | **Generate PPT** | Build 14–20 slide deck with animations via `pptx-craft` |
| 5 | **Quality Check** | Verify five-segment completeness, data accuracy, term consistency |
| 6 | **Wiki Persistence** *(optional)* | Ingest core concepts into Obsidian wiki (off by default) |
| 7 | **Deliver** | Send PPT file to user with summary |

---

## PPT Specifications

### Page Layout (14–20 slides)

| Slides | Content | Animation |
|--------|---------|-----------|
| 1 | Cover (title, authors, journal, Rachel-eco) | None |
| 2 | Table of contents | Step reveal |
| 3–4 | Background | Step reveal + gap highlight |
| 5 | Scientific question / hypotheses | Emphasis animation |
| 6–8 | Methods (flowchart + key techniques) | Flow expansion |
| 9–13 | Results (one main finding per slide) | Data build + chart animation |
| 14–15 | Conclusion + outlook | Hypothesis–result echo |
| 16 | Discussion questions | Step reveal |
| 17 | References + acknowledgments | None |

### Visual Style

- **Primary color**: Academic blue `#2B5797`
- **Secondary**: Light gray `#F2F2F2`, Accent orange `#ED7D31`
- **Font**: Microsoft YaHei (bold for titles, regular for body)
- **Size**: Title 28pt, Body 18pt, Notes 14pt
- **Footer**: `Rachel-eco | [abbreviated title] | Page N`

### Animation Strategy

| Content Type | Effect | Purpose |
|-------------|--------|---------|
| Bullet lists | Appear / Wipe | Control pacing |
| Flowcharts | Fly In | Show sequential logic |
| Mechanisms | Emphasis + Appear | Highlight key steps |
| Data / Charts | Wipe | Simulate data accumulation |
| Key conclusions | Grow / Turn | Emphasize importance |

---

## Reference Resources

| File | Description |
|------|-------------|
| `references/life-science-glossary.md` | Bilingual term table (EN→CN) with plain-language explanations across ecology, molecular biology, genetics, evolutionary biology, and statistics |
| `references/lecture-template.md` | Slide-by-slide content template with layout and animation specifications |

---

## Quality Assurance

The skill enforces seven quality checks before delivery:

1. **Five-segment completeness** — each section has ≥1 slide
2. **Terminology consistency** — same concept → same term throughout
3. **Data accuracy** — all numbers match the paper exactly
4. **Translation appropriateness** — undergraduate-accessible without accuracy loss
5. **Animation purposefulness** — every animation serves comprehension
6. **Author attribution** — "Rachel-eco" on cover and every footer
7. **Page count** — within 12–18 slide range

---

## Evaluation

Test cases are defined in `evals/evals.json` (8 cases):

| ID | Test | What It Checks |
|----|------|---------------|
| E1 | PDF input → structured extraction | Five-segment completeness + data fidelity |
| E2 | DOI input → paper retrieval | Fetch + extract + title match |
| E3 | Accessible translation | Term preservation + first-occurrence annotation |
| E4 | PPT five-segment integrity | Page count + section coverage |
| E5 | Animation purposefulness | Required animation types present, no decoration |
| E6 | Author attribution | Rachel-eco on cover + footer |
| E7 | Data accuracy | No fabrication, no unauthorized rounding |
| E8 | Cross-discipline | Molecular biology paper works with glossary |

---

## Security & Privacy

This skill has been vetted with **🟢 LOW risk**:

- ✅ No executable code (pure Markdown workflow)
- ✅ No credential / token / API key access
- ✅ No outbound data transmission (network access is inbound-only for paper retrieval)
- ✅ No access to agent memory files (MEMORY.md, USER.md, etc.)
- ✅ No system file modification
- ✅ All file writes confined to `output_dir`
- ✅ Optional `obs-wiki` dependency is off by default

---

## Non-Life-Science Papers

If the paper falls outside life sciences (e.g., physics, engineering, social science), the skill:

1. Warns the user that the terminology glossary may not fully cover the domain
2. Still extracts using the five-segment structure
3. Skips glossary-based translation and asks the user to verify term accuracy

---

## Design Principles

1. **Paper-first** — all content grounded in the original paper; no AI supplementation
2. **Terms don't downgrade** — accessible explanation ≠ term simplification
3. **Animations serve understanding** — every animation has a pedagogical purpose
4. **Data is sacred** — no rounding, no fabrication, no "helpful" additions
5. **Copyright respect** — figures described + simplified, never copied verbatim
6. **Bilingual scaffolding** — English originals help students build cross-language fluency
7. **Discussion drives engagement** — open-ended questions, not quiz-style answers

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Author

**Rachel-eco** — Life science educator and AI-assisted teaching tool designer.

---

<br/>
<br/>

---

# Sci Paper Lecturer 🎓📄

> AI 智能体技能：将科学论文自动转化为结构化讲授PPT，面向本科生教学。

[![CI](https://github.com/Rachel-eco/sci-paper-lecturer/actions/workflows/ci.yml/badge.svg)](https://github.com/Rachel-eco/sci-paper-lecturer/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)]()

---

## 概述

**Sci Paper Lecturer** 从生命科学论文中自动提取核心信息，按**五段式讲授结构**组织：背景 → 科学问题 → 方法 → 结果 → 结论，生成适合 45–50 分钟本科课堂的精美动画PPT。

### 核心特性

| 特性 | 说明 |
|------|------|
| 📥 **双输入模式** | 支持 PDF 上传或 DOI/URL 链接 |
| 🏗️ **五段式结构** | 背景 → 科学问题 → 方法 → 结果 → 结论 |
| 🗣️ **通俗化转译** | 保留规范术语，附通俗注释，本科生易懂 |
| 🎬 **有目的动画** | 逐步显示、流程展开、数据呈现——拒绝纯装饰 |
| 🏷️ **双语术语** | 关键术语附英文原文，建立中英对照 |
| 💬 **讨论引导** | 2–3 个开放性讨论题，驱动课堂互动 |
| 📚 **可选知识沉淀** | 核心知识沉淀到 Obsidian wiki，支持跨论文关联 |
| 🔒 **数据忠实** | 所有数据与论文原文完全一致——不四舍五入、不臆造 |

---

## 快速开始

### 前置条件

- 支持 [OfficeClaw 技能协议](https://github.com/OfficeAce) 的 AI 智能体运行时
- 已安装 `pptx-craft` 技能（用于PPT生成）
- （可选）已安装 `obs-wiki` 技能（用于知识沉淀，步骤六）

### 安装

1. 将本仓库克隆或下载到技能目录：
   ```bash
   git clone https://github.com/Rachel-eco/sci-paper-lecturer.git
   ```
2. 将 `sci-paper-lecturer/` 文件夹放入智能体的 `skills/` 目录下。
3. 重启智能体或刷新技能索引。

### 使用

**从 PDF 生成：**
```
用户：帮我讲这篇论文 [上传 paper.pdf]
助手：[执行步骤一→七，生成PPT]
```

**从 DOI 生成：**
```
用户：讲一下 10.1111/ele.14029 这篇论文
助手：[通过DOI获取论文 → 执行步骤二→七，生成PPT]
```

**指定重点：**
```
用户：讲这篇论文，重点讲方法和结果部分 [上传 paper.pdf]
助手：[方法和结果各增加1-2页，其余精简]
```

**附带知识沉淀：**
```
用户：讲这篇论文，顺便沉淀到wiki [上传 paper.pdf]
助手：[步骤一→七 + 步骤六（wiki沉淀），生成PPT + wiki页面]
```

---

## 工作流程

| 步骤 | 名称 | 说明 |
|------|------|------|
| 一 | **接收论文** | 读取 PDF 或通过 DOI/URL 获取 |
| 二 | **结构化提取** | 提取背景、科学问题、方法、结果、结论 |
| 三 | **通俗化转译** | 将学术语言转化为本科生易懂的授课语言 |
| 四 | **生成PPT** | 通过 `pptx-craft` 生成 14–20 页动画PPT |
| 五 | **质量校验** | 校验五段完整性、数据准确性、术语一致性 |
| 六 | **知识沉淀**（可选） | 将核心概念沉淀到 Obsidian wiki（默认关闭） |
| 七 | **交付** | 发送PPT文件并输出摘要信息 |

---

## PPT 规格

### 页面规划（14–20 页）

| 页码 | 内容 | 动画 |
|------|------|------|
| 1 | 封面（标题、作者、期刊、Rachel-eco标注） | 无 |
| 2 | 目录/概述 | 逐步显示 |
| 3–4 | 背景 | 逐步显示 + 知识缺口高亮 |
| 5 | 科学问题/假设 | 核心问题强调动画 |
| 6–8 | 方法（流程图+关键技术） | 流程图逐步展开 |
| 9–13 | 结果（每主要发现1页） | 数据逐步呈现 + 图表动画 |
| 14–15 | 结论+展望 | 结论与假设呼应动画 |
| 16 | 讨论题 | 逐步显示 |
| 17 | 参考文献+致谢 | 无 |

### 视觉风格

- **主色调**：学术蓝 `#2B5797`
- **辅助色**：浅灰 `#F2F2F2`，强调橙 `#ED7D31`
- **字体**：微软雅黑（标题加粗，正文常规）
- **字号**：标题 28pt，正文 18pt，注释 14pt
- **页脚**：`Rachel-eco | [论文标题缩写] | 第N页`

### 动画策略

| 内容类型 | 效果 | 目的 |
|---------|------|------|
| 要点列表 | 逐条出现（Appear/Wipe） | 控制讲解节奏 |
| 流程图 | 分步展开（Fly In） | 展示实验逻辑顺序 |
| 机制示意 | 强调+出现（Emphasis+Appear） | 突出关键步骤 |
| 数据/图表 | 擦除出现（Wipe） | 模拟数据逐步累积 |
| 关键结论 | 缩放出现（Grow/Turn） | 强调核心结论 |

---

## 参考资源

| 文件 | 说明 |
|------|------|
| `references/life-science-glossary.md` | 生命科学术语中英对照+通俗解释（覆盖生态学、分子生物学、遗传学、进化生物学、统计方法） |
| `references/lecture-template.md` | 逐页内容模板，定义每段的页数、布局和动画规范 |

---

## 质量保证

技能在交付前执行七项质量校验：

1. **五段完整性** — 每段至少 1 页
2. **术语一致性** — 同一概念全文使用同一术语
3. **数据准确性** — 所有数据与论文原文完全一致
4. **通俗化适度** — 本科生可理解，不失准确性
5. **动画有效性** — 每个动画服务于理解
6. **作者标注** — 封面和页脚均含 "Rachel-eco"
7. **页数范围** — 12–18 页

---

## 测试用例

测试定义在 `evals/evals.json`（8 个用例）：

| ID | 测试 | 检查内容 |
|----|------|---------|
| E1 | PDF输入→结构化提取 | 五段完整性 + 数据忠实 |
| E2 | DOI输入→论文获取 | 获取 + 提取 + 标题匹配 |
| E3 | 通俗化转译 | 术语保留 + 首次出现注释 |
| E4 | PPT五段完整性 | 页数 + 各段覆盖 |
| E5 | 动画有目的性 | 必要动画存在，无纯装饰 |
| E6 | 作者标注 | 封面+页脚 Rachel-eco |
| E7 | 数据准确性 | 无臆造、无擅自四舍五入 |
| E8 | 跨学科适用 | 分子生物学论文 + 术语表 |

---

## 安全与隐私

本技能已通过安全审查，风险等级 **🟢 低**：

- ✅ 无可执行代码（纯 Markdown 工作流）
- ✅ 无凭证/Token/API Key 访问
- ✅ 无数据外传（网络访问仅用于获取论文，方向为入站）
- ✅ 不访问智能体记忆文件（MEMORY.md、USER.md 等）
- ✅ 不修改系统文件
- ✅ 所有文件写入限于 `output_dir`
- ✅ 可选依赖 `obs-wiki` 默认关闭

---

## 非生命科学论文

若论文不属于生命科学领域（如物理学、工程学、社会科学），技能将：

1. 提示用户术语表可能不完全覆盖
2. 仍按五段式结构提取
3. 跳过术语表翻译，请用户确认术语准确性

---

## 设计原则

1. **论文优先** — 所有内容以论文原文为依据，禁止 AI 自行补充
2. **术语不降格** — 通俗化 ≠ 术语简化，规范术语必须保留
3. **动画有目的** — 每个动画都有教学目的
4. **数据神圣** — 不四舍五入、不臆造、不"好心"补充
5. **版权尊重** — 图表用文字描述+简化示意图重现，不直接复制
6. **双语脚手架** — 英文原文帮助学生建立跨语言能力
7. **讨论驱动参与** — 开放性问题，而非测验式答案

---

## 许可证

本项目基于 [MIT 许可证](LICENSE) 开源。

---

## 作者

**Rachel-eco** — 生命科学教育者，AI辅助教学工具设计者。
