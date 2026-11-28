<div align="center">

<h1 align="center">Kitten Punch Screenwriting</h1>

<p align="center" data-ecosystem-nav="1"><sub><b>Visual Ecosystem Matrix</b> · <a href="https://github.com/YanKaFei/Costume-Director-Vault-Starter">Costume</a> · <a href="https://github.com/YanKaFei/art-aesthetic-vault-2.0">Art</a> · <a href="https://github.com/YanKaFei/ascii-cinema-engine">ASCII Cinema</a> · <a href="https://github.com/YanKaFei/ascii-h3-director">ASCII H3</a> · <a href="https://github.com/YanKaFei/2d-limited-mv-studio">2D MV</a> · <a href="https://github.com/YanKaFei/virtual-heroine-atlas">Virtual Heroine</a> · <a href="https://github.com/YanKaFei/code-animation-design-studio">Code Animation</a> · <a href="https://github.com/YanKaFei/kitten-punch-screenwriting">Kitten Punch</a></sub></p>

<p align="center">
  <a href="README.md">中文</a> ·
  <b>English</b> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.fr.md">Français</a>
</p>


[![DeepSeek Harness](https://img.shields.io/badge/DeepSeek%20Harness-dsh--plugin-4D6BFE?style=flat-square)](https://github.com/deepseek-ai/deepseek-harness)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7C3AED?style=flat-square)](SKILL.md)
[![License](https://img.shields.io/github/license/YanKaFei/kitten-punch-screenwriting?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square)](VERSION)

**A production-grade screenwriting and script-diagnosis system for Chinese-language scripts** — the skill itself works on Chinese scripts; this README is written in English.

Concept ultra-shorts ｜ Short films ｜ Feature films ｜ Series · Continuing drama ｜ Vertical shorts · Micro-dramas

</div>

---

## What it is

Kitten Punch Screenwriting is an Agent Skill built for Chinese-language screenwriting work: developing a project from zero, continuing an existing draft, rewriting scenes, polishing dialogue, script doctoring, structure diagnosis, and long-form continuity maintenance.

It ships an engineered writing method built on "causality first, evidence loop". It is not a prompt collection but a compiler that keeps **story state** as a ledger: every scene is a state transaction, a scene is committed only after it passes QC, and a failure never contaminates the whole story.

## Screenplay forms covered

| Form | Length and pacing | What it mainly solves |
|---|---|---|
| Concept ultra-short | 15 seconds – 3 minutes, one single concept | Whether one hook can carry the whole piece |
| Short film | 3 – 30 minutes | Whether a single value turn holds |
| Feature film | 90 – 150 minutes | Three-act progression and the escalation of cost |
| Series · continuing drama | Many episodes, continuity across episodes | Characters' knowledge boundaries and relationship states |
| Vertical short · micro-drama | 1 – 3 minutes per episode, strong hooks | The cliffhanger of each episode and promise-payoff |

## Core mechanisms

- **Protagonist-driven causality**: climaxes and turns must arise from the desires, choices, abilities and information the protagonist already has, never from coincidence dropped in from above.
- **Scene value turn**: every scene must change at least one of situation, relationship, information, resources, danger or room to choose, and must leave pressure for the next scene.
- **Story state machine (Story SSoT)**: character graph, relationship states, objects and resources, world rules, irreversible events, promise-payoff, timeline — all of it single-source-of-truth and actionable.
- **Dialogue engine**: dialogue is action, not information read aloud; every major character keeps their own information scope and line samples, with built-in rules for Chinese naturalness and for stripping the AI flavour.
- **Promise-payoff system**: anything that manufactures expectation — hidden identities, special abilities, props, prophecies, concealed truths — must be paid off or explicitly marked `BROKEN`.
- **Evidence-based QC**: causality, protagonist agency, goal, gap, behavioural strategy, scene value, pressure into the next scene, escalation of cost, knowledge continuity, physical continuity, world rules, promise payoff, character voice, shootability, naturalness of language — evidence is given item by item, not a score.
- **Monotonic repair**: after a QC failure, the failing layer is repaired at its source; rewriting the whole piece for a local problem, or introducing new canon, is forbidden.
- **Long-form memory snapshots**: rolled forward by Sequence / episode / key climax, so that long-form continuity holds.

## Directory layout

```text
kitten-punch-screenwriting v1.0.0

├── SKILL.md                      # Main documentation and full workflow
├── references/
│   ├── concept-film.md           # Concept ultra-shorts
│   ├── natural-chinese.md        # Chinese naturalness and de-AI-ifying
│   └── vertical-drama.md         # Vertical shorts
├── runtime/
│   ├── story-state.md            # Story state machine and ledger
│   ├── evidence-qc.md            # Evidence-based QC and gate dependencies
│   ├── promise-payoff.md         # Promise-payoff system
│   └── repair-protocol.md        # Failure localization and monotonic repair
├── tests/
│   └── regression-cases.md       # Representative regression tests
├── scripts/
│   └── validate_skill.py         # Structure validation script
├── VERSION
├── MANIFEST.txt
└── SHA256SUMS
```

## How to use

This is a standard Skill package, loadable as a skill by agents such as Claude Code / DeepSeek Harness: drop this directory into the platform's `skills/` directory, or simply have the agent read `SKILL.md` as its writing specification.

To verify integrity:

```bash
cd kitten-punch-screenwriting
python3 scripts/validate_skill.py
```

## Boundaries

- It is a writing and diagnosis tool, not a button that writes a script for you: the judgement still belongs to a human;
- QC returns evidence and localization, not a "pass / fail" verdict of taste;
- the Chinese naturalness rules serve Chinese scripts; translation or writing in another language needs separate judgement;
- it contains no copyrighted material and does not stand in for a screenwriting contract or credit agreements.

## License

MIT, see [LICENSE](LICENSE).

---

## Visual Ecosystem Matrix

Eight repositories, one production chain from script to screen. Each works alone; together they compose. This README set is independent in five languages, with Chinese as the reference edition.

| Module | What it is |
|---|---|
| [Costume](https://github.com/YanKaFei/Costume-Director-Vault-Starter) | Costume visual knowledge base: structure, material, garments and full looks |
| [Art](https://github.com/YanKaFei/art-aesthetic-vault-2.0) | Art style vault: visual language as verifiable references and prompts |
| [ASCII Cinema](https://github.com/YanKaFei/ascii-cinema-engine) | ASCII cinema engine: 240×120 character frames, deterministic rendering |
| [ASCII H3](https://github.com/YanKaFei/ascii-h3-director) | ASCII / kinetic-type director: compile one line into a transformation chain |
| [2D MV](https://github.com/YanKaFei/2d-limited-mv-studio) | 2D anime MV studio: one character image, one song, one finished film |
| [Virtual Heroine](https://github.com/YanKaFei/virtual-heroine-atlas) | Virtual heroine atlas: 132 characters, design and virality dissected |
| [Code Animation](https://github.com/YanKaFei/code-animation-design-studio) | Code-animation studio: MotionIR → Remotion → MP4 |
| [Kitten Punch](https://github.com/YanKaFei/kitten-punch-screenwriting) | Screenwriting and script diagnosis: 14 evidence-based QC gates |

<p align="center"><sub>Visual Ecosystem Matrix · Visual Ecosystem Matrix</sub></p>
