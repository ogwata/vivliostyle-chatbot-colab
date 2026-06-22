# Vivliostyle ドキュメント チャットbot 開発計画（修正版）

## 最終課題概要
- **課題:** AIチャットボットを作成し、動作動画（1分程度）を提出
- **締切:** 2026/2/15（日）23:59
- **必須要件:** Bridge講座に関する質問を動画内でボットに投げること
- **方針:** Vivliostyleのドキュメント（日本語）を学習させたRAGチャットbotを構築
- **回答範囲:**
  - **主:** Vivliostyle公式ドキュメント（FAQ、はじめかた、歴史、団体概要）に基づく回答
  - **補:** ドキュメントを補完する一般的なコンピューター・Web技術の知識（CSS、HTML、Git、Node.js、npm、コマンドライン操作、Google Colab、LLM等）に基づく回答

---

## 技術スタック

| コンポーネント | 技術 | 理由 |
|---|---|---|
| LLM API | Gemini API（無料枠） | 課題推奨。無料で十分な回数利用可能 |
| RAGフレームワーク | LangChain | RAGパイプライン構築の定番 |
| Embedding | Gemini Embedding（`models/text-embedding-004`） | Gemini APIの無料枠で利用可能 |
| ベクトルDB | FAISS（ローカル） | 外部サービス不要、Google Colabでも動作 |
| チャットUI | Gradio | Colabとの相性が良い。数行でチャットUI構築可能 |
| 実行環境 | Google Colab | 環境構築不要。動画撮影も容易 |

---

## 収集対象ドキュメント（日本語のみ）

### ソースリポジトリ
- `vivliostyle/vivliostyle.org`（Vivliostyle公式サイトのソース）

### 対象ファイル一覧

**vivliostyle.org 日本語コンテンツ（`ja/` ディレクトリ）:**

| ファイル | 内容 | 公開URL |
|---|---|---|
| `ja/faq.md` | よくある質問（FAQ） | vivliostyle.org/ja/faq/ |
| `ja/history.md` | Vivliostyleの歴史・沿革 | vivliostyle.org/ja/history/ |
| `ja/about-us.md` | 団体概要・ミッション | vivliostyle.org/ja/about-us/ |
| `ja/getting-started.md` | はじめてのVivliostyle | vivliostyle.org/ja/getting-started/ |

**GitHubオーガニゼーション情報（補助的に）:**

| ソース | 内容 |
|---|---|
| `vivliostyle` org トップページ | プロジェクト全体の概要・リポジトリ一覧 |
| 各リポジトリのREADME（日本語版があるもの） | 個別プロダクトの説明 |

### 対象外
- 英語版ページ（今回は適用範囲外）
- docs.vivliostyle.org のドキュメント（旧docs1リポジトリ、英語が主体）

### ドキュメント収集方法
```bash
# vivliostyle.orgリポジトリをclone
git clone --depth=1 https://github.com/vivliostyle/vivliostyle.org.git

# 対象ファイルを抽出
# ja/faq.md, ja/history.md, ja/about-us.md, ja/getting-started.md
```

※MarkdownファイルにはJekyllのfront matter（`---` で囲まれたYAMLヘッダ）や
Liquid テンプレートタグ（`{% include ... %}`）が含まれるため、前処理で除去する。

---

## 開発スケジュール

### Day 1: 2/10（月）— 環境構築 & ドキュメント収集 ✅今日

**目標:** 開発環境を整え、学習データを準備する

- [ ] Google Colab ノートブックを新規作成
- [ ] 必要ライブラリのインストール確認
  ```
  pip install langchain langchain-google-genai langchain-community
  pip install faiss-cpu gradio google-generativeai
  ```
- [ ] Gemini API キーの取得・確認（Google AI Studio: https://aistudio.google.com/）
- [ ] Vivliostyleドキュメントの収集
  - `vivliostyle/vivliostyle.org` リポジトリをclone
  - 対象の4ファイル（ja/faq.md, ja/history.md, ja/about-us.md, ja/getting-started.md）を抽出
- [ ] ドキュメントの前処理
  - Jekyll front matter（YAML ヘッダ）の除去
  - Liquidテンプレートタグ（`{% include ... %}`, `{% capture ... %}`等）の除去
  - HTMLタグの処理（必要に応じて平文化）
- [ ] GitHubオーガニゼーション情報の補助テキスト作成
  - 各リポジトリの概要をまとめたテキストを手動で作成（任意）

### Day 2: 2/11（火・祝）— RAGパイプライン構築

**目標:** ドキュメント検索が動くRAGバックエンドを完成させる

- [ ] ドキュメントローダーの実装
  - 前処理済みMarkdownファイルの読み込み
  - 各ドキュメントにメタデータ（ソースファイル名、カテゴリ）を付与
    - 例: `{"source": "ja/faq.md", "category": "FAQ"}`
- [ ] テキスト分割（チャンキング）
  - `RecursiveCharacterTextSplitter` を使用
  - chunk_size=800, chunk_overlap=200（日本語は1文字≒1トークンなので小さめに）
  - Markdown見出し（`#`, `##`）を境界として意識した分割
- [ ] Embedding & FAISSインデックス構築
  - `GoogleGenerativeAIEmbeddings` で `text-embedding-004` を使用
  - FAISSローカルインデックスに保存
  - Google Driveにインデックスを保存（セッション切れ対策）
- [ ] 検索テスト
  - 「Vivliostyleとは何ですか？」
  - 「Create Bookの使い方を教えてください」
  - 「Vivliostyle CLIでPDFを作るには？」
  - top_k=4 で関連チャンクが適切に返るか検証

### Day 3: 2/12（水）— チャットbot統合 & UI構築

**目標:** RAG + LLM + UIを統合してチャットbotを完成させる

- [ ] RetrievalQAチェーンの構築
  - `ChatGoogleGenerativeAI`（`gemini-2.0-flash` を予定）
  - システムプロンプトの設計:
    ```
    あなたはVivliostyle（ビブリオスタイル）の公式ドキュメントに精通した
    日本語アシスタントです。Vivliostyleは、Web標準技術に基づいた
    オープンソースのCSS組版エンジンプロジェクトです。

    以下のルールに従って回答してください：

    1. Vivliostyleに関する質問には、提供されたドキュメントの情報をもとに
       正確かつ分かりやすく日本語で回答してください。
       回答の最後に、参照したドキュメント名を記載してください。

    2. Vivliostyleのドキュメントを補完する一般的な知識に関する質問
       （例：CSS、HTML、Web標準技術、コマンドライン操作、Git、
       Node.js、npm、Google Colab、LLM、プログラミング全般など）
       については、あなた自身の知識をもとに回答してください。
       その際、「これは一般知識に基づく回答です」と明記してください。

    3. いずれの場合も、分からないことは正直に伝えてください。
    ```
- [ ] Gradio チャットUIの構築
  - `gr.ChatInterface` を使用
  - タイトル: 「Vivliostyle ドキュメント アシスタント」
  - 説明文: 「Vivliostyleに関する質問にお答えします。FAQ、はじめかた、歴史、団体概要のドキュメントをもとに回答します。」
  - サンプル質問ボタン:
    - 「Vivliostyleとは何ですか？」
    - 「Vivliostyle CLIのインストール方法は？」
    - 「VFMとGFMの違いは？」
    - 「一般社団法人ビブリオスタイルの設立はいつですか？」
- [ ] 動作テスト・プロンプト調整

### Day 4: 2/13（木）— テスト & 改善 & 動画準備

**目標:** 品質を高め、動画撮影の準備をする

- [ ] テストケースで品質確認
  - FAQ系: 「Vivliostyle ViewerでEPUBを表示するには？」
  - 入門系: 「MarkdownからPDFを作る手順は？」
  - 歴史系: 「Vivliostyleプロジェクトはいつ始まった？」
  - 組織系: 「Vivliostyleのミッションは？」
  - **Bridge講座の動画要件対応（一般知識）:**
    「Google ColabのT4 GPUではどの大きさのLLMモデルまでファインチューニングが可能ですか？」
    ※Vivliostyleドキュメント外の質問だが、一般知識として回答できることを確認
    （「一般知識に基づく回答です」と明記されるか確認）
  - **Vivliostyleを補完する一般知識の質問例:**
    「CSSの@pageルールとは何ですか？」
    「npmパッケージのインストール方法を教えてください」
- [ ] 改善項目の対応
  - 回答が不正確な場合: チャンク分割の調整、プロンプト改善
  - 参照元ドキュメント名の表示が正しいか確認
- [ ] デモ用シナリオの作成

### Day 5: 2/14（金）— 動画撮影 & 提出

**目標:** デモ動画を撮影し、提出する

- [ ] デモ環境の最終確認（Colab再起動して動作確認）
- [ ] 動画撮影（1分程度）
  - **必須:** Bridge講座に関する質問をする
  - Vivliostyleドキュメントに関する質問で回答精度を見せる
  - スクリーン録画ツールで撮影
- [ ] 動画の確認・編集（トリミング）
- [ ] フォームから提出: https://forms.gle/FsBnZMzUeMqDGktv8

### 2/15（土）— 予備日

- 万一のトラブル対応用

---

## 主要コードの構成（想定）

```
vivliostyle_chatbot.ipynb  （Google Colabノートブック1ファイル）

セル構成:
├── セル1: セットアップ（ライブラリインストール）
├── セル2: ドキュメント収集
│   ├── git clone vivliostyle.org
│   └── 対象4ファイルの前処理（front matter/Liquid除去）
├── セル3: Embedding & FAISSインデックス構築
│   ├── テキスト分割（RecursiveCharacterTextSplitter）
│   ├── Gemini Embedding でベクトル化
│   └── FAISSインデックス保存
├── セル4: RAGチェーン構築
│   ├── FAISSインデックス読み込み
│   ├── Gemini LLM接続
│   └── RetrievalQAチェーン構成
├── セル5: Gradio UI起動
│   └── gr.ChatInterface でチャット画面表示
└── セル6:（オプション）インデックスのGoogle Drive保存/復元
```

---

## 前処理の詳細

Vivliostyle.org の Markdownファイルは Jekyll サイトのソースであるため、
以下の前処理が必要:

```python
import re

def preprocess_markdown(text):
    """Jekyll/Liquid記法を除去してプレーンなMarkdownにする"""

    # 1. YAML front matter を除去
    text = re.sub(r'^---\n.*?\n---\n', '', text, flags=re.DOTALL)

    # 2. Liquid テンプレートタグを除去
    #    {% include ... %}, {% capture ... %}, {% endcapture %} 等
    text = re.sub(r'\{%.*?%\}', '', text)

    # 3. Liquid 出力タグを除去
    #    {{ ... }}
    text = re.sub(r'\{\{.*?\}\}', '', text)

    # 4. 連続する空行を整理
    text = re.sub(r'\n{3,}', '\n\n', text)

    return text.strip()
```

---

## リスクと対策

| リスク | 対策 |
|---|---|
| Gemini API無料枠の制限に達する | Embeddingは一度実行してFAISSを保存。推論はflashモデルで節約 |
| 対象ドキュメントが4ファイルと少なく回答範囲が限定的 | GitHubオーガニゼーションの情報や各リポジトリREADMEを補助的に追加 |
| Jekyllテンプレート記法が残ってノイズになる | 前処理関数で確実に除去。目視確認も実施 |
| Colabのセッション切れ | FAISSインデックスをGoogle Driveに保存して復元可能にする |
| 動画撮影時にAPI障害 | 前日までに動画撮影を完了。予備日を確保済み |
| Vivliostyleドキュメント外の質問への対応 | システムプロンプトでLLMの一般知識による補完回答を許可。出典の違い（ドキュメント/一般知識）を明記させる |

---

## 差別化ポイント（表彰を狙うなら）

余裕があれば追加する改善案:

1. **参照元表示:** 回答に「📖 出典: FAQ (ja/faq.md)」のように参照元を明示
2. **会話履歴:** ConversationBufferMemoryで文脈を維持した連続質問対応
3. **サンプル質問ボタン:** Gradioの `examples` パラメータで初心者が試しやすいUI
4. **カスタムCSS:** VivliostyleブランドカラーでGradio UIをスタイリング
5. **ドキュメント追加:** vivliostyle-cli の日本語ドキュメント（`docs/ja/`）も追加して回答範囲を拡大

---

## 動画撮影シナリオ（案）

**〜1分の流れ:**

1. **(0:00-0:10)** チャットbot画面を表示。タイトルと説明を映す
   「Vivliostyleの公式ドキュメントを学習させたチャットbotです」
2. **(0:10-0:30)** Vivliostyleに関する質問:
   「Vivliostyle CLIでMarkdownからPDFを生成するにはどうすればいいですか？」
   → ボットが getting-started.md の情報をもとに回答
3. **(0:30-0:50)** 一般知識で補完する質問（Bridge講座の動画要件対応）:
   「Google ColabのT4 GPUではどの大きさのLLMモデルまでファインチューニングが可能ですか？」
   → ドキュメント外の質問に対し、一般知識をもとに回答する様子を見せる
4. **(0:50-1:00)** 参照元表示を映して締め

---

## 次のアクション（今日やること）

1. **Gemini API キーを確認**（Google AI Studio）
2. **Google Colabノートブックを作成**
3. **`vivliostyle/vivliostyle.org` をgit cloneして対象4ファイルを確認**
4. **前処理スクリプトを試して、Markdownの中身をクリーンにできるか確認**
5. **ライブラリのインストール確認**
