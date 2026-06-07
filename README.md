# 社内情報特化型生成AI検索アプリ

社内ドキュメントを検索し、質問に回答する Streamlit アプリです。

RAG（Retrieval-Augmented Generation）構成で、以下の2モードを提供します。

- 社内文書検索: 入力に関連する文書のありかを提示
- 社内問い合わせ: 文脈に基づいた回答と情報源を提示

## 主な特徴

- Streamlit によるチャットUI
- ローカルファイル（PDF / DOCX / CSV / TXT）とWebページをデータソースとして読み込み
- OpenAI 埋め込み + Chroma のベクトル検索
- 外部接続失敗時の BM25 検索フォールバック
- 起動時チェック表示（データ件数、チャンク数、接続状態など）
- 日次ローテーションログ出力

## ディレクトリ構成（主要ファイル）

```text
COMPANY_INNER_SEARCH_APP/
├─ main.py                 # Streamlitアプリ本体
├─ initialize.py           # 初期化処理（セッション、ログ、Retriever作成）
├─ components.py           # 画面表示コンポーネント
├─ utils.py                # LLM応答取得などのユーティリティ
├─ constants.py            # 定数・プロンプト設定
├─ requirements_windows.txt
├─ requirements_mac.txt
├─ data/                   # RAG参照データ
└─ logs/                   # アプリログ
```

## 動作要件

- Python 3.11 系
- OpenAI API キー
- インターネット接続（OpenAI・Webデータ取得時）

## セットアップ

### 1. 仮想環境の作成（任意）

Windows:

```powershell
python -m venv env
.\env\Scripts\activate
```

macOS:

```bash
python3 -m venv env
source env/bin/activate
```

### 2. 依存パッケージのインストール

Windows:

```powershell
pip install -r requirements_windows.txt
```

macOS:

```bash
pip install -r requirements_mac.txt
```

### 3. 環境変数の設定

プロジェクト直下に `.env` を作成し、以下を設定してください。

```env
OPENAI_API_KEY=your_openai_api_key
```

## 起動方法

プロジェクト直下で以下を実行します。

```bash
streamlit run main.py
```

ブラウザで起動後、画面上部でモードを選択し、チャット欄から質問を入力します。

## データソースについて

- 読み込み対象のトップフォルダ: `./data`
- 対応拡張子: `.pdf`, `.docx`, `.csv`, `.txt`
- Web読み込み対象: `constants.py` の `WEB_URL_LOAD_TARGETS`

必要に応じて `data/` 配下に社内資料を配置してください。

## ログ

- ログ出力先: `./logs/application.log`
- 日次ローテーションでログファイルを切り替え
- 主要な初期化・実行エラーを記録

## トラブルシュート

### OPENAI_API_KEY が未設定エラー

- `.env` がプロジェクト直下に存在するか確認
- `OPENAI_API_KEY` に有効なキーが設定されているか確認

### ベクトル検索が使えず BM25 モードになる

- OpenAI 接続障害時は自動で BM25 にフォールバックします
- ネットワーク状態・APIキー権限を確認してください

### 関連文書が見つからない

- `data/` 配下に対象文書があるか確認
- 質問文を具体化して再検索

## カスタマイズポイント

- モデル・温度設定: `constants.py` の `MODEL`, `TEMPERATURE`
- 回答方針プロンプト: `constants.py` の `SYSTEM_PROMPT_*`
- データ読み込み対象: `constants.py` の `RAG_TOP_FOLDER_PATH`, `WEB_URL_LOAD_TARGETS`

## ライセンス

社内利用を前提としたサンプル構成です。必要に応じてプロジェクトポリシーに合わせて追記してください。
