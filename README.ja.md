# Awesome Redmine AI（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English README](README.md)

**Redmine で AI を活用する**ためのリソースの厳選リストです。AI プラグイン、AI エージェントから Redmine のチケットを操作する MCP サーバー、ローカル LLM 構成、自動化、GitHub 連携、そしてそれらを支える API クライアントやプラグインをまとめています。できるだけ公式／プロジェクトの耐久性のある URL を優先しています。

**発見・学習用のリストです。** Redmine の AI 関連プロジェクトの多くは新しく小規模です。導入前に、お使いの Redmine のバージョンとの互換性と、LLM にどのデータが送られるかを確認してください。バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [公式・ディストリビューション](#公式ディストリビューション)
- [AI プラグイン（Redmine 内で動作）](#ai-プラグインredmine-内で動作)
- [MCP サーバー（AI エージェント → Redmine）](#mcp-サーバーai-エージェント--redmine)
- [ローカル LLM 構成](#ローカル-llm-構成)
- [自動化・ワークフロー](#自動化ワークフロー)
- [GitHub・チャット連携](#githubチャット連携)
- [API クライアント](#api-クライアント)
- [検索・ナレッジ系プラグイン（AI と相性が良いもの）](#検索ナレッジ系プラグインai-と相性が良いもの)
- [関連リスト](#関連リスト)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## 公式・ディストリビューション

- [Redmine（英語）](https://www.redmine.org/) ![](https://shvyac.github.io/b/redmine/redmine.svg) - オープンソースのプロジェクト管理・課題管理システム（Ruby on Rails）。（[GitHub ミラー](https://github.com/redmine/redmine)）
- [Redmine プラグインディレクトリ（英語）](https://www.redmine.org/plugins) - 公式のプラグイン一覧。
- [Redmine REST API（英語）](https://www.redmine.org/projects/redmine/wiki/Rest_api) - 公式 REST API ドキュメント。以下の MCP サーバーやクライアントはすべてこれを利用。
- [RedMica](https://www.redmica.jp/) ![](https://shvyac.github.io/b/redmica/redmica.svg) - Redmine の次期バージョンの機能を先取りした互換ディストリビューション（ファーエンドテクノロジー）。（[GitHub](https://github.com/redmica/redmica)）
- [Redmine 公式 Docker イメージ（英語）](https://github.com/docker-library/redmine) ![](https://shvyac.github.io/b/docker-library/redmine.svg) - 公式コンテナイメージ。AI 連携の検証環境づくりに便利。

---

## AI プラグイン（Redmine 内で動作）

- [Redmine AI Helper（英語）](https://github.com/haru/redmine_ai_helper) ![](https://shvyac.github.io/b/haru/redmine_ai_helper.svg) - 最も充実した AI プラグイン。AI チャット、チケット／Wiki の要約、サブタスク生成、入力補完、誤字チェック、リポジトリのコード説明、プロジェクト健全性レポート（グラフ付き、PDF／Markdown 出力）、Office 添付ファイルを Markdown として AI に渡す機能、MCP サーバー機能、Qdrant による類似・重複チケット検索。OpenAI 互換プロバイダー経由で Ollama を使えば完全オフライン運用も可能。
- [Redmine AI Summary（英語）](https://github.com/tuzumkuru/redmine_ai_summary) ![](https://shvyac.github.io/b/tuzumkuru/redmine_ai_summary.svg) - チケットの AI 要約を生成。
- [Redmine AI Assistant（英語）](https://github.com/carolcoral/redmine_ai_assistant) ![](https://shvyac.github.io/b/carolcoral/redmine_ai_assistant.svg) - 他の Redmine プラグインから共通で呼び出せる AI 機能の基盤。
- [Redmine Local AI（英語）](https://github.com/juniorssalvador/redmine_local_ai) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/juniorssalvador/redmine_local_ai.svg) - オンプレミスの Ollama モデルで Redmine にセマンティック検索と要約を追加するプラグイン。データをサーバー外へ送らない。Redmine プラグインディレクトリ掲載（Redmine 7.1 / 6.x / 5.x 対応）。
- [Redmine GTT Assistant（英語）](https://github.com/gtt-project/redmine_gtt_assistant) ![](https://shvyac.github.io/b/gtt-project/redmine_gtt_assistant.svg) - GTT（地理情報タスク管理）向け Redmine 構成用の「スマートアシスタント」。
- [Redmine Agent（英語）](https://github.com/adhi-software/redmine_agent) ![](https://shvyac.github.io/b/adhi-software/redmine_agent.svg) - 任意の LLM をバックエンドに設定し、自然言語で Redmine を問い合わせる AI エージェント。カスタムエージェント、定期実行エージェント、チャットへの添付ファイルに対応（Redmine 7.0）。併用プラグイン [redmine_mcp](https://github.com/adhi-software/redmine_mcp) ![](https://shvyac.github.io/b/adhi-software/redmine_mcp.svg) が必要。
- [RedmineUP Agent（英語）](https://www.redmineup.com/pages/plugins/agent) - RedmineUP 製のプラグイン（ライセンスはベンダーページを参照）。チケット編集画面での返信下書き、チケット／Wiki／フォーラム／バージョンの AI 要約、Claude・ChatGPT・Codex・Gemini CLI 向けの MCP サーバー内蔵、AI 利用統計（Redmine 7.0／6.1）。
- [Plugin Compatibility Check（英語）](https://github.com/kbymhrs/redmine_plugin_check) ![](https://shvyac.github.io/b/kbymhrs/redmine_plugin_check.svg) - Redmine アップグレード前に、導入済みプラグインを読み取り専用で静的解析（3.x〜7.x 対応）。AI 向け Markdown レポートを出力し、OpenAI 互換 API（ローカル LLM も可）での AI 分析にも対応。（[解説記事](https://zenn.dev/kbymhrs/articles/redmine-plugin-compatibility-check)）

---

## MCP サーバー（AI エージェント → Redmine）

MCP 対応のエージェント（Claude、Cursor、OpenCode、Cline、Continue、Qwen Code など）から、Redmine のチケット・プロジェクト・Wiki・作業時間を操作できます。

- [mcp-redmine（英語）](https://github.com/runekaagaard/mcp-redmine) ![](https://shvyac.github.io/b/runekaagaard/mcp-redmine.svg) - Redmine API のほぼ 100% をカバー（Python）。
- [redmine-mcp-server（jztan）（英語）](https://github.com/jztan/redmine-mcp-server) ![](https://shvyac.github.io/b/jztan/redmine-mcp-server.svg) - チケット・プロジェクト・Wiki・工数・アジャイルボード・CRM・RedmineUP Helpdesk チケットに対応。OAuth2 による複数ユーザー対応（Python）。
- [mcp-server-redmine（英語）](https://github.com/yonaka15/mcp-server-redmine) ![](https://shvyac.github.io/b/yonaka15/mcp-server-redmine.svg) - Redmine 用 MCP サーバー（TypeScript）。
- [redmine-cli（英語）](https://github.com/aarondpn/redmine-cli) ![](https://shvyac.github.io/b/aarondpn/redmine-cli.svg) - AI エージェント向け Skills と MCP 連携を備えた Redmine CLI（Go）。
- [redmine_tui（RedmineUP）（英語）](https://github.com/redmineup/redmine_tui) ![](https://shvyac.github.io/b/redmineup/redmine_tui.svg) - RedmineUP 公式のターミナル UI 兼 CLI（Rust 製の単一バイナリ）。権限ポリシー（既定は `readonly`）と信頼できない内容のマーキング付きで、コーディングエージェントがチケットを読み書きできる。
- [rmine（英語）](https://github.com/mehboobali98/rmine) ![](https://shvyac.github.io/b/mehboobali98/rmine.svg) - 開発者とコーディングエージェントの両方を想定した Redmine CLI。複数サーバーのプロファイルと、インストール可能な Claude Code スキル付き（Go）。
- [rdm（whizystems/redmine-cli）（英語）](https://github.com/whizystems/redmine-cli) ![](https://shvyac.github.io/b/whizystems/redmine-cli.svg) - エージェント優先の Redmine CLI。LLM 向け Markdown 出力、パイプライン向け JSON 形式、再利用できるエージェントスキル付き。
- [redmine-mcp-server（onozaty）（英語）](https://github.com/onozaty/redmine-mcp-server) ![](https://shvyac.github.io/b/onozaty/redmine-mcp-server.svg) - Redmine REST API を網羅的に扱える MCP サーバー。Wiki ページへのファイル添付にも対応（TypeScript）。
- [agama-redmine-mcp（英語）](https://github.com/0xkillaflow/agama-redmine-mcp) ![](https://shvyac.github.io/b/0xkillaflow/agama-redmine-mcp.svg) - 自然言語の指示でチケットを操作（TypeScript）。
- [mcp-for-redmine（英語）](https://github.com/chspower1/mcp-for-redmine) ![](https://shvyac.github.io/b/chspower1/mcp-for-redmine.svg) - Redmine 用 MCP サーバー（TypeScript）。
- [mcp-redmine-oauth（英語）](https://github.com/tuzumkuru/mcp-redmine-oauth) ![](https://shvyac.github.io/b/tuzumkuru/mcp-redmine-oauth.svg) - OAuth 認証対応の MCP サーバー。下書きツールは入力済みの Redmine フォームへのリンクを返し、ユーザーが送信するまで保存されない（Python）。
- [redmine_mcp_plugin（英語）](https://github.com/joaoperfig/redmine_mcp_plugin) ![](https://shvyac.github.io/b/joaoperfig/redmine_mcp_plugin.svg) - MCP サーバーを Redmine のプラグインとして動かす（`/mcp` で Streamable HTTP）。Redmine のユーザー・権限・OAuth2 スコープをそのまま使い、初期状態は読み取り専用（Redmine 6.1 以降、Ruby）。
- [redmine-mcp（snowild）（英語）](https://github.com/snowild/redmine-mcp) ![](https://shvyac.github.io/b/snowild/redmine-mcp.svg) - Redmine 連携用 MCP サーバー（Python）。
- [redmine-ts（英語）](https://github.com/moddi3/redmine-ts) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/moddi3/redmine-ts.svg) - Redmine REST API 用の型付き TypeScript SDK と、それを土台にした MCP サーバー。Claude・ChatGPT・コーディングエージェントから Redmine を操作できる（TypeScript）。
- [redmine_mcp（hsbt）（英語）](https://github.com/hsbt/redmine_mcp) ![](https://shvyac.github.io/b/hsbt/redmine_mcp.svg) - Redmine に MCP エンドポイントを追加するプラグイン。Claude Code などの AI エージェントからチケットの検索・閲覧・作成・更新と Wiki ページの閲覧ができる（Ruby）。
- [mcp_redmine（gabera）（英語）](https://github.com/gabera/mcp_redmine) ![](https://shvyac.github.io/b/gabera/mcp_redmine.svg) - Redmine 内の `/mcp` で MCP サーバーを動かすプラグイン。Redmine 標準の OAuth2 で各ユーザーの権限のまま、Claude・Copilot・ChatGPT などに REST API 全体を公開。別サーバー不要（Redmine 6.1 以降、Ruby）。

---

## ローカル LLM 構成

AI 側を手元のハードウェアで動かし、チケットのデータを社外に出さない構成。

- [Ollama（英語）](https://ollama.com/) ![](https://shvyac.github.io/b/ollama/ollama.svg) - OpenAI 互換 API を持つ最も手軽なローカルモデル実行環境（Redmine AI Helper の OpenAI 互換プロバイダーで利用可能）。（[GitHub](https://github.com/ollama/ollama)）
- [llama.cpp（英語）](https://github.com/ggml-org/llama.cpp) ![](https://shvyac.github.io/b/ggml-org/llama.cpp.svg) - OpenAI 互換サーバー（`llama-server`）付きの C/C++ 推論エンジン。
- [Qdrant（英語）](https://qdrant.tech/) ![](https://shvyac.github.io/b/qdrant/qdrant.svg) - セルフホスト可能なベクトル DB。Redmine AI Helper の類似チケット検索で使用。（[GitHub](https://github.com/qdrant/qdrant)）
- [OpenCode（英語）](https://opencode.ai/) ![](https://shvyac.github.io/b/anomalyco/opencode.svg) - オープンソースのターミナル型コーディングエージェント。Redmine 用 MCP サーバーを追加すれば、ローカルモデルでチケットの参照・更新が可能。（[GitHub](https://github.com/anomalyco/opencode)）
- [Cline（英語）](https://cline.bot/) ![](https://shvyac.github.io/b/cline/cline.svg) - MCP と Ollama に対応した自律型コーディングエージェント（VS Code／CLI）。（[GitHub](https://github.com/cline/cline)）
- [Continue（英語）](https://github.com/continuedev/continue) ![](https://shvyac.github.io/b/continuedev/continue.svg) - MCP 対応の IDE／CLI 向けオープンソースコーディングエージェント（開発元は Cursor に合流。オープンソースのコードは引き続き公開）。
- [Qwen Code（英語）](https://github.com/QwenLM/qwen-code) ![](https://shvyac.github.io/b/QwenLM/qwen-code.svg) - Qwen3-Coder 向けに調整されたターミナル型コーディングエージェント。MCP 対応。
- [Langfuse（英語）](https://langfuse.com/) ![](https://shvyac.github.io/b/langfuse/langfuse.svg) - セルフホスト可能な LLM 監視・評価基盤。Redmine AI Helper の利用状況を記録可能。（[GitHub](https://github.com/langfuse/langfuse)）

---

## 自動化・ワークフロー

- [n8n（英語）](https://n8n.io/) ![](https://shvyac.github.io/b/n8n-io/n8n.svg) - AI／MCP 機能を備えたセルフホスト可能なワークフロー自動化ツール。HTTP Request ノードと REST API で Redmine と連携（例: 新規チケット → ローカル LLM で分類 → チャット通知）。（[GitHub](https://github.com/n8n-io/n8n)）
- [Redmine Custom Workflows（英語）](https://github.com/anteo/redmine_custom_workflows) ![](https://shvyac.github.io/b/anteo/redmine_custom_workflows.svg) - チケットやプロジェクトのイベントに Ruby の処理を追加。LLM API を呼び出す場所として使える。
- [Redmine Periodic Task（英語）](https://github.com/jperelli/Redmine-Periodic-Task) ![](https://shvyac.github.io/b/jperelli/Redmine-Periodic-Task.svg) - 定期的にチケットを自動作成。

---

## GitHub・チャット連携

- [redmine_github_hook（英語）](https://github.com/koppen/redmine_github_hook) ![](https://shvyac.github.io/b/koppen/redmine_github_hook.svg) - GitHub への push を Redmine に通知し、コミットとチケットを紐づけ。
- [redmine_github](https://github.com/agileware-jp/redmine_github) ![](https://shvyac.github.io/b/agileware-jp/redmine_github.svg) - 手元の Redmine とリモートの GitHub リポジトリを接続（アジャイルウェア）。
- [Redmine Git Hosting（英語）](https://github.com/redmine-git-hosting/redmine_git_hosting) ![](https://shvyac.github.io/b/redmine-git-hosting/redmine_git_hosting.svg) - Redmine から Git リポジトリをホスティング。
- [redmine-slack（英語）](https://github.com/sciyoshi/redmine-slack) ![](https://shvyac.github.io/b/sciyoshi/redmine-slack.svg) - Redmine の更新を Slack に通知。

---

## API クライアント

Redmine REST API の上に、自作の LLM スクリプトやエージェントを作る場合に。

- [python-redmine（英語）](https://github.com/maxtepkeev/python-redmine) ![](https://shvyac.github.io/b/maxtepkeev/python-redmine.svg) - Redmine API 用 Python ライブラリ。
- [php-redmine-api（英語）](https://github.com/kbsali/php-redmine-api) ![](https://shvyac.github.io/b/kbsali/php-redmine-api.svg) - オブジェクト指向の PHP クライアント。v2.10 で Redmine 7.0 に対応。
- [redmine-java-api（英語）](https://github.com/taskadapter/redmine-java-api) ![](https://shvyac.github.io/b/taskadapter/redmine-java-api.svg) - Redmine API 用 Java クライアント。
- [arcli（英語）](https://github.com/mightymatth/arcli) ![](https://shvyac.github.io/b/mightymatth/arcli.svg) - Redmine CLI（Go）。

---

## 検索・ナレッジ系プラグイン（AI と相性が良いもの）

データが整理され検索しやすいほど、AI も Redmine の情報を活用しやすくなります。

- [Redmine Full Text Search](https://github.com/clear-code/redmine_full_text_search) ![](https://shvyac.github.io/b/clear-code/redmine_full_text_search.svg) - Groonga／PGroonga／Mroonga による高速全文検索（日本語に強い。クリアコード）。v2.0.3 で Redmine 7.0 に対応し、PostgreSQL + PGroonga での実験的なセマンティック検索を追加。
- [Redmine Elasticsearch（英語）](https://github.com/Restream/redmine_elasticsearch) ![](https://shvyac.github.io/b/Restream/redmine_elasticsearch.svg) - Elasticsearch による全文検索。
- [Redmine Knowledgebase（英語）](https://github.com/alexbevi/redmine_knowledgebase) ![](https://shvyac.github.io/b/alexbevi/redmine_knowledgebase.svg) - Redmine 内のナレッジベース記事。
- [Additionals（英語）](https://github.com/alphanodes/additionals) ![](https://shvyac.github.io/b/alphanodes/additionals.svg) - ダッシュボード、Wiki マクロ、他プラグイン用の共通ライブラリ（AlphaNodes）。
- [Additional Tags（英語）](https://github.com/alphanodes/additional_tags) ![](https://shvyac.github.io/b/alphanodes/additional_tags.svg) - チケットと Wiki ページにタグを追加。

---

## 関連リスト

- [alexandermeindl/awesome-redmine（英語）](https://github.com/alexandermeindl/awesome-redmine) ![](https://shvyac.github.io/b/alexandermeindl/awesome-redmine.svg) - Redmine 全般のツール・プラグイン・テーマ（2022年以降更新なし）。
- [shvyac/awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/shvyac/awesome-local-llm.svg) - ローカル LLM のエンジン・アプリ・エージェント集。
- [punkpeye/awesome-mcp-servers（英語）](https://github.com/punkpeye/awesome-mcp-servers) ![](https://shvyac.github.io/b/punkpeye/awesome-mcp-servers.svg) - あらゆる種類の MCP サーバー集。
- [awesome-selfhosted/awesome-selfhosted（英語）](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - セルフホスト用ソフト全般。
- [sindresorhus/awesome（英語）](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - Awesome のメタリスト。

---

## コントリビューション

コントリビューション歓迎です。リソース追加、リンク切れ修正、カテゴリ提案はプルリクエストでどうぞ。

**公式／プロジェクトの耐久性のある URL**、短い説明、継続的にメンテナンスされているプロジェクトを優先してください。GitHub のプロジェクトには ⭐ スター数バッジを付け、分かる範囲で対応する Redmine のバージョンと、ローカル LLM で動かせるかどうかを明記してください。可能なら `README.md` と `README.ja.md` の両方を更新してください。

---

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
