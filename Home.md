## 研究室ホームページ作成方法

新しいWebページを作成するには、任意のディレクトリにmarkdownファイルやHTMLファイルを置くだけでOKです。

markdownページのタイトルを設定するには、markdownファイルの先頭に

```md
---
title: ＜ここにタイトルを入力＞
---

```

のように記述してください（[Front-matter形式](https://qiita.com/amay077/items/e27f9b4e2374b70a5dfb)）。

### その他

現在の研究室ホームページはシンプルな静的ファイルサーバーです。<br>
ただし、

- markdownファイルは自動でHTMLファイルに変換されます。
- TypeScriptファイルは自動でJavaScriptに変換されます。
- `/`で終わるパスは同階層の`README.md`にリダイレクトされます。（`/foo/`は`/foo/README.md`にリダイレクト）

> ※なぜこうなっているのか？→GitHub上で有効な`[page](./file.md)`のような相対リンクをWebサイト上でもそのまま使えるようにするため

- markdownの書き方は[GitHubのドキュメント](https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)などを参考にしてください。（リンクの張り方、太線、取り消し線など）
