# Python 学習ウィキ（GitHub Pages）

このフォルダは、GitHub Pages で公開する Python 学習ウィキのソースです。
[Jekyll](https://jekyllrb.com/) + [just-the-docs](https://just-the-docs.com/) テーマで作られています。

## 公開（GitHub Pages の有効化）手順

GitHub のリポジトリ設定から、このフォルダをサイトとして公開します。

1. GitHub でこのリポジトリを開き、**Settings → Pages** を開く
2. **Build and deployment** の **Source** を `Deploy from a branch` にする
3. **Branch** で、このウィキがあるブランチ（例: `claude/python-learning-guide-ml1pjj`、または `master` にマージ後は `master`）を選び、フォルダを **`/docs`** に設定して **Save**
4. 数分待つと `https://l6k.github.io/bebentslib/` で公開されます

> メモ: 通常は `master`（デフォルトブランチ）にマージしてから公開するのがおすすめです。
> ブランチのまま公開することもできますが、その場合は上記 3 でそのブランチを選びます。

## ローカルでプレビューする（任意）

```console
$ cd docs
$ gem install bundler jekyll
$ bundle init
$ bundle add github-pages --group jekyll_plugins
$ bundle exec jekyll serve
```

ブラウザで `http://127.0.0.1:4000/bebentslib/` を開くと確認できます。

## 構成

| ファイル | 内容 |
|----------|------|
| `_config.yml` | サイト設定（テーマ・検索など） |
| `index.md` | トップページ（目次） |
| `pythonic.md` 〜 `environment.md` | 各トピックの解説ページ |

ページの並び順は、各ファイル先頭の `nav_order` で決まります。
新しいページを足すときは、同じように front matter（`---` で囲んだ部分）に
`title` と `nav_order` を書いてください。
