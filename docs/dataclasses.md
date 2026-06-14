---
title: dataclasses
nav_order: 8
---

# dataclasses
{: .no_toc }

「データを入れておくためのクラス」を書くときの定型コードを、デコレータ 1 行で自動生成してくれる仕組みです。

- TOC
{:toc}

---

## 概要

「座標」や「商品」のような **値の入れ物** を作るとき、従来はこう書いていました。

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    def __repr__(self):
        return f"Point(x={self.x}, y={self.y})"
    def __eq__(self, other):
        return (self.x, self.y) == (other.x, other.y)
```

`@dataclass` を使うと、これが次の数行で済みます。

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p = Point(1, 2)
print(p)              # Point(x=1, y=2)        ← __repr__ 自動生成
Point(1, 2) == Point(1, 2)   # True            ← __eq__ 自動生成
```

`__init__`・`__repr__`・`__eq__` を **型注釈付きのフィールド宣言から自動生成** してくれます。

---

## なぜ追加されたのか

`@dataclass` は **Python 3.7（2018年）** で [PEP 557](https://peps.python.org/pep-0557/) により標準ライブラリに追加されました。

動機は **「`__init__` と `__repr__` をひたすら手書きする退屈さ（ボイラープレート）」** の排除です。フィールドが 5 個あれば、`self.x = x` を 5 行、`__repr__` にも 5 個、`__eq__` にも 5 個……と同じ名前を何度も書くことになり、追加・変更のたびに修正漏れが起きます。

実は以前から `collections.namedtuple` や、サードパーティの `attrs` ライブラリが同じ問題を解決していました。`@dataclass` は **それらの良いところを標準に取り込んだ** もので、「普通の可変クラスでありながら定型コードは自動」という使い勝手を目指しています。

---

## よく使うオプション

```python
from dataclasses import dataclass, field

@dataclass(frozen=True)          # イミュータブル（変更不可・ハッシュ可能）にする
class Config:
    host: str = "localhost"      # デフォルト値も書ける
    port: int = 8080
    tags: list = field(default_factory=list)   # 可変なデフォルトはこれを使う
```

{: .warning }
> **デフォルト値に直接リストを書かない。**
> ```python
> tags: list = []          # ❌ 全インスタンスで同じリストを共有してしまう
> tags: list = field(default_factory=list)   # ✅ 毎回新しいリストを作る
> ```
> これは [関数のデフォルト引数の落とし穴]({{ '/functions/' | relative_url }}) と同じ理由です。dataclass はご丁寧に、`[]` を直接書くとエラーで教えてくれます。

| オプション | 効果 |
|------------|------|
| `frozen=True` | 変更不可にする（辞書のキーや集合に使えるようになる） |
| `order=True` | `<` `>` などの比較メソッドも自動生成 |
| `slots=True` | メモリ節約（3.10〜） |

---

## namedtuple との使い分け

| | `@dataclass` | `namedtuple` |
|---|---|---|
| 変更 | 可能（`frozen=True` で不可にもできる） | 不可（常にイミュータブル） |
| メソッド追加 | しやすい | しにくい |
| アンパック `a, b = obj` | 不可 | 可能 |
| 用途 | 一般的なデータクラス全般 | 軽量・不変な「タプルに名前を付けたい」とき |

迷ったら、まず `@dataclass` を使えば困りません。
