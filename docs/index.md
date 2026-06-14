---
title: はじめに
nav_order: 1
---

# Python 学習ウィキ
{: .no_toc }

「基本は分かるけれど、そこから一歩踏み出すと知らないことだらけ」――そんな段階の人に向けた、Python の **書き方・概念・機能** のまとめノートです。

このウィキの特徴は、機能の **使い方（概要）** だけでなく **「なぜその機能が言語に追加されたのか」** という背景まで一緒に説明している点です。理由が分かると、いつ・どこで使えばよいかが自然に判断できるようになります。

{: .note }
> サンプルコードはおおむね **Python 3.8 以降** を前提にしています。お使いのバージョンは `python --version` で確認できます。

---

## このウィキの読み方

各ページはおおむね次の構成になっています。

1. **概要** — その機能は何か / 何を解決するか
2. **なぜ追加されたのか** — 言語に導入された背景・歴史・関連する PEP
3. **コード例** — 最小の例から実用的な例まで
4. **よくある落とし穴** — つまずきやすいポイント

{: .highlight }
> **PEP（Python Enhancement Proposal）** とは、Python に新機能を追加するときの設計提案ドキュメントです。「なぜその機能があるのか」は、たいてい対応する PEP を読むと書いてあります。番号で `PEP 572` のように参照されます。

---

## 目次（おすすめの読む順番）

| # | ページ | 内容 |
|---|--------|------|
| 2 | [Pythonic な書き方]({{ '/pythonic/' | relative_url }}) | 内包表記・アンパック・組み込み関数 |
| 3 | [関数の高度な機能]({{ '/functions/' | relative_url }}) | lambda・高階関数・デコレータ・スコープ |
| 4 | [イテレータとジェネレータ]({{ '/iterators-generators/' | relative_url }}) | `for` の裏側・`yield`・遅延評価 |
| 5 | [コンテキストマネージャ]({{ '/context-managers/' | relative_url }}) | `with` 文・後始末の自動化 |
| 6 | [例外処理]({{ '/exceptions/' | relative_url }}) | `try`/`except`・EAFP という考え方 |
| 7 | [クラスとデータモデル]({{ '/data-model/' | relative_url }}) | ダンダーメソッド（`__xxx__`） |
| 8 | [dataclasses]({{ '/dataclasses/' | relative_url }}) | 定型コードを自動生成する |
| 9 | [型ヒント]({{ '/type-hints/' | relative_url }}) | 型注釈・mypy・なぜ動的言語に型を |
| 10 | [文字列と f-string]({{ '/strings/' | relative_url }}) | フォーマットの歴史と現在 |
| 11 | [新しい構文]({{ '/new-syntax/' | relative_url }}) | ウォルラス演算子・match 文 |
| 12 | [非同期処理]({{ '/async/' | relative_url }}) | `async`/`await` の考え方 |
| 13 | [開発環境とパッケージ]({{ '/environment/' | relative_url }}) | 仮想環境・pip・プロジェクト構成 |

---

## このリポジトリについて

このウィキは [`l6k/bebentslib`](https://github.com/l6k/bebentslib) の `docs/` フォルダに置かれています。リポジトリ本体には学習で書いた小さなアルゴリズム集（`algondy`）が入っています。

ウィキの公開方法（GitHub Pages の有効化手順）は [README]({{ '/' | relative_url }}) ……ではなく、リポジトリ直下の `docs/README.md` に書いてあります。
