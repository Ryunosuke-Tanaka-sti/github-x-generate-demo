# ブログ記事 X 投稿自動生成システム

ブログ記事の HTML から 3 パターンの X（旧 Twitter）投稿文を自動生成する AI システムです。Claude API を使用してリンクカード表示最適化と記事内容の正確性検証を実現しています。

## 🎯 システム概要

- **入力**: HTML ファイル（tech-lab.sios のブログ記事等）
- **出力**: 3 パターンの差別化された X 投稿文（Markdown ファイル）
- **特徴**: リンクカード確実表示、誇張表現排除、260 文字以内最適化
- **運用**: GitHub Issue での URL 指定により自動実行・PR 作成

## 📁 プロジェクト構造

```
.
├── scripts/
│   ├── generate_posts_with_cache.py  # メイン生成スクリプト
│   ├── simple_claude_api.py          # Claude API接続モジュール
│   ├── fetch_html_from_techlab.py    # HTMLダウンロードスクリプト
│   └── dummy.py                      # ダミー実行用スクリプト
├── prompts/
│   └── system_prompt.md              # Claude用システムプロンプト
├── html_cache/                       # ダウンロードしたHTMLファイル
├── posts/                            # 生成されたMarkdownファイル
├── .devcontainer/                    # VSCode開発環境設定
├── requirements.txt                  # Python依存関係
└── pyproject.toml                    # プロジェクト設定
```

## 🚀 GitHub Issue による自動運用（推奨）

GitHub リポジトリの Issue 機能を使用して、完全自動化されたワークフローで X 投稿文を生成します。

### 前提条件

- GitHub リポジトリへのアクセス権限
- Claude API キーがリポジトリの Secrets に設定済み

### 使用手順

1. **Issue 作成**

   - GitHub で新しい Issue を作成
   - タイトルに SIOS Tech Lab の記事 URL を記載
   - 例: `https://tech-lab.sios.com/articles/example-article`

2. **自動処理実行**

   - Issue 作成により自動的に X 投稿文生成が開始
   - 指定された URL から HTML を取得
   - 3 パターンの投稿文を生成

3. **プルリクエスト確認**
   - 生成完了後、自動的に PR が作成される
   - `posts/` ディレクトリに Markdown ファイルが追加
   - 内容を確認後、マージまたは修正

### 特徴

- **完全自動化**: Issue 作成のみで全工程が自動実行
- **品質保証**: 自動的な誇張表現チェックと記事内容検証
- **レビュー機能**: PR によるコンテンツレビューと修正機能

## 🔧 ローカル環境での使用

開発・テスト・カスタマイズ用途でローカル環境で直接実行する方法です。

### セットアップ

```bash
# リポジトリクローン
git clone https://github.com/SIOS-Technology-Inc/github-x-generate.git
cd github-x-generate

# 依存関係インストール
pip install -r requirements.txt

# 環境変数設定
export ANTHROPIC_API_KEY="your-api-key-here"
```

### HTML ファイル取得

```bash
# ブログ記事のHTMLをダウンロード
python scripts/fetch_html_from_techlab.py
```

### X 投稿文生成

```bash
# 基本実行
export HTML_FILE="html_cache/sample.html"
python scripts/generate_posts_with_cache.py

# 出力ファイル指定
export FILENAME="posts/my-output.md"
python scripts/generate_posts_with_cache.py

# デバッグモード
export DEBUG_MODE="true"
python scripts/generate_posts_with_cache.py
```

### 開発・カスタマイズ

- **プロンプト調整**: `prompts/system_prompt.md` を編集
- **出力形式変更**: `scripts/generate_posts_with_cache.py` を修正

## 📊 生成される投稿パターン

### A パターン（効果重視・数値訴求型）

- Before/After 型の改善訴求
- 実用性・効率化を強調

### B パターン（課題共感・解決提案型）

- 読者の課題に共感
- 親しみやすいアプローチ

### C パターン（技術トレンド・学習促進型）

- 技術動向・将来性をアピール
- 学習価値・スキルアップを強調
- トレンド感のある表現

### GitHub Issue 運用時

| 変数名 | 設定場所 | 説明 |
| `ANTHROPIC_API_KEY` | Secrets | Claude API キー |

| 変数名              | 必須 | 説明                                       | デフォルト               |
| ------------------- | ---- | ------------------------------------------ | ------------------------ |
| `ANTHROPIC_API_KEY` | ✅   | Claude API キー                            | -                        |
| `DEBUG_MODE`        | ❌   | デバッグモード                             | false                    |
| `CACHE_ENABLED`     | ❌   | プロンプトキャッシュを有効化               | true                     |
| `URL`               | ❌   | 記事取得スクリプト用の対象 URL（tech-lab） | 未指定時はデフォルト URL |

- 根拠のない数値・効果の除去
- 記事内で言及された内容のみ使用

- コスト効率的な API 利用
- 高速レスポンス実現

- **高速処理**: 平均 2-3 秒で 3 パターン生成

## 🔍 出力例

- 技術要素分析
- 3 パターンの投稿文
- メタデータ（コスト、トークン使用量等）

## 🛠️ 開発環境設定

### DevContainer 対応

```bash
# VSCodeでコンテナ開発環境を起動
code .
# "Reopen in Container"を選択
```

### Python 仮想環境

```bash
# Python 3.9+ 推奨
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## 📋 環境変数

### GitHub Issue 運用時

| 変数名              | 設定場所 | 説明            |
| ------------------- | -------- | --------------- |
| `ANTHROPIC_API_KEY` | Secrets  | Claude API キー |

### ローカル実行時

| 変数名              | 必須 | 説明                   | デフォルト |
| ------------------- | ---- | ---------------------- | ---------- |
| `ANTHROPIC_API_KEY` | ✅   | Claude API キー        | -          |
| `HTML_FILE`         | ✅   | 入力 HTML ファイルパス | -          |
| `FILENAME`          | ❌   | 出力ファイルパス       | 自動生成   |
| `DEBUG_MODE`        | ❌   | デバッグモード         | false      |

## 🔄 ワークフロー

### GitHub Issue 運用フロー（推奨）

1. **Issue 作成**: SIOS Tech Lab の記事 URL をタイトルに設定
2. **自動処理**:
   - URL から HTML を自動取得
   - [`system_prompt.md`](prompts/system_prompt.md) のロジックで記事分析
   - [`generate_posts_with_cache.py`](scripts/generate_posts_with_cache.py) で投稿文生成
3. **PR 作成**: 生成結果を含む PR が自動作成
4. **レビュー・マージ**: 内容確認後にマージ

### 手動実行フロー（開発・テスト用）

1. **HTML ダウンロード**: [`fetch_html_from_techlab.py`](scripts/fetch_html_from_techlab.py)
2. **記事分析**: [`system_prompt.md`](prompts/system_prompt.md)のロジック実行
3. **投稿文生成**: [`generate_posts_with_cache.py`](scripts/generate_posts_with_cache.py)
4. **検証・出力**: 誇張表現チェック後に Markdown 出力

## 🤝 貢献

1. このリポジトリをフォーク
2. 機能ブランチを作成 (`git checkout -b feature/new-feature`)
3. 変更をコミット (`git commit -am 'Add new feature'`)
4. ブランチにプッシュ (`git push origin feature/new-feature`)
5. プルリクエストを作成

## 📞 サポート

問題や質問がある場合は、GitHub の Issue を作成してください。

---

**注意**: Claude API キーが必要です。[Anthropic Console](https://console.anthropic.com/)で取得してください。
