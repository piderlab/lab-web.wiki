## 研究室ホームページ作成方法

新しいWebページを作成するには、任意のディレクトリにmarkdownファイルやHTMLファイルを置くだけでOKです。

### 方法1. GitHub上で編集

- [Codeタブ](https://github.com/piderlab/lab-web)からCreate new Fileをクリックして新しいファイルを追加します。

    ![image](https://user-images.githubusercontent.com/40050810/215330233-0c4bad17-5c53-4e77-8d46-7dd4b08762b6.png)

- または、既存のコードを編集します。

    ![image](https://user-images.githubusercontent.com/40050810/215330298-3c2f4785-5014-495c-baa2-f956775644e4.png)

その後、

1. ファイルを変更したら、新しいブランチを作成し、
2. コミットし、
3. プッシュし、
4. プルリクエストを開き、
5. マージします。

### 方法2. GitHub Codespaces上で編集

1. [Codeタブ](https://github.com/piderlab/lab-web)からGitHub Codespacesを開きます。

    ![image](https://user-images.githubusercontent.com/40050810/215329492-87b2b54d-ae40-460d-8a48-d8c07c931e82.png)

2. GitHub Codespaces内で`serve.ts`を開き、右上の`▶`ボタンを押してサーバーを起動します。

    ![image](https://user-images.githubusercontent.com/40050810/215329094-cdbdd3cb-9df2-4241-a055-f3e604f29128.png)

3. 「ブラウザーで開く」をクリックすると、ブラウザから開発環境のサーバーにアクセスできます。

    ![image](https://user-images.githubusercontent.com/40050810/215330468-542def54-f39c-43bb-8ea5-f7da0bd70d08.png)

4. ファイルを変更したら、新しいブランチを作成し、
5. コミットし、
6. プッシュし、
7. プルリクエストを開き、
8. マージします。

### 方法3. ローカルで編集

1. [Deno](https://deno.land/)をインストールします。
2. `git clone`します。
3. ファイルを変更したら、新しいブランチを作成し、
4. コミットし、
5. プッシュし、
6. プルリクエストを開き、
7. マージします。



## Google検索設定など

- https://search.google.com/search-console?resource_id=https%3A%2F%2Fpiderlab.deno.dev%2F
- 更新したときは↑から「インデックス登録リクエスト」すると検索結果への反映が速くなります。

### その他

現在の研究室ホームページはシンプルな静的ファイルサーバーです。<br>
ただし、

- markdownファイルは自動でHTMLファイルに変換されます。
- TypeScriptファイルは自動でJavaScriptに変換されます。
- `/`で終わるパスは同階層の`README.md`にリダイレクトされます。（`/foo/`は`/foo/README.md`にリダイレクト）

> ※なぜこうなっているのか？→GitHub上で有効な`[page](./file.md)`のような相対リンクをWebサイト上でもそのまま使えるようにするため

- markdownの書き方は[GitHubのドキュメント](https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)などを参考にしてください。（リンクの張り方、太線、取り消し線など）

markdownページのタイトルを設定するには、markdownファイルの先頭に

```md
---
title: ＜ここにタイトルを入力＞
---

```

のように記述してください（[Front-matter形式](https://qiita.com/amay077/items/e27f9b4e2374b70a5dfb)）。
