# Claude Code ゲーム開発リポジトリ — 日本語ガイド

このドキュメントは、本リポジトリ（[claude-code-game-development](./README.md)）の使い方を日本語で解説するものです。英語版 `README.md` の内容を踏まえつつ、「どこに何があるか」「何から読めばよいか」を素早く把握できるようにまとめています。

> 英語版オリジナル: [README.md](./README.md)

---

## 目次

- [このリポジトリは何か](#このリポジトリは何か)
- [クイックスタート（最短ルート）](#クイックスタート最短ルート)
- [ディレクトリ構成と読み方](#ディレクトリ構成と読み方)
- [ドキュメント一覧（13セクション）](#ドキュメント一覧13セクション)
- [プラグイン一覧の見方](#プラグイン一覧の見方)
- [学習パス（初級・中級・上級）](#学習パス初級中級上級)
- [プロンプト集の使い方](#プロンプト集の使い方)
- [よくある質問（FAQ）](#よくある質問faq)
- [貢献とライセンス](#貢献とライセンス)

---

## このリポジトリは何か

**Claude Code を使ったゲーム開発の学習・実践リソース集**です。以下を含みます。

- 50,000語以上の英語ドキュメント（13章構成）
- 10本以上の動作するゲームサンプル（Pong、Snake、Tetris、プラットフォーマー、マルチプレイヤー FPS など）
- 100本以上のテスト済みプロンプト
- 60種類以上のプラグイン（`plugins/` 配下）
- プロジェクトテンプレートと開発補助ツール

**前提知識**:
- JavaScript / TypeScript の基本
- HTML / CSS の基本
- ゲーム開発・Claude Code の事前経験は不要

---

## クイックスタート（最短ルート）

### 1. Claude Code をインストール

公式ドキュメント（<https://docs.claude.com/claude-code>）に従ってインストールしてください。

### 2. リポジトリをクローン

```bash
git clone https://github.com/HermeticOrmus/claude-code-game-development.git
cd claude-code-game-development
```

### 3. 最初のゲームを動かす

```bash
# Pong のサンプルへ移動（examples ディレクトリは順次追加予定の構成）
cd examples/01-simple-games/pong
npx serve .
```

ブラウザで表示されるアドレスを開けば、AI 対戦付きの Pong が遊べます。

### 4. 何が起きたか理解する

各ゲームの `PROMPTS.md` に、Claude Code に投げた実際のプロンプトが記録されています。これを読むことで「どう指示すれば AI に作ってもらえるか」を学べます。

---

## ディレクトリ構成と読み方

| パス | 内容 | 最初に見るファイル |
|------|------|--------------------|
| `README.md` | 英語の総合ガイド | この README |
| `README.ja.md` | 日本語ガイド（このファイル） | — |
| `docs/` | 13章の詳細ドキュメント | `docs/01-getting-started/` |
| `plugins/` | 60以上のプラグイン定義 | 各サブディレクトリの `README` |
| `tools/` | 開発補助ツール | `tools/README.md` |
| `DOCUMENTATION_SUMMARY.md` | ドキュメント全体の要約 | — |
| `CONTRIBUTING.md` | 貢献ガイドライン | — |
| `CODE_OF_CONDUCT.md` | 行動規範 | — |

---

## ドキュメント一覧（13セクション）

`docs/` 配下は番号順に読み進められるようになっています。

| 番号 | セクション | 主な内容 |
|------|-----------|----------|
| 01 | Getting Started | インストール、Claude Code の基本、最初のゲーム、プロンプト入門、トラブルシュート |
| 02 | Core Game Concepts | ゲームループ、状態管理、衝突判定、物理、アニメーション、カメラ |
| 03 | Graphics & Rendering | Canvas 2D、WebGL、シェーダ、パーティクル、ライティング |
| 04 | Game AI | 経路探索（A* など）、ビヘイビアツリー、FSM、プロシージャル生成、NPC |
| 05 | Audio Systems | Web Audio API、空間音響、ダイナミック BGM |
| 06 | Networking & Multiplayer | WebSocket、状態同期、ラグ補償、マッチメイキング、アンチチート |
| 07 | UI / UX | メニュー、HUD、ダイアログ、インベントリ、アクセシビリティ |
| 08 | Game Engines | Phaser、Babylon.js、Three.js、PixiJS、自作エンジン |
| 09 | Advanced Patterns | ECS、DI、イベント駆動、オブジェクトプール、セーブ／ロード |
| 10 | Performance Optimization | プロファイル、描画最適化、メモリ管理、Web Worker、モバイル最適化 |
| 11 | Testing & QA | ユニットテスト、自動プレイテスト、CI/CD |
| 12 | Deployment | Web/モバイル/デスクトップ配信、収益化、アナリティクス |
| 13 | Case Studies | プラットフォーマー、パズル、マルチプレイヤー FPS、RPG の制作実例 |

### 初心者におすすめの読書順

1. `docs/01-getting-started/claude-code-fundamentals.md`
2. `docs/01-getting-started/first-game-in-10-minutes.md`
3. `docs/01-getting-started/prompt-engineering-for-games.md`
4. `docs/02-core-game-concepts/game-loops-and-timing.md`
5. `docs/02-core-game-concepts/state-management.md`
6. その後、興味のあるトピックへ

### 経験者向け

- アーキテクチャ → `docs/09-advanced-patterns/`
- 性能最適化 → `docs/10-performance-optimization/`
- マルチプレイヤー → `docs/06-networking-multiplayer/`
- 実例 → `docs/13-case-studies/`

---

## プラグイン一覧の見方

`plugins/` 配下には、用途別に60以上のプラグイン構成が用意されています。代表例:

- `game-development/` — ゲーム開発全般
- `frontend-mobile-development/` — フロントエンド／モバイル
- `backend-api-security/` — バックエンドとセキュリティ
- `tdd-workflows/` — テスト駆動開発
- `code-review-ai/` — AI コードレビュー
- `cicd-automation/` — CI/CD 自動化
- `performance-testing-review/` — 性能テスト

各プラグインは `agents/` などのサブディレクトリを持ち、Claude Code 用のエージェント定義が入っています。利用したいテーマを選び、その `README` から読み始めてください。

---

## 学習パス（初級・中級・上級）

英語版 README に詳細な学習パスがあります。要点だけ日本語で紹介します。

### 初級（4週間 / 1日2〜3時間）

- 第1週: 環境構築、Pong / Snake を写経
- 第2週: 衝突判定と物理を学び、Breakout / Asteroids を制作
- 第3週: Tetris / Flappy Bird で状態管理とプロシージャル生成
- 第4週: オリジナル小作品を1本作って Web 公開

### 中級（追加で4週間）

- プラットフォーマー、タワーディフェンスを制作
- 性能最適化、ECS、ローグライク、セーブ／ロードまで

### 上級（さらに4週間）

- 3D（Three.js / Babylon.js）
- マルチプレイヤー FPS（クライアント・サーバー両方）
- 商用クオリティの完成品を1本リリース

---

## プロンプト集の使い方

`prompts/` ディレクトリ（英語版 README に記載）には、用途別に整理された100本以上のプロンプトがあります。

- **初期化系**: プロジェクト雛形の生成
- **機能開発系**: ゲームシステムの構築
- **デバッグ系**: 不具合の特定と修正
- **最適化系**: 性能改善
- **リファクタ系**: 構造改善

それぞれのプロンプトには、想定される出力、よくある問題、別パターンが併記されています。**そのままコピペするのではなく、自分のプロジェクトに合わせて要件を埋め込む**のが効果的です。

---

## よくある質問（FAQ）

**Q. Claude Code は有料ですか？**
A. 無料・有料の両プランがあります。学習用途なら無料でも十分です。

**Q. AI が本当にゲームを丸ごと作れる？**
A. 適切なプロンプトを与えれば、動くゲームを生成できます。ただし、最終的な調整・デザイン判断は人間の役割です。

**Q. 商用利用できますか？**
A. MIT ライセンスなので可能です。クレジットは推奨ですが必須ではありません。

**Q. 3D / モバイル / マルチプレイヤーも作れますか？**
A. すべて可能です。`docs/08-game-engines/`、`docs/12-deployment-distribution/`、`docs/06-networking-multiplayer/` を参照してください。

**Q. つまずいたら？**
A. 各章のトラブルシュート、`docs/01-getting-started/troubleshooting-common-issues.md`、または GitHub Discussions で質問してください。

---

## 貢献とライセンス

- 貢献ガイド: [CONTRIBUTING.md](./CONTRIBUTING.md)
- 行動規範: [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)
- ライセンス: [MIT License](./LICENSE)

日本語訳の改善 PR も歓迎します。誤訳や追記したい項目があれば、Issue または PR でお知らせください。

---

**Happy Game Development! ゲーム開発を楽しんでください。**
