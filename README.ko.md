<div align="center">

<h1 align="center">키튼 펀치 시나리오 강화 스킬</h1>

<p align="center" data-ecosystem-nav="1"><sub><b>비주얼 생태계 매트릭스</b> · <a href="https://github.com/YanKaFei/Costume-Director-Vault-Starter">Costume</a> · <a href="https://github.com/YanKaFei/art-aesthetic-vault-2.0">Art</a> · <a href="https://github.com/YanKaFei/ascii-cinema-engine">ASCII Cinema</a> · <a href="https://github.com/YanKaFei/ascii-h3-director">ASCII H3</a> · <a href="https://github.com/YanKaFei/2d-limited-mv-studio">2D MV</a> · <a href="https://github.com/YanKaFei/virtual-heroine-atlas">Virtual Heroine</a> · <a href="https://github.com/YanKaFei/code-animation-design-studio">Code Animation</a> · <a href="https://github.com/YanKaFei/kitten-punch-screenwriting">Kitten Punch</a></sub></p>

<p align="center">
  <a href="README.md">中文</a> ·
  <a href="README.en.md">English</a> ·
  <b>한국어</b> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.fr.md">Français</a>
</p>


[![DeepSeek Harness](https://img.shields.io/badge/DeepSeek%20Harness-dsh--plugin-4D6BFE?style=flat-square)](https://github.com/deepseek-ai/deepseek-harness)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7C3AED?style=flat-square)](SKILL.md)
[![License](https://img.shields.io/github/license/YanKaFei/kitten-punch-screenwriting?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square)](VERSION)

**실전 등급의 중국어 시나리오 창작·진단 시스템**

콘셉트 초단편 ｜ 단편 ｜ 장편 영화 ｜ 시리즈 · 연속극 ｜ 세로형 숏드라마 · 마이크로 드라마

</div>

---

## 무엇인가

Kitten Punch Screenwriting은 중국어 시나리오 작업을 위한 Agent Skill입니다. 처음부터 새로 개발하기, 이어 쓰기, 장면 고치기, 대사 다듬기, 스크립트 닥터, 구조 진단, 장편의 연속성 유지까지 아우릅니다.

이 스킬에는 "인과 우선, 증거 루프"라는 엔지니어링 방식의 집필 방법론이 내장되어 있습니다. 단순한 프롬프트 모음이 아니라 **이야기 상태**를 원장처럼 관리하는 컴파일러입니다. 모든 장면은 하나의 상태 트랜잭션이며, QC를 통과해야만 커밋이 허용되고, 실패하더라도 이야기 전체를 오염시키지 않습니다.

## 다루는 극작 형태

| 형태 | 분량과 리듬 | 주로 해결하는 것 |
|---|---|---|
| 콘셉트 초단편 | 15초 – 3분, 하나의 콘셉트 | 훅 하나로 작품 전체를 지탱할 수 있는가 |
| 단편 | 3 – 30분 | 단일한 가치 전환이 성립하는가 |
| 장편 영화 | 90 – 150분 | 3막 전개와 대가의 상승 |
| 시리즈 · 연속극 | 다회차, 회차 간 연속성 | 인물의 지식 경계와 관계 상태 |
| 세로형 숏드라마 · 마이크로 드라마 | 회당 1 – 3분, 강한 훅 | 회차별 결말 훅과 약속-이행 |

## 핵심 메커니즘

- **주인공이 이끄는 인과**: 클라이맥스와 전환은 주인공이 이미 지닌 욕망·선택·능력·정보에서 나와야 하며, 하늘에서 떨어진 우연이어서는 안 됩니다.
- **장면의 가치 전환**: 모든 장면은 상황, 관계, 정보, 자원, 위험, 선택의 여지 가운데 최소 하나를 바꾸고, 다음 장면에 압력을 남겨야 합니다.
- **이야기 상태 기계(Story SSoT)**: 인물 관계도, 관계 상태, 사물과 자원, 세계 규칙, 되돌릴 수 없는 사건, 약속-이행, 타임라인 — 이 모두가 유일한 진실 원천이자 실행 가능한 형태로 유지됩니다.
- **대사 엔진**: 대사는 행동이며 정보의 낭독이 아닙니다. 주요 인물마다 고유의 정보 범위와 대사 샘플을 유지하고, 중국어 자연스러움과 AI 티 제거 규범을 내장합니다.
- **약속-이행 시스템**: 비밀 신분, 특수 능력, 소품, 예언, 가려진 진실처럼 기대를 만드는 요소는 반드시 이행되거나 `BROKEN`으로 명시되어야 합니다.
- **증거 기반 QC**: 인과, 주인공의 주체성, 목표, 격차, 행동 전략, 장면 가치, 다음 장면의 압력, 대가의 상승, 지식 연속성, 물리적 연속성, 세계 규칙, 약속 이행, 인물의 목소리, 촬영 가능성, 언어 자연스러움 — 항목마다 증거를 제시하며, 점수로 평가하지 않습니다.
- **단조 복구**: QC 실패 후에는 원인이 있는 계층으로 돌아가 그 계층만 고칩니다. 국소적인 문제를 고치려고 전체를 다시 쓰거나 새로운 설정을 끌어들이는 것은 금지됩니다.
- **장편 기억 스냅숏**: Sequence / 회차 / 핵심 클라이맥스 단위로 갱신하며 장편의 연속성을 보장합니다.

## 디렉터리 구조

```text
kitten-punch-screenwriting v1.0.0

├── SKILL.md                      # 주요 설명과 전체 워크플로
├── references/
│   ├── concept-film.md           # 콘셉트 초단편
│   ├── natural-chinese.md        # 중국어 자연스러움과 AI 티 제거
│   └── vertical-drama.md         # 세로형 숏드라마
├── runtime/
│   ├── story-state.md            # 이야기 상태 기계와 원장
│   ├── evidence-qc.md            # 증거 기반 QC와 Gate 의존성
│   ├── promise-payoff.md         # 약속-이행 시스템
│   └── repair-protocol.md        # 실패 지점 파악과 단조 복구
├── tests/
│   └── regression-cases.md       # 대표 회귀 테스트
├── scripts/
│   └── validate_skill.py         # 구조 검증 스크립트
├── VERSION
├── MANIFEST.txt
└── SHA256SUMS
```

## 사용 방법

이것은 표준 Skill 패키지로, Claude Code / DeepSeek Harness 같은 Agent가 스킬로 로드할 수 있습니다. 이 디렉터리를 해당 플랫폼의 `skills/` 디렉터리에 넣거나, Agent가 `SKILL.md`를 집필 규범으로 직접 읽게 하면 됩니다.

무결성 검증:

```bash
cd kitten-punch-screenwriting
python3 scripts/validate_skill.py
```

## 경계

- 집필과 진단을 위한 도구이며, 시나리오를 자동으로 써 주는 버튼이 아닙니다. 판단은 여전히 사람이 합니다.
- QC가 주는 것은 증거와 위치이며, "통과/불통과"라는 취향 판정이 아닙니다.
- 중국어 어감 규범은 중국어 시나리오를 위한 것이므로, 번역이나 외국어 창작에는 별도의 판단이 필요합니다.
- 저작권이 있는 소재를 일절 포함하지 않으며, 각본 계약과 크레디트 약정을 대신하지 않습니다.

## 라이선스

MIT, [LICENSE](LICENSE)를 참고하십시오.

---

## 비주얼 생태계 매트릭스

여덟 개의 저장소, 시나리오에서 완성 영상까지 이어지는 하나의 제작 체인. 각각 단독으로도, 조합해서도 쓸 수 있습니다. 다섯 언어의 README는 서로 독립적이며, 중국어판이 기준입니다.

| 모듈 | 소개 |
|---|---|
| [Costume](https://github.com/YanKaFei/Costume-Director-Vault-Starter) | 의상 비주얼 지식 베이스: 구조·소재·아이템·완성 룩 |
| [Art](https://github.com/YanKaFei/art-aesthetic-vault-2.0) | 아트 스타일 아카이브: 시각 언어를 검증 가능한 근거와 프롬프트로 |
| [ASCII Cinema](https://github.com/YanKaFei/ascii-cinema-engine) | ASCII 시네마 엔진: 240×120 문자 프레임과 결정적 렌더링 |
| [ASCII H3](https://github.com/YanKaFei/ascii-h3-director) | ASCII / 키네틱 타이포 연출: 한 문장을 변형 체인으로 컴파일 |
| [2D MV](https://github.com/YanKaFei/2d-limited-mv-studio) | 2D 애니메이션 MV 스튜디오: 캐릭터 이미지 하나, 노래 하나, 완성된 영상 |
| [Virtual Heroine](https://github.com/YanKaFei/virtual-heroine-atlas) | 버추얼 히로인 도감: 132명의 디자인과 확산 분석 |
| [Code Animation](https://github.com/YanKaFei/code-animation-design-studio) | 코드 애니메이션 스튜디오: MotionIR → Remotion → MP4 |
| [Kitten Punch](https://github.com/YanKaFei/kitten-punch-screenwriting) | 시나리오 진단·각본 강화: 14단계 증거 기반 QC |

<p align="center"><sub>비주얼 생태계 매트릭스 · Visual Ecosystem Matrix</sub></p>
