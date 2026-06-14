---
title: コンテキストマネージャ
nav_order: 5
---

# コンテキストマネージャ（`with` 文）
{: .no_toc }

「使い終わったら必ず後始末する」を **書き忘れようがない形** にする仕組みです。

- TOC
{:toc}

---

## 概要

ファイルを開いたら閉じる、ロックを取ったら解放する――こうした「対」になる処理を `with` 文で囲むと、ブロックを抜けるときに自動で後始末されます。

```python
with open("data.txt") as f:
    text = f.read()
# ここに来た時点で、f は自動的に閉じられている（例外が出ても閉じられる）
```

`with` を使わないと、こう書く必要があります。

```python
f = open("data.txt")
try:
    text = f.read()
finally:
    f.close()        # 例外が出ても確実に閉じるため finally に書く
```

`with` 文はこの `try / finally` を裏でやってくれているわけです。

---

## なぜ追加されたのか

`with` 文は **Python 2.5（2006年）** で [PEP 343](https://peps.python.org/pep-0343/) により追加されました。

動機は明快で、**「`f.close()` の書き忘れ」「例外時に後始末されない」というバグが非常に多かった** ことです。とくに、

- ファイルを閉じ忘れてファイルディスクリプタが枯渇する
- 例外で `close()` まで到達せず、データが書き込まれない

といった問題は初心者・熟練者を問わず起こります。`try/finally` で防げますが、毎回書くのは面倒でやはり忘れます。そこで **「確保と解放のペア」を型として表現し、構文レベルで強制する** のが `with` の狙いです。

---

## 自分で作る：`__enter__` / `__exit__`

クラスに `__enter__`（開始時）と `__exit__`（終了時）を定義すれば、自作の型を `with` で使えます。

```python
class Timer:
    def __enter__(self):
        import time
        self.start = time.perf_counter()
        return self                       # as で受け取る値
    def __exit__(self, exc_type, exc_value, traceback):
        import time
        print(f"{time.perf_counter() - self.start:.4f}秒")
        # False を返す（または何も返さない）と、発生した例外はそのまま伝播する

with Timer():
    sum(range(10_000_000))                # 処理時間が表示される
```

`__exit__` には「ブロック内で発生した例外の情報」が渡ってきます。ここで例外を握りつぶすか伝播させるかを制御できます。

---

## もっと簡単に：`contextlib.contextmanager`

クラスを書くのが大げさなときは、ジェネレータ（[`yield`]({{ '/iterators-generators/' | relative_url }})）とデコレータで書けます。

```python
from contextlib import contextmanager

@contextmanager
def timer():
    import time
    start = time.perf_counter()
    yield                                  # ここで with ブロックが実行される
    print(f"{time.perf_counter() - start:.4f}秒")

with timer():
    sum(range(10_000_000))
```

`yield` の **手前が `__enter__`、後ろが `__exit__`** に相当します。1 つの関数で前処理と後処理をまとめて書けるので読みやすい、というのが利点です。

{: .note }
> 複数のリソースを同時に開くときは、カンマで並べられます。
> ```python
> with open("in.txt") as src, open("out.txt", "w") as dst:
>     dst.write(src.read())
> ```
