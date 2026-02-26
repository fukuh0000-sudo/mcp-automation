# mcp-automation

MCP (Model Context Protocol) サーバーの設定・活用例をまとめたリポジトリです。

## 接続済み MCP サーバー一覧

| MCP サーバー | 用途 |
|---|---|
| [filesystem](#filesystem) | ローカルファイルシステムの操作 |
| [brave](#brave) | Brave Search による Web 検索 |
| [playwright](#playwright) | ブラウザ自動化・スクレイピング |
| [firecrawl](#firecrawl) | Web クローリング・コンテンツ抽出 |
| [github](#github) | GitHub API 操作（リポジトリ・PR・Issue 管理） |
| [markitdown](#markitdown) | 各種ファイルを Markdown に変換 |

---

## 各 MCP サーバーの詳細

### filesystem

ローカルのファイルシステムを安全に読み書きするための MCP サーバー。

**主な機能:**
- ファイル・ディレクトリの読み取り / 作成 / 更新 / 削除
- ディレクトリツリーの表示
- ファイル検索（パターンマッチ）
- 許可ディレクトリ内に限定した安全なアクセス制御

**主なユースケース:**
- ローカルプロジェクトのファイル編集補助
- ログファイルの確認・解析
- 設定ファイルの自動生成

---

### brave

Brave Search API を使った Web 検索 MCP サーバー。

**主な機能:**
- Web 検索（一般 Web 検索）
- ローカル検索（地図・店舗情報など）

**主なユースケース:**
- 最新情報の調査・リサーチ
- 技術ドキュメントの検索
- 近隣施設・サービスの検索

---

### playwright

Microsoft Playwright を使ったブラウザ自動操作 MCP サーバー。

**主な機能:**
- ブラウザの起動・操作（クリック、入力、スクロール）
- スクリーンショット取得
- フォーム送信・ダイアログ処理
- ネットワークリクエストの監視
- JavaScript の実行

**主なユースケース:**
- Web アプリケーションの E2E テスト自動化
- Web スクレイピング（JavaScript レンダリングが必要なサイト）
- ブラウザ操作の自動化（RPA）

---

### firecrawl

Firecrawl を使った高精度な Web クローリング・コンテンツ抽出 MCP サーバー。

**主な機能:**
- 単一 URL のスクレイピング（Markdown 形式で取得）
- サイト全体のクローリング
- URL マッピング（サイト構造の把握）
- キーワード検索 + コンテンツ取得
- LLM を使ったデータ抽出

**主なユースケース:**
- ドキュメントサイトの一括取得
- 競合サイト・価格情報の収集
- 構造化データの抽出（製品情報、記事など）

---

### github

GitHub REST API を MCP 経由で操作するサーバー。

**主な機能:**
- リポジトリの作成・管理
- ファイルの作成・更新（コミット）
- Issue / Pull Request の作成・更新・レビュー
- ブランチ管理
- コード検索・リポジトリ検索

**主なユースケース:**
- CI/CD パイプラインの補助
- Issue / PR の自動作成・管理
- コードレビューの自動化
- リポジトリ管理の効率化

---

### markitdown

Microsoft MarkItDown を使って各種ファイルを Markdown 形式に変換する MCP サーバー。

**主な機能:**
- PDF → Markdown 変換
- Word (.docx) → Markdown 変換
- Excel (.xlsx) → Markdown 変換
- PowerPoint (.pptx) → Markdown 変換
- HTML → Markdown 変換
- 画像・音声ファイルのメタデータ取得

**主なユースケース:**
- ドキュメントの LLM 入力への前処理
- 既存資料のテキスト抽出
- 多形式ドキュメントの統一管理

---

## 参考リンク

- [Model Context Protocol (MCP) 公式ドキュメント](https://modelcontextprotocol.io/)
- [MCP サーバー一覧 (公式)](https://github.com/modelcontextprotocol/servers)
- [Claude Code ドキュメント](https://docs.anthropic.com/ja/docs/claude-code)
