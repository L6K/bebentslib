---
title: 文字列と f-string
nav_order: 10
---

# 文字列と f-string
{: .no_toc }

文字列のフォーマット（変数を埋め込んだ文字列を作ること）は、Python で何度も書く操作です。その「現在のベストプラクティス」と、そこに至るまでの歴史を見ていきます。

- TOC
{:toc}

---

## 概要：f-string

文字列の前に `f` を付けると、`{ }` の中に **式をそのまま書いて埋め込め** ます。

```python
name = "Alice"
age = 30
print(f"{name} は {age} 歳です")        # Alice は 30 歳です

# 中では計算も関数呼び出しもできる
print(f"来年は {age + 1} 歳")            # 来年は 31 歳
print(f"名前の長さ: {len(name)}")        # 名前の長さ: 5
```

書式指定（桁数・小数点など）も `:` の後ろに書けます。

```python
pi = 3.14159
print(f"{pi:.2f}")        # 3.14       （小数点以下2桁）
print(f"{1000000:,}")     # 1,000,000  （3桁区切り）
print(f"{42:08b}")        # 00101010   （8桁の2進数）
print(f"{0.25:.0%}")      # 25%        （パーセント表示）
```

**デバッグに便利な `=`**（3.8〜）：変数名と値を同時に出せます。

```python
x = 10
print(f"{x = }")          # x = 10
```

---

## なぜ追加されたのか

f-string は **Python 3.6（2016年）** で [PEP 498](https://peps.python.org/pep-0498/) により追加されました。これを理解するには、それ以前の 3 つの方法を知ると分かりやすいです。

```python
name, age = "Alice", 30

# ① % 演算子（最古・C 言語由来）
"%s は %d 歳" % (name, age)

# ② str.format()（Python 2.6〜）
"{} は {} 歳".format(name, age)

# ③ f-string（Python 3.6〜）
f"{name} は {age} 歳"
```

①②の問題は、**「埋め込む値が文字列の本体から離れている」** ことです。プレースホルダ（`%s` や `{}`）の順番と、後ろに並べる変数の順番を **目で対応させる** 必要があり、数が増えるとずれてバグになります。

f-string は **「埋め込みたい場所に、埋め込みたい式を直接書く」** ことで、この対応付けの問題を根本からなくしました。読みやすく、しかも実装上は最速（コンパイル時に展開される）です。今では特別な理由がない限り、f-string が第一選択です。

{: .warning }
> **ユーザー入力を f-string で SQL やコマンドに埋め込まない。** `f"SELECT * FROM users WHERE name = '{user_input}'"` は SQL インジェクションの温床です。SQL はプレースホルダ（`cursor.execute("... WHERE name = ?", (user_input,))`）を使いましょう。f-string は「文字列を組み立てる」道具であって「安全にエスケープする」道具ではありません。

---

## 覚えておくと便利な文字列メソッド

```python
s = "  Hello, World  "

s.strip()                 # 'Hello, World'（前後の空白除去）
s.strip().lower()         # 'hello, world'
"a,b,c".split(",")        # ['a', 'b', 'c']
"-".join(["a", "b", "c"]) # 'a-b-c'
"hello".startswith("he")  # True
"file.txt".endswith(".txt")   # True
"abc".replace("b", "X")   # 'aXc'
```

{: .note }
> **文字列はイミュータブル（変更不可）。** `replace` などは新しい文字列を返すだけで、元の文字列は変わりません。また、ループで `s += ...` を大量に繰り返すと毎回コピーが発生して遅くなるので、リストに溜めて最後に `"".join(parts)` するのが定石です。

---

## 生文字列（raw string）

`r"..."` と書くと、`\n` などのエスケープを解釈せず、書いたままの文字列になります。正規表現や Windows のパスで重宝します。

```python
import re
re.findall(r"\d+", "a12b34")     # ['12', '34']  （r が無いと \d が警告対象に）
path = r"C:\Users\name"          # バックスラッシュをそのまま扱える
```
