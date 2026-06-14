---
title: Pythonic な書き方
nav_order: 2
---

# Pythonic な書き方
{: .no_toc }

同じ動作をするコードでも、Python には「Python らしい（Pythonic な）」書き方があります。多くは **「ループと一時変数を減らして、意図をそのまま表現する」** ための機能です。

- TOC
{:toc}

---

## 内包表記（comprehension）

### 概要

リスト・辞書・集合を「ループで作る」代わりに、1 行の式で作る構文です。

```python
# 普通のループ
squares = []
for n in range(10):
    squares.append(n * n)

# リスト内包表記
squares = [n * n for n in range(10)]
```

条件（フィルタ）も付けられます。

```python
evens = [n for n in range(10) if n % 2 == 0]      # [0, 2, 4, 6, 8]
```

リスト以外にもあります。

```python
# 辞書内包表記
name_len = {name: len(name) for name in ["foo", "hello"]}   # {'foo': 3, 'hello': 5}

# 集合内包表記
unique = {c.lower() for c in "Hello"}                       # {'h', 'e', 'l', 'o'}
```

### なぜ追加されたのか

リスト内包表記は **Python 2.0（2000年）** で導入されました（[PEP 202](https://peps.python.org/pep-0202/)）。背景には関数型言語（Haskell や SETL）の影響があります。

それ以前は `map()` と `filter()`、あるいは手書きの `for` ループを使っていました。

```python
squares = list(map(lambda n: n * n, range(10)))   # 旧来の書き方
```

これは「何をしているか」が `lambda` に埋もれて読みにくい、という問題がありました。内包表記は **「集合の内包的記法（数学で言う {x² | x ∈ 0..9} ）」をそのままコードにする** ことで、意図を一目で読めるようにするために追加されました。辞書・集合内包表記はのちに **Python 2.7 / 3.0** で追加されています。

{: .warning }
> **ネストしすぎ注意。** 内包表記が 2 段以上になったり条件が複雑になったら、普通の `for` ループに戻したほうが読みやすいことが多いです。「短く書ける」より「読める」が優先です。

---

## アンパック代入

### 概要

複数の値をまとめて変数に割り当てる機能です。

```python
x, y = 10, 20            # x=10, y=20
x, y = y, x              # 値の交換（一時変数いらず）
```

`*` を使うと「残り全部」を受け取れます。

```python
first, *rest = [1, 2, 3, 4]      # first=1, rest=[2, 3, 4]
first, *middle, last = [1, 2, 3, 4]   # first=1, middle=[2, 3], last=4
```

### なぜ追加されたのか

基本のタプルアンパックは初期からありましたが、`*` を使った「星付きアンパック」は **Python 3.0** で [PEP 3132](https://peps.python.org/pep-3132/) によって追加されました。`lst[0]` と `lst[1:]` のように **インデックスで切り出す定型コードをなくし、構造を見たまま分解できる** ようにするためです。

---

## `*args` と `**kwargs`

### 概要

関数が「任意個の引数」を受け取るための仕組みです。

```python
def total(*args):              # 位置引数をタプルにまとめる
    return sum(args)

total(1, 2, 3)                 # 6

def show(**kwargs):            # キーワード引数を辞書にまとめる
    for key, value in kwargs.items():
        print(key, "=", value)

show(name="Alice", age=30)
```

呼び出し側でも `*` / `**` で「展開」できます。

```python
nums = [1, 2, 3]
total(*nums)                   # total(1, 2, 3) と同じ

opts = {"name": "Bob", "age": 25}
show(**opts)                   # show(name="Bob", age=25) と同じ
```

### なぜ追加されたのか

呼び出し側の引数の個数が分からない関数（ロギング、ラッパー、デコレータなど）を書けるようにするためです。とくに **他の関数を包む（デコレートする）とき**、「どんな引数でもそのまま中の関数へ素通しする」用途で必須になります。詳しくは [関数の高度な機能 → デコレータ]({{ '/functions/' | relative_url }}) を参照してください。

---

## 知っておくと便利な組み込み関数

`for i in range(len(...))` のような C 言語的なループは、Python ではたいてい組み込み関数で置き換えられます。

### `enumerate` — インデックスと値を同時に

```python
for i, name in enumerate(["a", "b", "c"]):
    print(i, name)            # 0 a / 1 b / 2 c
```

`enumerate(seq, start=1)` のように開始番号も指定できます。

### `zip` — 複数のリストを同時に回す

```python
names = ["Alice", "Bob"]
scores = [90, 85]
for name, score in zip(names, scores):
    print(name, score)        # Alice 90 / Bob 85
```

### `any` / `all` — 条件の一括判定

```python
nums = [2, 4, 6]
all(n % 2 == 0 for n in nums)   # True（全部偶数か）
any(n > 5 for n in nums)        # True（5 より大きいものが1つでもあるか）
```

このリポジトリの `partial_sum` も、内包表記とこれらの関数で書き直すと意図が読みやすくなります。

```python
def partial_sum(N, V, A):
    # 全ての部分集合のうち、総和が V になるものが存在するか
    return any(
        sum(ai for idx, ai in enumerate(A) if S & (1 << idx)) == V
        for S in range(2 ** N)
    )
```

### なぜこれらがあるのか

「インデックス変数を手で管理するとオフバイワン（1 個ずれ）バグが起きやすい」という普遍的な問題への答えです。`enumerate` / `zip` は **添字を直接触らずに「何番目の」「対応する」要素を扱える** ようにして、ループの定番バグを減らすために用意されています。

{: .note }
> **格言：The Zen of Python。** 対話シェルで `import this` と打つと、Python の設計哲学が表示されます。「Simple is better than complex」「Readability counts（読みやすさは大事）」など、ここで紹介した機能の背景にある考え方が詰まっています。
