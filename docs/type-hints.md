---
title: 型ヒント
nav_order: 9
---

# 型ヒント（type hints）
{: .no_toc }

変数や関数の引数・戻り値に「型」を書き添える機能です。Python は動的型付け言語なのに、なぜ型を書くのでしょうか。

- TOC
{:toc}

---

## 概要

```python
def greet(name: str, times: int = 1) -> str:
    return f"Hello, {name}! " * times

age: int = 30
names: list[str] = ["Alice", "Bob"]
```

`name: str` は「name は文字列のつもり」、`-> str` は「この関数は文字列を返すつもり」という **注釈** です。

{: .important }
> **重要：型ヒントは実行時に強制されません。** `greet(123)` と書いても Python はエラーを出さず、そのまま実行します。型ヒントは **人間と、型チェッカー（mypy など）のためのドキュメント** です。CPython は実行時にこれを無視します。

---

## なぜ追加されたのか

型ヒントは **Python 3.5（2015年）** に [PEP 484](https://peps.python.org/pep-0484/) として導入されました（変数注釈は 3.6 / [PEP 526](https://peps.python.org/pep-0526/)）。

動機は **「大規模なコードベースで動的型付けがつらくなる」** 問題です。小さなスクリプトなら型がなくても読めますが、

- 何万行ものコードで、この関数は何を受け取って何を返すのか分からない
- 引数の型を勘違いしてバグを埋め込む
- エディタが補完を出せない（型が分からないから）

といった問題が、Python が大企業の基幹システムで使われるにつれ深刻になりました。そこで **「動的型付けの自由さは保ちつつ、書きたい人は型を“注釈”として書ける」** という折衷案が選ばれました。あくまで任意（オプショナル）であり、実行を変えないのがポイントです。

---

## 型チェッカー mypy

型ヒントの効果を実際に得るには、`mypy` などのツールで **実行前に** チェックします。

```python
def add(a: int, b: int) -> int:
    return a + b

add("1", "2")     # 実行はできてしまうが…
```

```console
$ mypy myfile.py
error: Argument 1 to "add" has incompatible type "str"; expected "int"
```

実行する前に間違いを見つけられます。エディタ（VS Code + Pylance など）はこれをリアルタイムで表示してくれます。

---

## よく使う型の書き方

```python
from typing import Optional, Union, Callable

x: int | None                 # int または None（3.10〜の書き方）
x: Optional[int]              # 上と同じ意味（古い書き方）

ids: list[int]                # 整数のリスト
table: dict[str, int]         # 文字列→整数の辞書
pair: tuple[int, str]         # (整数, 文字列) のタプル

handler: Callable[[int], str] # int を受け取り str を返す関数
```

{: .note }
> `list[int]` のように **組み込み型をそのまま添字で書ける** のは **Python 3.9** 以降（[PEP 585](https://peps.python.org/pep-0585/)）。それ以前は `from typing import List` して `List[int]` と書く必要がありました。`int | None` という `|` 記法は **3.10** 以降（[PEP 604](https://peps.python.org/pep-0604/)）です。

---

## 型エイリアスと `TypedDict`

複雑な型に名前を付けたり、辞書の構造を型として表せます。

```python
from typing import TypedDict

Vector = list[float]              # 型エイリアス（ただの別名）

class User(TypedDict):            # この形の辞書、と宣言できる
    name: str
    age: int

u: User = {"name": "Alice", "age": 30}   # キーや型が違うと mypy が警告
```

---

## いつ書くべきか

- **書くと効果が大きい：** 他人（未来の自分含む）が使う関数の引数・戻り値、ライブラリの公開 API、長く保守するコード
- **無理に書かなくてよい：** 使い捨てのスクリプト、その場限りの実験

「全部に書く」より「**境界（関数の入り口・出口）に書く**」のが費用対効果の高いやり方です。
