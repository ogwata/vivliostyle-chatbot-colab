# 📚 Vivliostyle ドキュメント チャットbot

Vivliostyle の公式ドキュメント（日本語）を学習させた RAG チャットbotです。
Google Colab 上で動く 1 ファイルのノートブックとして構成されています。

> **メモ:** Bridge 講座（2026/2）の最終課題として作成したもの。
> より発展させた版は別途 [`ogwata/vivliostyle-chatbot-v3`](https://github.com/ogwata) で管理しています。

## 対応ドキュメント

`vivliostyle/vivliostyle.org` リポジトリの日本語コンテンツを情報源にしています。

- FAQ（よくある質問）
- はじめての Vivliostyle
- Vivliostyle の歴史
- 団体概要（About Us）

CSS・HTML・Git・Node.js など、ドキュメントを補完する一般的な技術知識についても、
出典の区別（📖 ドキュメント / 💡 一般知識）を明記したうえで回答します。

## 技術スタック

| コンポーネント | 技術 |
|---|---|
| LLM | Gemini API（`gemini-2.0-flash`） |
| RAG フレームワーク | LangChain |
| Embedding | `models/text-embedding-004` |
| ベクトル DB | FAISS（ローカル） |
| チャット UI | Gradio |
| 実行環境 | Google Colab |

## 使い方

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ogwata/vivliostyle-chatbot-colab/blob/main/Vivliostyle_Document_Chatbot.ipynb)

1. 上のバッジから Colab で開く（リポジトリ名は実際のものに合わせて差し替え）。
2. Colab 左サイドバーの 🔑（シークレット）で `GEMINI_API_KEY` を登録する。
   - キーは [Google AI Studio](https://aistudio.google.com/) で取得。
3. 上から順にセルを実行する。

> ⚠️ API キーはノートブックに直接書かず、必ず Colab のシークレット機能を使ってください。

## ノートブックのセル構成

| セル | 内容 |
|---|---|
| セル1 | セットアップ（ライブラリインストール・APIキー読み込み） |
| セル2 | ドキュメント収集と前処理（Jekyll front matter / Liquid 記法の除去） |
| セル3 | Embedding & FAISS インデックス構築（チャンク分割含む） |
| セル4 | RAG チェーン構築（会話メモリ付き） |
| セル5 | Gradio チャット UI |
| セル6 | （オプション）FAISS インデックスの Google Drive 保存/復元 |

## ライセンス・情報源について

回答の情報源である Vivliostyle ドキュメントの著作権は Vivliostyle プロジェクトに帰属します。
本リポジトリにはドキュメント本体は含めず、実行時に `vivliostyle/vivliostyle.org` から取得します。
