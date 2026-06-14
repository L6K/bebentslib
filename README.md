# このライブラリを使う際は自己責任でお願いします

> 📘 **Python 学習ウィキ** を `docs/` に用意しました。中級者向けに、Python の書き方・概念・機能を「概要」と「なぜ追加されたのか」とともに解説しています。公開手順は [`docs/README.md`](docs/README.md) を参照してください（GitHub Pages 有効化後は `https://l6k.github.io/bebentslib/` で閲覧できます）。

## 実装済モジュール
### 最大公約数 gcd(int a,int b)
引数に入れた二つの整数a,bの最大公約数を返します。
中身はユークリッドの互除法です。

### 部分和判断　partial_sum(int n,int v,list a)
n個の整数a1,a2...anからいくつかの整数を選んで総和をとった場合、総和をvにすることができるかの判断を行うモジュールです。
返り値はboolean型で上記が真の場合True,偽の場合Falseで返します。


This project is licensed under the MIT License, see the LICENSE.txt file for details