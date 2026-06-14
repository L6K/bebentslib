---
title: 例外処理
nav_order: 6
---

# 例外処理
{: .no_toc }

エラーが起きたときに、プログラムを止めずに対処するための仕組みと、その背後にある考え方を扱います。

- TOC
{:toc}

---

## 概要

```python
try:
    value = int(user_input)          # 失敗するかもしれない処理
except ValueError:
    print("数値を入力してください")    # 特定の例外をつかまえて対処
else:
    print("OK:", value)              # 例外が出なかったときだけ実行
finally:
    print("ここは必ず実行される")      # 後始末（出ても出なくても）
```

| 節 | 実行されるタイミング |
|----|------|
| `try` | まず試す |
| `except` | 指定した例外が発生したとき |
| `else` | 例外が **発生しなかった** とき |
| `finally` | 例外の有無に関わらず **必ず** |

複数の例外を扱い分けることもできます。

```python
try:
    risky()
except (ValueError, TypeError) as e:    # 複数まとめて
    print("入力エラー:", e)
except Exception as e:                  # それ以外の想定外
    print("予期せぬエラー:", e)
    raise                               # 握りつぶさず上に投げ直す
```

---

## EAFP — Python の例外との付き合い方

Python では、エラーになりそうな条件を **事前に全部チェックする** のではなく、**「まずやってみて、ダメなら例外でつかまえる」** スタイルが推奨されます。これを **EAFP（Easier to Ask Forgiveness than Permission：許可を得るより許しを請うほうが簡単）** と呼びます。

```python
# LBYL（Look Before You Leap：跳ぶ前に見る）— 他言語的
if key in my_dict:
    value = my_dict[key]
else:
    value = default

# EAFP — Pythonic
try:
    value = my_dict[key]
except KeyError:
    value = default
```

### なぜ EAFP なのか

1. **競合状態（レース）を避けられる。** 「存在チェック → アクセス」の間に状態が変わる可能性がありますが、EAFP は「アクセスして失敗したら対処」なので隙間がありません（ファイルやスレッドで重要）。
2. **正常系が速い。** Python では `try` を設置するコスト自体はほぼゼロで、例外が **発生しなければ** オーバーヘッドがありません。チェックを毎回行う LBYL より、成功が大半のケースでは効率的です。

{: .note }
> もちろん EAFP が常に正解ではありません。「辞書から取れなければデフォルト」のような頻出ケースは `my_dict.get(key, default)` のほうが簡潔です。例外は **「本当に例外的なこと」** に使うのが基本です。

---

## 自分の例外を作る

`Exception` を継承するだけで独自の例外型を作れます。エラーの種類を呼び出し側で区別できるようになります。

```python
class InsufficientBalanceError(Exception):
    """残高不足を表す例外。"""

def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientBalanceError(f"残高 {balance} に対して {amount} は引き出せません")
    return balance - amount
```

---

## よくある落とし穴

{: .warning }
> **裸の `except:` を書かない。**
> ```python
> try:
>     ...
> except:          # ❌ Ctrl+C(KeyboardInterrupt) や SystemExit まで握りつぶす
>     pass
> ```
> これだと止めたいときに止められず、バグも見えなくなります。少なくとも `except Exception:` に、できれば **つかまえたい具体的な例外型** に限定しましょう。

{: .warning }
> **例外を握りつぶさない。** `except ...: pass` で何も対処しないと、問題が静かに進行して原因究明が困難になります。対処できないなら、ログを残すか `raise` で投げ直しましょう。

---

## 例外チェイン（`raise ... from`）

`from` を使うと「この例外は、もとはあの例外が原因」という関係を残せます（**Python 3.0**, [PEP 3134](https://peps.python.org/pep-3134/)）。

```python
try:
    config = parse(raw)
except ValueError as e:
    raise ConfigError("設定の読み込みに失敗") from e
```

トレースバックに「The above exception was the direct cause of...」と表示され、根本原因をたどりやすくなります。
