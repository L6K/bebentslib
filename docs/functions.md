---
title: 関数の高度な機能
nav_order: 3
---

# 関数の高度な機能
{: .no_toc }

Python では関数は **「ファーストクラスオブジェクト」**、つまり「変数に入れたり、引数として渡したり、戻り値として返したりできる、ただの値」です。この性質から、ここで紹介する機能が生まれています。

- TOC
{:toc}

---

## lambda（無名関数）

### 概要

名前を付けずに、その場で小さな関数を作る式です。

```python
square = lambda x: x * x
square(5)                      # 25
```

実用上は「関数を引数として渡したいとき」に使われます。

```python
words = ["banana", "apple", "cherry"]
words.sort(key=lambda w: len(w))   # 文字数の短い順に並べ替え
```

### なぜあるのか

`sort` の `key` のように **「関数を 1 つだけ渡したい」場面で、わざわざ `def` で名前を付けて定義するのは大げさ** だからです。ただし lambda は 1 つの式しか書けません。複雑になるなら `def` で名前付き関数にしましょう（そのほうがエラー時のトレースバックにも名前が出て読みやすい）。

---

## 高階関数 `map` / `filter` / `sorted`

「関数を受け取る関数」を高階関数と呼びます。

```python
nums = [1, 2, 3, 4]
list(map(lambda n: n * 2, nums))         # [2, 4, 6, 8]
list(filter(lambda n: n % 2 == 0, nums)) # [2, 4]
sorted(nums, key=lambda n: -n)           # [4, 3, 2, 1]
```

{: .note }
> `map` / `filter` は多くの場合、[内包表記]({{ '/pythonic/' | relative_url }}) で書いたほうが読みやすいです（`[n * 2 for n in nums]`）。一方 `sorted` の `key=` は内包表記では代替できないので頻繁に使います。

---

## クロージャとスコープ（LEGB）

### 概要

**クロージャ** とは、「自分が定義されたときの周囲の変数を覚えている関数」です。

```python
def make_counter():
    count = 0
    def counter():
        nonlocal count        # 外側の count を書き換える宣言
        count += 1
        return count
    return counter

c = make_counter()
c()   # 1
c()   # 2  ← count が保持されている
```

### スコープの探索順 LEGB

Python が変数名を解決するとき、次の順に探します。

| 略 | 意味 |
|----|------|
| **L**ocal | 関数の中 |
| **E**nclosing | 外側の関数の中（クロージャ） |
| **G**lobal | モジュールの一番外 |
| **B**uilt-in | `len` や `print` などの組み込み |

### なぜ `nonlocal` / `global` があるのか

Python では、関数の中で変数に **代入** すると、その変数は自動的に「ローカル変数」と見なされます。そのため、外側の変数を **書き換えたい** ときは「これはローカルではない」と明示する必要があります。それが `nonlocal`（1つ外側）と `global`（モジュール全体）です。`nonlocal` は **Python 3.0** で [PEP 3104](https://peps.python.org/pep-3104/) により追加されました。

{: .warning }
> **よくある罠：** 関数内で `x += 1` のように代入すると、`x` はローカル変数扱いになり、宣言前に参照したとして `UnboundLocalError` が出ます。外側の `x` を更新したいなら `nonlocal x` / `global x` が必要です。

---

## デコレータ

### 概要

**「関数を受け取って、機能を付け足した関数を返す」** 仕組みです。`@` 記号で関数の上に付けます。

```python
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)      # 元の関数を実行
        elapsed = time.perf_counter() - start
        print(f"{func.__name__}: {elapsed:.4f}秒")
        return result
    return wrapper

@timer                       # ← これがデコレータ
def heavy():
    return sum(range(10_000_000))

heavy()    # 実行時間が自動で表示される
```

`@timer` は、実は次の糖衣構文（シンタックスシュガー）です。

```python
def heavy():
    ...
heavy = timer(heavy)         # @timer と同じ意味
```

つまり「元の関数を `timer` で包んで、同じ名前に置き換える」だけです。`*args, **kwargs` で素通しすることで、**どんな引数の関数にも使い回せる** のがポイントです。

### なぜ追加されたのか

デコレータ構文は **Python 2.4（2004年）** で [PEP 318](https://peps.python.org/pep-0318/) により追加されました。

それ以前は `heavy = timer(heavy)` と関数定義の **後ろ** に書く必要があり、(1) 関数本体が長いと「この関数は装飾されている」と気づきにくい、(2) 名前を 2 回書くので間違えやすい、という問題がありました。`@` を **定義の真上** に置くことで、「この関数にはこういう加工がかかっている」が一目で分かるようにしたのが導入理由です。

ログ出力・実行時間計測・アクセス権チェック・キャッシュ（`@functools.lru_cache`）など、**「本来の処理に共通の前後処理を足したい」** ケースで広く使われます。

{: .highlight }
> **実務ヒント：** 自作デコレータでは `wrapper` に `@functools.wraps(func)` を付けましょう。これを付けないと、包んだ後の関数の `__name__` や docstring が `wrapper` のものに化けてしまいます。
>
> ```python
> import functools
> def timer(func):
>     @functools.wraps(func)   # 元の関数の名前・docstring を引き継ぐ
>     def wrapper(*args, **kwargs):
>         ...
> ```

---

## デフォルト引数の落とし穴

```python
def add_item(item, basket=[]):   # ❌ 危険
    basket.append(item)
    return basket

add_item("a")   # ['a']
add_item("b")   # ['a', 'b']  ← 前の呼び出しが残っている！
```

デフォルト値は **関数定義時に一度だけ評価され、使い回される** ため、リストや辞書のような可変オブジェクトを置くと状態が残ります。正しくは `None` を使います。

```python
def add_item(item, basket=None):   # ✅
    if basket is None:
        basket = []
    basket.append(item)
    return basket
```

これは仕様であってバグではありませんが、最も有名な Python の落とし穴のひとつです。
