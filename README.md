<div align="center">

<h1 align="center">小猫揍人编剧强化 Skill</h1>

<p align="center" data-ecosystem-nav="1"><sub><b>视觉生态矩阵</b> · <a href="https://github.com/YanKaFei/Costume-Director-Vault-Starter">Costume</a> · <a href="https://github.com/YanKaFei/art-aesthetic-vault-2.0">Art</a> · <a href="https://github.com/YanKaFei/ascii-cinema-engine">ASCII Cinema</a> · <a href="https://github.com/YanKaFei/ascii-h3-director">ASCII H3</a> · <a href="https://github.com/YanKaFei/2d-limited-mv-studio">2D MV</a> · <a href="https://github.com/YanKaFei/virtual-heroine-atlas">Virtual Heroine</a> · <a href="https://github.com/YanKaFei/code-animation-design-studio">Code Animation</a> · <a href="https://github.com/YanKaFei/kitten-punch-screenwriting">Kitten Punch</a></sub></p>

<p align="center">
  <b>中文</b> ·
  <a href="README.en.md">English</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.fr.md">Français</a>
</p>


[![DeepSeek Harness](https://img.shields.io/badge/DeepSeek%20Harness-dsh--plugin-4D6BFE?style=flat-square)](https://github.com/deepseek-ai/deepseek-harness)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7C3AED?style=flat-square)](SKILL.md)
[![License](https://img.shields.io/github/license/YanKaFei/kitten-punch-screenwriting?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square)](VERSION)

**生产级中文编剧创作与剧本诊断系统**

概念超短片 ｜ 短片 ｜ 电影长片 ｜ 剧集 · 连续剧 ｜ 竖屏短剧 · 微短剧

</div>

---

## 这是什么

Kitten Punch Screenwriting 是一个面向中文编剧工作的 Agent Skill：从零开发、续写、改戏、对白打磨、剧本医生、结构诊断与长篇连续性维护。

它内置一套“因果优先、证据循环”的工程化写作方法。它不是提示词合集，而是一台把**故事状态**当作账本维护的编译器：每个场景都是一次状态事务，只有通过 QC 才允许提交，失败不会污染整个故事。

## 覆盖的剧作形态

| 形态 | 篇幅与节奏 | 它主要解决什么 |
|---|---|---|
| 概念超短片 | 15 秒 – 3 分钟，一个概念 | 一个钩子能不能撑住全片 |
| 短片 | 3 – 30 分钟 | 单一价值转折是否成立 |
| 电影长片 | 90 – 150 分钟 | 三幕推进与代价升级 |
| 剧集 · 连续剧 | 多集，跨集连续性 | 人物知识边界与关系状态 |
| 竖屏短剧 · 微短剧 | 每集 1 – 3 分钟，强钩子 | 每集的卡点与承诺-兑现 |

## 核心机制

- **主角驱动因果**：高潮与转折必须来自主角已有的欲望、选择、能力与信息，而不是天降巧合。
- **场景价值转折**：每场必须改变处境、关系、信息、资源、危险或选择空间之一，并留下下一场的压力。
- **故事状态机（Story SSoT）**：人物图谱、关系状态、物件与资源、世界规则、不可逆事件、承诺-兑现、时间线，全部唯一真实且可操作。
- **对白引擎**：对白是行为，不是信息朗读；每个主要人物维护自己的信息范围与台词样本，内置中文自然度与去 AI 味规范。
- **承诺-兑现系统**：神秘身份、特殊能力、道具、预言、被遮住的真相等制造期待的内容，必须被兑现或明确标记为 `BROKEN`。
- **证据式 QC**：因果、主角能动性、目标、落差、行为策略、场景价值、下场压力、代价升级、知识连续、物理连续、世界规则、承诺兑现、人物声音、可拍摄性、语言自然度——逐项给证据，而不是打分。
- **单调修复**：QC 失败后按来源回修对应层，禁止为修局部问题重写整体或引入新设定。
- **长篇记忆快照**：按 Sequence / 集 / 关键高潮滚动更新，保证长篇连续性。

## 目录结构

```text
kitten-punch-screenwriting v1.0.0

├── SKILL.md                      # 主说明与完整工作流
├── references/
│   ├── concept-film.md           # 概念超短片
│   ├── natural-chinese.md        # 中文自然度与去 AI 味
│   └── vertical-drama.md         # 竖屏短剧
├── runtime/
│   ├── story-state.md            # 故事状态机与账本
│   ├── evidence-qc.md            # 证据式 QC 与 Gate 依赖
│   ├── promise-payoff.md         # 承诺—兑现系统
│   └── repair-protocol.md        # 失败定位与单调修复
├── tests/
│   └── regression-cases.md       # 代表性回归测试
├── scripts/
│   └── validate_skill.py         # 结构校验脚本
├── VERSION
├── MANIFEST.txt
└── SHA256SUMS
```

## 使用方式

这是一个标准 Skill 包，可作为 Claude Code / DeepSeek Harness 等 Agent 的技能加载：把本目录放进对应平台的 `skills/` 目录，或直接让 Agent 读取 `SKILL.md` 作为写作规范。

校验完整性：

```bash
cd kitten-punch-screenwriting
python3 scripts/validate_skill.py
```

## 边界

- 它是写作与诊断工具，不是自动写剧本的按钮：判断仍要由人做；
- QC 给的是证据与定位，不是“过/不过”的品味判决；
- 中文语感规范服务于中文剧本，翻译或外语创作需要另行判断；
- 不含任何版权素材，也不替代编剧合同与署名约定。

## 许可

MIT，见 [LICENSE](LICENSE)。

---

## 视觉生态矩阵

八个仓库，一条从剧本到成片的视觉生产链。每个仓库可以单独使用，也可以按需拼接；五种语言版本各自独立，中文为主版本。

| 模块 | 简介 |
|---|---|
| [Costume](https://github.com/YanKaFei/Costume-Director-Vault-Starter) | 服装视觉知识库：结构、材质、单品与完整造型 |
| [Art](https://github.com/YanKaFei/art-aesthetic-vault-2.0) | 艺术风格库：把视觉语言拆成可验证的参考与提示词 |
| [ASCII Cinema](https://github.com/YanKaFei/ascii-cinema-engine) | ASCII 电影引擎：240×120 字符帧与确定性渲染 |
| [ASCII H3](https://github.com/YanKaFei/ascii-h3-director) | ASCII / 动态字体导演：把一句话编译成变形链 |
| [2D MV](https://github.com/YanKaFei/2d-limited-mv-studio) | 2D 动画 MV 工坊：一张角色图、一首歌、一条成片 |
| [Virtual Heroine](https://github.com/YanKaFei/virtual-heroine-atlas) | 虚拟女主角图鉴：132 位角色的设计与传播拆解 |
| [Code Animation](https://github.com/YanKaFei/code-animation-design-studio) | 代码动画设计工坊：MotionIR → Remotion → MP4 |
| [Kitten Punch](https://github.com/YanKaFei/kitten-punch-screenwriting) | 剧本诊断与编剧强化：14 道证据式 QC |

<p align="center"><sub>视觉生态矩阵 · Visual Ecosystem Matrix</sub></p>
