# Antigravity Awesome Skills: 全体概要および機能詳細レポート

本レポートは、リポジトリ「Antigravity Awesome Skills (バージョン5.6.0)」がどのようなものであり、エンドユーザー（開発者や設計者など）にとって何ができるのかを、一切の要約や省略を行わずに詳細に解説するものです。

---

## 1. Antigravity Awesome Skills とは何か？

このプロジェクトは、AIコーディングアシスタント（Claude Code、Gemini CLI、Cursorなど）を「フルスタックのデジタルエージェンシー（専門家集団）」へと変貌させるための、**864以上の高品質なエージェンティック・スキル（Agentic Skills）** を集めた巨大なライブラリです。

AIエージェント自体は非常に賢いですが、特定の企業が持つ「デプロイメントプロトコル」や「AWS CloudFormationの厳密な構文」といった、具体的なツールやベストプラクティスについては学習不足であったり、文脈を欠いている場合があります。

このリポジトリで提供される「スキル」は、小さなMarkdownファイル（`SKILL.md`形式）であり、AIアシスタントに対して「この特定のタスクを、毎回完璧に実行する方法」を教え込むための指示書として機能します。

Anthropic、OpenAI、Google、Microsoft、Supabase、Vercel Labsといった公式のベストプラクティスから、コミュニティのオープンソースの知見まで、あらゆる分野の専門知識が網羅されています。

### 1.1 対応しているAIアシスタントとツールの呼び出し方法

このスキルライブラリは、エージェンティック・スキルをサポートする主要なAIコーディングアシスタントのほぼすべてで普遍的に動作するように設計されています。

各ツールでの具体的な呼び出し構文は以下の通りです。

- **Claude Code (Anthropic CLI):** `>> /skill-name help me...`（パス: `.claude/skills/`）
- **Gemini CLI (Google DeepMind):** `(ユーザープロンプト) Use skill-name...`（パス: `.gemini/skills/`）
- **Codex CLI (OpenAI):** `(ユーザープロンプト) Use skill-name...`（パス: `.codex/skills/`）
- **Antigravity IDE (Google DeepMind):** `(エージェントモード) Use skill...`（パス: `.agent/skills/`）
- **Cursor (AIネイティブIDE):** チャット内で `@skill-name`（パス: `.cursor/skills/`）
- **GitHub Copilot (VSCode拡張):** 手動でコンテンツを貼り付ける必要があります（パスの指定なし）
- **OpenCode (オープンソースCLI):** `opencode run @skill-name`（パス: `.agents/skills/`）
- **AdaL CLI (自己進化型コーディングエージェント):** スキルはオンデマンドで自動読み込みされます（パス: `.adal/skills/`）

多くの最新ツールでは、共通パスである `.agent/skills/` をデフォルトで参照します。

---

## 2. 実際にどのように使用するのか？（使用方法の詳細）

インストールコマンド（例：`npx antigravity-awesome-skills`）を実行すると、864以上のスキルファイルがローカル環境にダウンロードされますが、**それらすべてが自動的に有効化されるわけではありません**。

例えるなら、「864個の道具が入った巨大なツールボックスを購入した状態」です。ユーザーは、その時々のタスクに応じて、プロンプト内で明示的に使いたいスキル（道具）をAIアシスタントに指示する必要があります。

### 2.1 スキルの呼び出し方（プロンプトの具体例）

最新のツールでは、プロンプト内で `@skill-name` という構文を使用するのが最も確実です。

**■ 悪いプロンプトの例:**
> 「Todoアプリを作るのを手伝って」
> 「私のコードをチェックして」
> 「APIを安全にして」

これらの指示では、AIは一般的な知識で回答してしまい、特定のベストプラクティスや厳密なフォーマットに従いません。

**■ 良いプロンプトの例:**
> 「`@brainstorming` のスキルを使って、ユーザー認証とクラウド同期機能を備えたTodoアプリの設計を手伝って」
> 「`@lint-and-validate` を使って、`src/components/Button.tsx` に問題がないかチェックして」
> 「`@api-security-best-practices` を使って、`routes/api/users.js` にあるRESTエンドポイントのレビューを行って」
> 「`@brainstorming` を使って決済フローを設計し、その後 `@stripe-integration` を適用して実装して」

このように、「どのスキルを使って」「どのファイルに対して」「何をしてほしいか」を具体的に指示することで、AIは該当するスキルファイル（SKILL.md）を読み込み、そこに記述された厳格なルールや手順に従ってタスクを実行します。

### 2.2 推奨される利用開始ステップ

最初から864個すべてを把握する必要はありません。以下の手順で使い始めることが強く推奨されています。

1. **必須の「The Essentials」スキル（5つ）から始める**
   これらはすべての開発者が日常的に使用すべきスキルです。
   - `@brainstorming`: コードを書く前の要件定義と計画設計。
   - `@lint-and-validate`: コードのクリーンナップと検証。
   - `@git-pushing`: 作業の安全なコミットとプッシュ。
   - `@systematic-debugging`: システム的なアプローチでのバグ修正。
   - `@concise-planning`: タスクの整理と簡潔な計画作成。

2. **自身の役割に合った「バンドル」から5〜10個のスキルを追加する**
   （バンドルについては後述のセクションで詳細に説明します。）

3. **必要に応じてカタログから検索して使用する**
   特定の機能（例：Stripe決済の統合など）が必要になった際、都度カタログから検索し（例：`@stripe-integration`）、その場で使用します。

---

## 3. バンドル（Curated Collections）の全貌

「バンドル」とは、**別のインストールパッケージや追加のダウンロードファイルではありません**。すでにダウンロードされた860以上のスキルの中から、「この役割の人なら、まずはこのスキルの組み合わせを使うべきだ」という**推奨リスト（キュレーションされたまとまり）**のことです。

ユーザーは自身の役割（Webエンジニア、セキュリティエンジニア、創業者など）に応じて、以下のバンドルリストから3〜5個のスキルを選び、プロンプトで呼び出します。

以下に、リポジトリ内で定義されているすべてのバンドルとその中に含まれる具体的なスキルを完全に列挙します。

### 3.1 🎯 Essentials & Core（必須・コア機能）

**🚀 The "Essentials" Starter Pack（基本スターターパック）**
全員が最初に使用すべき基本スキル群。
- `concise-planning`: 常に計画から始める。
- `lint-and-validate`: コードを自動的にクリーンに保つ。
- `git-pushing`: 作業を安全に保存する。
- `kaizen`: 継続的な改善マインドセット。
- `systematic-debugging`: プロのようにデバッグする。

### 3.2 🛡️ Security & Compliance（セキュリティとコンプライアンス）

**🛡️ The "Security Engineer" Pack（セキュリティエンジニア向け）**
ペネトレーションテスト、監査、堅牢化向け。
- `ethical-hacking-methodology`: エシカルハッキングのバイブル。
- `burp-suite-testing`: Web脆弱性スキャン。
- `top-web-vulnerabilities`: OWASPに準拠した脆弱性の分類。
- `linux-privilege-escalation`: 高度なLinuxセキュリティ評価。
- `cloud-penetration-testing`: AWS/Azure/GCPのセキュリティ。
- `security-auditor`: 包括的なセキュリティ監査。
- `vulnerability-scanner`: 高度な脆弱性分析。

**🔐 The "Security Developer" Pack（セキュリティ開発者向け）**
セキュアなアプリケーションの構築向け。
- `api-security-best-practices`: セキュアなAPI設計パターン。
- `auth-implementation-patterns`: JWT、OAuth2、セッション管理。
- `backend-security-coder`: セキュアなバックエンドコーディングの実践。
- `frontend-security-coder`: XSS防止とクライアントサイドセキュリティ。
- `cc-skill-security-review`: 機能のセキュリティチェックリスト。
- `pci-compliance`: クレジットカード業界のセキュリティ基準。

### 3.3 🌐 Web Development（Web開発）

**🌐 The "Web Wizard" Pack（Webの魔法使いパック）**
モダンで高性能なWebアプリの構築向け。
- `frontend-design`: UIガイドラインと美学。
- `react-best-practices`: ReactとNext.jsのパフォーマンス最適化。
- `react-patterns`: モダンなReactのパターンと原則。
- `nextjs-best-practices`: Next.js App Routerのパターン。
- `tailwind-patterns`: Tailwind CSS v4のスタイリング手法。
- `form-cro`: コンバージョンに向けたフォームの最適化。
- `seo-audit`: Google検索での発見性を高める。

**🖌️ The "Web Designer" Pack（Webデザイナー向け）**
ピクセルパーフェクトな体験の構築向け。
- `ui-ux-pro-max`: プレミアムなデザインシステムとトークン。
- `frontend-design`: 美学のベースレイヤー。
- `3d-web-experience`: Three.jsとReact Three Fiberの魔法。
- `canvas-design`: 静的なビジュアルとポスター作成。
- `mobile-design`: モバイルファーストのデザイン原則。
- `scroll-experience`: 没入感のあるスクロール駆動の体験。

**⚡ The "Full-Stack Developer" Pack（フルスタック開発者向け）**
エンドツーエンドのWebアプリケーション開発向け。
- `senior-fullstack`: 完全なフルスタック開発ガイド。
- `frontend-developer`: React 19+ および Next.js 15+ の専門知識。
- `backend-dev-guidelines`: Node.js/Express/TypeScriptのパターン。
- `api-patterns`: REST、GraphQL、tRPCの選択基準。
- `database-design`: スキーマ設計とORMの選択。
- `stripe-integration`: 決済とサブスクリプションの統合。

### 3.4 🤖 AI & Agents（AIとエージェント）

**🤖 The "Agent Architect" Pack（エージェントアーキテクト向け）**
AIシステムと自律型エージェントの構築向け。
- `agent-evaluation`: エージェントのテストとベンチマーク。
- `langgraph`: ステートフルなエージェントワークフローの構築。
- `mcp-builder`: 独自のMCP（Model Context Protocol）ツールの作成。
- `prompt-engineering`: LLMとの対話の技術を習得。
- `ai-agents-architect`: 自律型AIエージェントの設計。
- `rag-engineer`: ベクトル検索を用いたRAGシステムの構築。

**🧠 The "LLM Application Developer" Pack（LLMアプリ開発者向け）**
本番環境向けのLLMアプリケーション構築向け。
- `llm-app-patterns`: 本番対応のLLMパターン。
- `rag-implementation`: 検索拡張生成（RAG）の実装。
- `prompt-caching`: LLMプロンプトのキャッシュ戦略。
- `context-window-management`: LLMのコンテキストを効率的に管理。
- `langfuse`: LLMの可観測性（オブザーバビリティ）とトレース。

### 3.5 🎮 Game Development（ゲーム開発）

**🎮 The "Indie Game Dev" Pack（インディーゲーム開発者向け）**
AIアシスタントを使ったゲーム構築向け。
- `game-development/game-design`: メカニクスとゲームループ。
- `game-development/2d-games`: スプライトと物理演算。
- `game-development/3d-games`: モデルとシェーダー。
- `unity-developer`: Unity 6 LTSでの開発。
- `godot-gdscript-patterns`: Godot 4 GDScriptのパターン。
- `algorithmic-art`: コードによるアセット生成。

### 3.6 🐍 Backend & Languages（バックエンドとプログラミング言語）

**🐍 The "Python Pro" Pack（Pythonプロ向け）**
バックエンドのヘビーウェイトおよびデータサイエンティスト向け。
- `python-pro`: 最新機能を備えたPython 3.12+の習得。
- `python-patterns`: イディオマティック（Pythonらしい）なコード。
- `fastapi-pro`: 高性能な非同期API。
- `fastapi-templates`: 本番環境対応のFastAPIプロジェクト。
- `django-pro`: バッテリー同梱（フルスタック）フレームワーク。
- `python-testing-patterns`: pytestを使用した包括的なテスト。
- `async-python-patterns`: Python asyncioのマスター。

**🟦 The "TypeScript & JavaScript" Pack（TS/JS開発者向け）**
モダンなWeb開発向け。
- `typescript-expert`: TypeScriptの熟練と高度な型システム。
- `javascript-pro`: ES6+を用いたモダンなJavaScript。
- `react-best-practices`: Reactのパフォーマンス最適化。
- `nodejs-best-practices`: Node.js開発の原則。
- `nextjs-app-router-patterns`: Next.js 14+のApp Router。

**🦀 The "Systems Programming" Pack（システムプログラミング向け）**
低レイヤーおよびパフォーマンスクリティカルなコード向け。
- `rust-pro`: 非同期パターンを用いたRust 1.75+。
- `go-concurrency-patterns`: Goの並行処理の習得。
- `golang-pro`: Go言語開発の専門知識。
- `memory-safety-patterns`: メモリセーフなプログラミング。
- `cpp-pro`: モダンなC++開発。

### 3.7 🦄 Product & Business（プロダクトとビジネス）

**🦄 The "Startup Founder" Pack（スタートアップ創業者向け）**
コードだけでなく、プロダクト全体の構築向け。
- `product-manager-toolkit`: RICE優先順位付け、PRDテンプレート。
- `competitive-landscape`: 競合他社の分析。
- `competitor-alternatives`: 競合比較ページの作成。
- `launch-strategy`: プロダクトのローンチ計画。
- `copywriting`: コンバージョンに繋がるマーケティングコピー。
- `stripe-integration`: 初日からの収益化（決済統合）。

**📊 The "Business Analyst" Pack（ビジネスアナリスト向け）**
データ駆動型の意思決定向け。
- `business-analyst`: AIを活用した分析とKPI。
- `startup-metrics-framework`: SaaSの指標とユニットエコノミクス。
- `startup-financial-modeling`: 3〜5年の財務予測モデル。
- `market-sizing-analysis`: TAM/SAM/SOMの計算。
- `kpi-dashboard-design`: 効果的なKPIダッシュボードの設計。

**📈 The "Marketing & Growth" Pack（マーケティングとグロース向け）**
ユーザー獲得とリテンションの促進向け。
- `content-creator`: SEOに最適化されたマーケティングコンテンツ。
- `seo-audit`: テクニカルSEOの健全性チェック。
- `programmatic-seo`: 大規模なページ生成。
- `analytics-tracking`: GA4/PostHogの正確なセットアップ。
- `ab-test-setup`: 検証による学習実験。
- `email-sequence`: 自動化されたメールキャンペーン。

### 3.8 🌧️ DevOps & Infrastructure（DevOpsとインフラストラクチャ）

**🌧️ The "DevOps & Cloud" Pack（DevOpsとクラウド向け）**
インフラストラクチャとスケーリング向け。
- `docker-expert`: コンテナとマルチステージビルドの習得。
- `aws-serverless`: AWSでのサーバーレス（Lambda、DynamoDB）。
- `kubernetes-architect`: K8sアーキテクチャとGitOps。
- `terraform-specialist`: Infrastructure as Codeの習得。
- `environment-setup-guide`: チーム向けの環境標準化。
- `deployment-procedures`: 安全なロールアウト戦略。
- `bash-linux`: ターミナル操作の魔法。

**📊 The "Observability & Monitoring" Pack（可観測性とモニタリング向け）**
本番環境の信頼性向上向け。
- `observability-engineer`: 包括的な監視システム。
- `distributed-tracing`: マイクロサービス間のリクエスト追跡。
- `slo-implementation`: サービスレベル目標（SLO）の実装。
- `incident-responder`: 迅速なインシデント対応。
- `postmortem-writing`: 責任追及をしないポストモーテム（事後分析）。
- `performance-engineer`: アプリケーションのパフォーマンス最適化。

### 3.9 📊 Data & Analytics（データと分析）

**📊 The "Data & Analytics" Pack（データと分析パック）**
数値の理解向け。
- `analytics-tracking`: GA4/PostHogの正確なセットアップ。
- `claude-d3js-skill`: D3.jsを使った美しいカスタムデータ視覚化。
- `sql-pro`: クラウドネイティブデータベース向けのモダンなSQL。
- `postgres-best-practices`: PostgreSQLの最適化。
- `ab-test-setup`: 検証された学習。
- `database-architect`: ゼロからのデータベース設計。

**🔄 The "Data Engineering" Pack（データエンジニアリング向け）**
データパイプラインの構築向け。
- `data-engineer`: データパイプラインアーキテクチャ。
- `airflow-dag-patterns`: Apache AirflowのDAG。
- `dbt-transformation-patterns`: アナリティクスエンジニアリング。
- `vector-database-engineer`: RAG向けのベクトルデータベース。
- `embedding-strategies`: 埋め込みモデルの選択。

### 3.10 🎨 Creative & Content（クリエイティブとコンテンツ）

**🎨 The "Creative Director" Pack（クリエイティブディレクター向け）**
ビジュアル、コンテンツ、ブランディング向け。
- `canvas-design`: ポスターや図表の生成。
- `frontend-design`: UIの美学。
- `content-creator`: SEOに最適化されたブログ記事。
- `copy-editing`: 文章の推敲。
- `algorithmic-art`: コードで生成されたマスターピース。
- `interactive-portfolio`: 仕事を獲得できるポートフォリオ作成。

### 3.11 🐞 Quality Assurance（品質保証）

**🐞 The "QA & Testing" Pack（QAとテスト向け）**
ユーザーが触れる前にシステムを破壊（テスト）する向け。
- `test-driven-development`: Red、Green、Refactor（テスト駆動開発）。
- `systematic-debugging`: シャーロック・ホームズのようなデバッグ。
- `browser-automation`: Playwrightを使ったエンドツーエンド（E2E）テスト。
- `e2e-testing-patterns`: 信頼性の高いE2Eテストスイート。
- `ab-test-setup`: 検証された実験。
- `code-review-checklist`: PR（プルリクエスト）でのバグ発見。
- `test-fixing`: 失敗しているテストの体系的な修正。

### 3.12 🔧 Specialized Packs（専門特化パック）

**📱 The "Mobile Developer" Pack（モバイル開発者向け）**
iOS、Android、クロスプラットフォームアプリ向け。
- `mobile-developer`: クロスプラットフォームモバイル開発。
- `react-native-architecture`: Expoを用いたReact Native。
- `flutter-expert`: Flutterによるマルチプラットフォームアプリ。
- `ios-developer`: SwiftによるiOS開発。
- `app-store-optimization`: App StoreおよびPlay StoreのASO。

**🔗 The "Integration & APIs" Pack（統合とAPI向け）**
サービスの接続と連携の構築向け。
- `stripe-integration`: 決済とサブスクリプション。
- `twilio-communications`: SMS、音声、WhatsApp。
- `hubspot-integration`: CRM統合。
- `plaid-fintech`: 銀行口座連携とACH。
- `algolia-search`: 検索機能の実装。

**🎯 The "Architecture & Design" Pack（アーキテクチャと設計向け）**
システム設計と技術的決定向け。
- `senior-architect`: 包括的なソフトウェアアーキテクチャ。
- `architecture-patterns`: クリーンアーキテクチャ、DDD、ヘキサゴナル。
- `microservices-patterns`: マイクロサービスアーキテクチャ。
- `event-sourcing-architect`: イベントソーシングとCQRS。
- `architecture-decision-records`: 技術的決定のドキュメント化（ADR）。

### 3.13 🧰 Maintainer & OSS（メンテナーとオープンソース）

**🛠️ The "OSS Maintainer" Pack（OSSメンテナー向け）**
公開リポジトリにクリーンな変更を反映させる向け。
- `commit`: 高品質なコンベンショナルコミット。
- `create-pr`: レビュー準備が整ったコンテキストを持つPRの作成。
- `requesting-code-review`: ターゲットを絞った高品質なレビューの要求。
- `receiving-code-review`: 技術的な厳密さを持ってフィードバックを適用。
- `changelog-automation`: リリースノートと変更履歴の一貫性を保つ。
- `git-advanced-workflows`: リベース、チェリーピック、バイセクト、リカバリー。
- `documentation-templates`: ドキュメントと引き継ぎの標準化。

**🧱 The "Skill Author" Pack（スキル作成者向け）**
高品質なSKILL.mdアセットの作成とメンテナンス向け。
- `skill-creator`: 効果的な新しいスキルの設計。
- `skill-developer`: トリガー、フック、スキルのライフサイクルの実装。
- `writing-skills`: スキル指示の明確さと構造の改善。
- `documentation-generation-doc-generate`: メンテナンス可能な技術ドキュメントの生成。
- `lint-and-validate`: 編集後の品質検証。
- `verification-before-completion`: 作業完了を宣言する前の変更確認。

---

## 4. ワークフロー（Antigravity Workflows）の全貌

「バンドル」が「どのスキルを使うべきか（What）」を提示するツールボックスであるのに対し、「ワークフロー」は「**それらのスキルをどのような順番で組み合わせて具体的な目標を達成するか（How）**」を示す、ステップバイステップの実行プレイブック（手順書）です。

現在のリポジトリには、以下の4つの主要なワークフローが定義されています。

### 4.1 SaaS MVPをリリースする (Ship a SaaS MVP)
本番環境を見据えた最小限のSaaSプロダクトを構築し、リリースするための手順です。
（関連バンドル：Essentials、Full-Stack Developer、QA & Testing、DevOps & Cloud）

1. **スコープの計画**
   - 目的：MVPの境界と受け入れ基準の定義。
   - 使用スキル：`@brainstorming`、`@concise-planning`、`@writing-plans`
2. **バックエンドとAPIの構築**
   - 目的：コアドメイン、API、認証基盤の実装。
   - 使用スキル：`@backend-dev-guidelines`、`@api-patterns`、`@database-design`
3. **フロントエンドの構築**
   - 目的：明確なUX状態を持つコアユーザーフローの出荷。
   - 使用スキル：`@frontend-developer`、`@react-patterns`、`@frontend-design`
4. **テストと検証**
   - 目的：リリース前の重要なユーザージャーニーのカバー。
   - 使用スキル：`@test-driven-development`、`@browser-automation`
5. **安全なリリース**
   - 目的：可観測性とロールバック計画を持ったリリース。
   - 使用スキル：`@deployment-procedures`、`@observability-engineer`

### 4.2 Webアプリのセキュリティ監査 (Security Audit for a Web App)
スコープ定義から修正の検証まで、焦点を絞ったセキュリティレビューを実行する手順です。
（関連バンドル：Security Engineer、Security Developer、Observability & Monitoring）

1. **スコープと脅威モデルの定義**
   - 目的：アセット、トラストバウンダリ、攻撃経路の特定。
   - 使用スキル：`@ethical-hacking-methodology`、`@threat-modeling-expert`、`@attack-tree-construction`
2. **認証とアクセス制御のレビュー**
   - 目的：アカウント乗っ取りや認可フローの欠陥の検出。
   - 使用スキル：`@broken-authentication`、`@auth-implementation-patterns`、`@idor-testing`
3. **APIと入力セキュリティの評価**
   - 目的：影響度の高いAPIやインジェクション脆弱性の発見。
   - 使用スキル：`@api-security-best-practices`、`@api-fuzzing-bug-bounty`、`@top-web-vulnerabilities`
4. **堅牢化と検証**
   - 目的：発見事項を修正に変換し、緩和策が機能していることの証拠を検証。
   - 使用スキル：`@security-auditor`、`@sast-configuration`、`@verification-before-completion`

### 4.3 AIエージェントシステムの構築 (Build an AI Agent System)
測定可能な信頼性を持つ、本番環境レベルのAIエージェントを設計および提供する手順です。
（関連バンドル：Agent Architect、LLM Application Developer、Data Engineering）

1. **ターゲットとなる振る舞いとKPIの定義**
   - 目的：品質、レイテンシ、失敗の閾値を設定。
   - 使用スキル：`@ai-agents-architect`、`@agent-evaluation`、`@product-manager-toolkit`
2. **検索（Retrieval）とメモリの設計**
   - 目的：信頼性の高い検索とコンテキストアーキテクチャの構築。
   - 使用スキル：`@llm-app-patterns`、`@rag-implementation`、`@vector-database-engineer`
3. **オーケストレーションの実装**
   - 目的：決定論的なオーケストレーションとツールの境界を実装。
   - 使用スキル：`@langgraph`、`@mcp-builder`、`@workflow-automation`
4. **評価とイテレーション**
   - 目的：構造化されたループで弱点を改善。
   - 使用スキル：`@agent-evaluation`、`@langfuse`、`@kaizen`

### 4.4 QAとブラウザ自動化 (QA and Browser Automation)
CI環境において、決定論的な実行が可能な回復力のあるブラウザ自動テストを作成する手順です。
（関連バンドル：QA & Testing、Full-Stack Developer）

1. **テスト戦略の準備**
   - 目的：ジャーニー、フィクスチャ、実行環境のスコープ決定。
   - 使用スキル：`@e2e-testing-patterns`、`@test-driven-development`
2. **ブラウザテストの実装**
   - 目的：安定したセレクタを用いた堅牢なテストカバレッジの構築。
   - 使用スキル：`@browser-automation`
3. **トリアージと堅牢化**
   - 目的：不安定（Flaky）な動作を排除し、再現性を強制。
   - 使用スキル：`@systematic-debugging`、`@test-fixing`、`@verification-before-completion`

---

## 5. まとめ：何ができるようになるのか？

このリポジトリを導入し適切に使用することで、エンドユーザーは以下の恩恵を受けられます。

1. **AIの回答品質の劇的な向上**: 汎用的な回答ではなく、特定の技術スタックや業界標準（OWASP、Next.js公式など）に完全に準拠した、高度に専門的なコードや設計書をAIに出力させることができます。
2. **役割の拡張**: 普段はフロントエンドエンジニアであっても、`@security-auditor` を使ってプロのセキュリティ監査を行ったり、`@kubernetes-architect` を使ってインフラの設計を行ったりと、自分一人で「フルスタックのチーム」を持っているかのように振る舞うことができます。
3. **タスクの体系化**: 「ワークフロー」に従うことで、行き当たりばったりのコーディングではなく、要件定義から設計、実装、テスト、デプロイに至るまで、プロフェッショナルなソフトウェア開発のライフサイクル全体をAIと共に実行できるようになります。

AIアシスタントを単なる「便利なチャットボット」から、「厳格な基準を持った専門の共同作業者」へとアップグレードするための強力なフレームワーク、それが「Antigravity Awesome Skills」です。