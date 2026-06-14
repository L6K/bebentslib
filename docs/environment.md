---
title: 開発環境とパッケージ
nav_order: 13
---

# 開発環境とパッケージ
{: .no_toc }

言語機能そのものではありませんが、「基礎の次」でつまずきやすいのが **環境とパッケージ管理** です。このリポジトリの `setup.py` とも関わる話なので、最後にまとめます。

- TOC
{:toc}

---

## 仮想環境（venv）

### 概要

プロジェクトごとに **独立した Python 環境** を作る仕組みです。

```console
$ python -m venv .venv          # .venv フォルダに環境を作る
$ source .venv/bin/activate     # 有効化（Windows は .venv\Scripts\activate）
(.venv) $ pip install requests  # この環境だけに入る
(.venv) $ deactivate            # 抜ける
```

### なぜ必要なのか

仮想環境を使わず、すべてのパッケージを 1 つの Python に入れていると、こんな問題が起きます。

- プロジェクト A は `django 3.x`、プロジェクト B は `django 4.x` が必要 → **共存できない**
- いろいろ入れすぎて、何がどのプロジェクトに必要なのか分からなくなる
- システムの Python を汚し、OS の動作に影響する

仮想環境は **「プロジェクトごとに使うパッケージを隔離する」** ことでこれを解決します。`venv` は **Python 3.3** で標準ライブラリに入りました（[PEP 405](https://peps.python.org/pep-0405/)）。

{: .important }
> **習慣にすべき：** 新しいプロジェクトを始めたら、まず `python -m venv .venv` で仮想環境を作る。これだけで将来のトラブルの多くを防げます。`.venv` は `.gitignore` に入れて Git 管理から外します。

---

## pip と requirements.txt

`pip` はパッケージのインストールツールです。

```console
$ pip install requests           # インストール
$ pip install "django>=4.0,<5.0" # バージョン範囲を指定
$ pip list                       # 入っているものを一覧
$ pip freeze > requirements.txt  # 現在の環境を書き出す
$ pip install -r requirements.txt  # 書き出したものを再現
```

`requirements.txt` に依存パッケージを記録しておけば、**別のマシンや他の人が同じ環境を再現** できます。

---

## モジュールとパッケージ

| 用語 | 実体 |
|------|------|
| **モジュール** | 1 つの `.py` ファイル |
| **パッケージ** | モジュールをまとめたフォルダ（`__init__.py` を含む） |

このリポジトリの `algondy/` がまさにパッケージです。

```
algondy/
├── __init__.py      ←「このフォルダはパッケージ」という目印
└── algondy.py       ← gcd, partial_sum を定義したモジュール
```

`__init__.py` は、パッケージを `import` したときに最初に実行されるファイルです。よく「公開する関数をまとめて見せる」のに使います。

```python
# algondy/__init__.py に書くと…
from .algondy import gcd, partial_sum
# 利用側で from algondy import gcd と短く書けるようになる
```

### `import` の探し方

`import` は、`sys.path`（標準ライブラリ → インストール済みパッケージ → カレントなど）を順に探します。「自作モジュールが import できない」ときは、たいてい **実行している場所（カレントディレクトリ）** の問題です。

{: .note }
> `if __name__ == "__main__":` のイディオムは、「このファイルが **直接実行された** ときだけ動かす」ためのものです。`import` されたときは `__name__` がモジュール名になるので実行されません。「ライブラリとしても、スクリプトとしても使えるファイル」を書くための定番です。

---

## setup.py / pyproject.toml

自分のコードを `pip install` できる **配布可能なパッケージ** にするための設定ファイルです。このリポジトリには `setup.py` があります。

```python
from setuptools import setup, find_packages

setup(
    name="algondy",
    version="0.0.1",
    packages=find_packages(),   # パッケージを自動で見つける
)
```

{: .note }
> **これから始めるなら `pyproject.toml`。** 現在の Python では、`setup.py` よりも `pyproject.toml` という設定ファイルに統一する流れになっています（[PEP 518](https://peps.python.org/pep-0518/) / [PEP 621](https://peps.python.org/pep-0621/)）。同じ情報を宣言的に書けます。
> ```toml
> [project]
> name = "algondy"
> version = "0.0.1"
>
> [build-system]
> requires = ["setuptools"]
> build-backend = "setuptools.build_meta"
> ```

---

## おすすめツール（基礎の次の一歩）

| ツール | 役割 |
|--------|------|
| `ruff` / `flake8` | コードの問題を指摘（リンタ） |
| `black` | コード整形を自動化（フォーマッタ） |
| `mypy` | [型ヒント]({{ '/type-hints/' | relative_url }}) のチェック |
| `pytest` | テストを書いて自動実行 |

これらを入れると「人間がレビューで指摘していたこと」を機械が自動でやってくれます。とくに `black`（整形）と `pytest`（テスト）は、早めに習慣にすると効果が大きいです。
