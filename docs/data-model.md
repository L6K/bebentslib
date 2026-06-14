---
title: クラスとデータモデル
nav_order: 7
---

# クラスとデータモデル（ダンダーメソッド）
{: .no_toc }

`__init__` のような **アンダースコア 2 つで囲まれたメソッド** を「ダンダー（double underscore）メソッド」または「特殊メソッド」と呼びます。これは Python の心臓部とも言える仕組みです。

- TOC
{:toc}

---

## 概要：演算子も `for` も `print` も、実はメソッド呼び出し

Python の組み込み構文や関数の多くは、**裏で対応するダンダーメソッドを呼んでいる** だけです。

| あなたが書くコード | 実際に呼ばれるもの |
|--------------------|--------------------|
| `a + b` | `a.__add__(b)` |
| `len(a)` | `a.__len__()` |
| `a[i]` | `a.__getitem__(i)` |
| `print(a)` / `str(a)` | `a.__str__()` |
| `a == b` | `a.__eq__(b)` |
| `for x in a` | `a.__iter__()` |
| `a()` | `a.__call__()` |
| `with a:` | `a.__enter__()` / `a.__exit__()` |

つまり、自分のクラスにこれらを定義すれば、**組み込み型と同じように演算子や構文で扱える** ようになります。

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, other):              # + の定義
        return Vector(self.x + other.x, self.y + other.y)

    def __repr__(self):                    # デバッグ表示の定義
        return f"Vector({self.x}, {self.y})"

    def __eq__(self, other):               # == の定義
        return (self.x, self.y) == (other.x, other.y)

v = Vector(1, 2) + Vector(3, 4)
print(v)                                   # Vector(4, 6)
v == Vector(4, 6)                          # True
```

---

## なぜこの設計なのか

この仕組みは Python の **「データモデル」** と呼ばれ、言語の根幹をなす設計思想です。

狙いは **「組み込み型とユーザー定義型を対等に扱う」** こと。たとえば自作の `Vector` でも `Money` でも、`+` で足せて `len()` で長さが取れて `for` で回せる――利用する側は「組み込みかどうか」を意識する必要がありません。これは、特別なメソッド名を「フックポイント」としてあらかじめ決めておき、構文側がそれを呼ぶ、というシンプルなルールで実現されています。

{: .highlight }
> 公式ドキュメントの [Data Model](https://docs.python.org/ja/3/reference/datamodel.html) の章に、すべてのダンダーメソッドが載っています。Python を深く理解したくなったら、ここが「設計図」です。

---

## `__str__` と `__repr__` の違い

両方とも文字列表現ですが、目的が違います。

| メソッド | 目的 | 呼ばれる場面 |
|----------|------|--------------|
| `__repr__` | **開発者向け**（曖昧さのない表現） | デバッガ、対話シェル、`repr()` |
| `__str__` | **利用者向け**（読みやすい表現） | `print()`、`str()` |

```python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius
    def __repr__(self):
        return f"Temperature(celsius={self.celsius})"     # 復元できる形が理想
    def __str__(self):
        return f"{self.celsius}°C"                         # 人が読む形

t = Temperature(25)
print(t)     # 25°C        ← __str__
t            # Temperature(celsius=25)  ← __repr__（対話シェル）
```

{: .note }
> どちらか一方だけ定義するなら **`__repr__` を優先** しましょう。`__str__` が無いときは `__repr__` が代わりに使われますが、逆はありません。最低限 `__repr__` があると、デバッグ時に「`<__main__.Temperature object at 0x...>`」という無意味な表示を避けられます。

---

## `@property` — 属性のように見えるメソッド

「計算で求まる値」を、メソッド呼び出し（`obj.area()`）ではなく属性アクセス（`obj.area`）の形で提供できます。

```python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    @property
    def area(self):
        return 3.14159 * self.radius ** 2

c = Circle(10)
c.area        # 314.159   ← () が要らない
```

### なぜあるのか

最初は普通の属性 `self.area` で公開していたものを、後から「計算式に変えたい」「値のチェックを入れたい」となっても、`@property` を使えば **利用側のコード（`c.area`）を一切変えずに** 内部実装だけ差し替えられます。「最初から getter/setter を書くな、必要になってから property にしろ」という Python の実用主義を支える機能です。
