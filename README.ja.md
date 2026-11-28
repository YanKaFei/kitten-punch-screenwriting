<div align="center">

<h1 align="center">キトゥンパンチ脚本強化スキル</h1>

<p align="center" data-ecosystem-nav="1"><sub><b>ビジュアル生態系マトリクス</b> · <a href="https://github.com/YanKaFei/Costume-Director-Vault-Starter">Costume</a> · <a href="https://github.com/YanKaFei/art-aesthetic-vault-2.0">Art</a> · <a href="https://github.com/YanKaFei/ascii-cinema-engine">ASCII Cinema</a> · <a href="https://github.com/YanKaFei/ascii-h3-director">ASCII H3</a> · <a href="https://github.com/YanKaFei/2d-limited-mv-studio">2D MV</a> · <a href="https://github.com/YanKaFei/virtual-heroine-atlas">Virtual Heroine</a> · <a href="https://github.com/YanKaFei/code-animation-design-studio">Code Animation</a> · <a href="https://github.com/YanKaFei/kitten-punch-screenwriting">Kitten Punch</a></sub></p>

<p align="center">
  <a href="README.md">中文</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.ko.md">한국어</a> ·
  <b>日本語</b> ·
  <a href="README.fr.md">Français</a>
</p>


[![DeepSeek Harness](https://img.shields.io/badge/DeepSeek%20Harness-dsh--plugin-4D6BFE?style=flat-square)](https://github.com/deepseek-ai/deepseek-harness)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-7C3AED?style=flat-square)](SKILL.md)
[![License](https://img.shields.io/github/license/YanKaFei/kitten-punch-screenwriting?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square)](VERSION)

**実制作に耐える中国語脚本の執筆・診断システム**

コンセプト超短編 ｜ 短編 ｜ 長編映画 ｜ シリーズ · 連続ドラマ ｜ 縦型ショートドラマ · マイクロドラマ

</div>

---

## これは何か

Kitten Punch Screenwriting は、中国語の脚本制作に特化した Agent Skill です。ゼロからの企画開発、書き継ぎ、シーンの改稿、台詞の推敲、スクリプトドクター、構成の診断、長編の連続性維持までを担います。

本スキルには「因果優先・証拠ループ」という工学的な執筆メソッドが組み込まれています。プロンプト集ではなく、**物語の状態**を台帳として管理するコンパイラです。各シーンはひとつの状態トランザクションであり、QC を通過してはじめてコミットが許され、失敗しても物語全体を汚染しません。

## 対応する脚本形態

| 形態 | 尺とリズム | 主に解決すること |
|---|---|---|
| コンセプト超短編 | 15 秒 – 3 分、ひとつのコンセプト | フックひとつで作品全体を支えられるか |
| 短編 | 3 – 30 分 | 単一の価値転換が成立するか |
| 長編映画 | 90 – 150 分 | 三幕の進行と代償のエスカレーション |
| シリーズ · 連続ドラマ | 複数話、話をまたぐ連続性 | 人物の知識境界と関係の状態 |
| 縦型ショートドラマ · マイクロドラマ | 1 話 1 – 3 分、強いフック | 各話の引きと約束-回収 |

## 中核メカニズム

- **主人公が駆動する因果**: クライマックスと転換は、主人公がすでに持っている欲望・選択・能力・情報から生まれなければならず、天から降ってくる偶然であってはなりません。
- **シーンの価値転換**: 各シーンは状況・関係・情報・資源・危険・選択の余地のいずれかを変え、次のシーンに圧力を残さなければなりません。
- **物語状態機械(Story SSoT)**: 人物相関図、関係の状態、小道具と資源、世界の規則、不可逆な出来事、約束-回収、タイムライン——このすべてが唯一の真実であり、かつ操作可能でなければなりません。
- **台詞エンジン**: 台詞は行動であり、情報の朗読ではありません。主要人物ごとに情報範囲と台詞サンプルを保持し、中国語の自然さと AI っぽさを除く規範を内蔵しています。
- **約束-回収システム**: 秘密の身分、特殊能力、小道具、予言、覆い隠された真実など、期待を生み出す要素は、必ず回収するか `BROKEN` と明示しなければなりません。
- **証拠ベースの QC**: 因果、主人公の主体性、目的、ギャップ、行動戦略、シーンの価値、次シーンへの圧力、代償のエスカレーション、知識の連続性、物理的な連続性、世界の規則、約束の回収、人物の声、撮影可能性、言語の自然さ——項目ごとに証拠を示し、点数では評価しません。
- **単調修復(Monotonic Repair)**: QC 失敗後は原因のある層に戻り、その層だけを修復します。局所的な問題を直すために全体を書き直したり、新しい設定を持ち込んだりすることは禁じます。
- **長編記憶スナップショット**: Sequence / 話 / 主要クライマックスの単位で更新し、長編の連続性を保証します。

## ディレクトリ構成

```text
kitten-punch-screenwriting v1.0.0

├── SKILL.md                      # 主説明と完全なワークフロー
├── references/
│   ├── concept-film.md           # コンセプト超短編
│   ├── natural-chinese.md        # 中国語の自然さと AI っぽさの除去
│   └── vertical-drama.md         # 縦型ショートドラマ
├── runtime/
│   ├── story-state.md            # 物語状態機械と台帳
│   ├── evidence-qc.md            # 証拠ベースの QC と Gate 依存関係
│   ├── promise-payoff.md         # 約束-回収システム
│   └── repair-protocol.md        # 失敗の特定と単調修復
├── tests/
│   └── regression-cases.md       # 代表的な回帰テスト
├── scripts/
│   └── validate_skill.py         # 構造検証スクリプト
├── VERSION
├── MANIFEST.txt
└── SHA256SUMS
```

## 使い方

これは標準的な Skill パッケージで、Claude Code / DeepSeek Harness などの Agent がスキルとして読み込めます。本ディレクトリを各プラットフォームの `skills/` ディレクトリに置くか、Agent に `SKILL.md` を執筆規範として直接読ませてください。

整合性の検証:

```bash
cd kitten-punch-screenwriting
python3 scripts/validate_skill.py
```

## 境界

- 執筆と診断のためのツールであり、脚本を自動で書き上げるボタンではありません。判断はあくまで人が行います。
- QC が返すのは証拠と位置であり、「合格/不合格」という好みの判定ではありません。
- 中国語の語感に関する規範は中国語脚本のためのものであり、翻訳や外国語での創作には別途の判断が必要です。
- 著作権のある素材は一切含まず、脚本契約やクレジットの取り決めに代わるものでもありません。

## ライセンス

MIT。[LICENSE](LICENSE) を参照してください。

---

## ビジュアル生態系マトリクス

8 つのリポジトリ、脚本から完成映像までの一本の制作チェーン。単体でも、組み合わせても使えます。5 言語の README はそれぞれ独立しており、中国語版が基準です。

| モジュール | 概要 |
|---|---|
| [Costume](https://github.com/YanKaFei/Costume-Director-Vault-Starter) | 衣装ビジュアル知識ベース：構造・素材・アイテム・コーデ |
| [Art](https://github.com/YanKaFei/art-aesthetic-vault-2.0) | アートスタイル倉庫：視覚言語を検証可能な根拠とプロンプトへ |
| [ASCII Cinema](https://github.com/YanKaFei/ascii-cinema-engine) | ASCII シネマエンジン：240×120 文字フレームと決定論的レンダリング |
| [ASCII H3](https://github.com/YanKaFei/ascii-h3-director) | ASCII／キネティックタイポ演出：一行を変形チェーンへコンパイル |
| [2D MV](https://github.com/YanKaFei/2d-limited-mv-studio) | 2D アニメ MV 工房：キャラ画像一枚、曲一本、完成映像 |
| [Virtual Heroine](https://github.com/YanKaFei/virtual-heroine-atlas) | バーチャルヒロイン図鑑：132 名のデザインと拡散の解剖 |
| [Code Animation](https://github.com/YanKaFei/code-animation-design-studio) | コードアニメーション工房：MotionIR → Remotion → MP4 |
| [Kitten Punch](https://github.com/YanKaFei/kitten-punch-screenwriting) | 脚本診断・シナリオ強化：14 段階の証拠ベース QC |

<p align="center"><sub>ビジュアル生態系マトリクス · Visual Ecosystem Matrix</sub></p>
