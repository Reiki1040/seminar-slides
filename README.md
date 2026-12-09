# seminar-slides

卒業研究のゼミ発表用Webスライドを、GitHub Pagesで公開するためのリポジトリです。
各回の資料は日付ごとのディレクトリに置き、個別のURLから閲覧できます。

```
seminar-slides/
├── index.html        ゼミ資料の一覧ページ
├── .nojekyll         GitHub PagesでJekyll処理を無効化する
├── README.md
├── assets/           一覧ページなどで共有する画像・CSS（必要な場合のみ）
└── YYYY-MM-DD/
    └── index.html    その回のWebスライド
```

公開URL（Pages有効化後）:

- 一覧: `https://<GitHubユーザー名>.github.io/seminar-slides/`
- 各回: `https://<GitHubユーザー名>.github.io/seminar-slides/2026-12-09/`

## 公開してはいけないもの

このリポジトリは公開されます。次のものは置かないでください。

- 実験の生ログ、CSV、分析用データ、参加者の回答
- 参加者の氏名などの個人情報、セッションID、IPアドレス、自由記述
- 参加者のプレイ映像やスクリーンショット
- 認証情報、APIキー、`.env`
- 未公開の論文原稿、指導教員とのやり取り

スライドのHTMLには、画面に出ない発表者ノート（`N` キーで表示）も含まれます。
ノートも公開されるものとして内容を確認してください。

## 次回以降の資料を追加する手順

1. 発表日の名前でディレクトリを作り、スライドを `index.html` として置く。

   ```bash
   mkdir 2026-12-16
   cp /path/to/seminar_20261216_web.html 2026-12-16/index.html
   ```

2. 公開前に内容を確認する。

   ```bash
   # 外部URL・埋め込みデータの有無
   grep -oE 'https?://[^"'"'"' )<]*' 2026-12-16/index.html | sort -u
   grep -oE 'data:[a-z/+]+;base64' 2026-12-16/index.html | sort | uniq -c
   ```

   - 発表者ノートを含め、参加者を特定できる情報がないか
   - 埋め込み画像が参加者の記録ではないか

3. `index.html`（一覧）の `<ul>` の **先頭** に1件追加する。
   「最新」バッジは先頭の項目にだけ自動で表示されます。

   ```html
   <li>
     <a class="card" href="2026-12-16/">
       <span class="date">2026.12.16</span>
       <span>
         <p class="title">12/10〜12/16 進捗報告<span class="badge">最新</span></p>
         <p class="desc">発表内容の短い説明</p>
       </span>
       <span class="open">開く →</span>
     </a>
   </li>
   ```

4. ローカルで表示を確認する。

   ```bash
   python3 -m http.server 8000
   # http://localhost:8000/ と http://localhost:8000/2026-12-16/ を開く
   ```

5. コミットしてpushする。1〜2分でGitHub Pagesに反映されます。

   ```bash
   git add 2026-12-16 index.html
   git commit -m "2026-12-16 ゼミ資料を追加"
   git push
   ```

6. Googleスライドに各回のURLを貼る。

## 既存の資料を修正する手順

同じ日付ディレクトリの `index.html` を上書きしてコミット・pushします。URLは変わりません。
反映されない場合は、ブラウザで強制再読み込み（Ctrl+Shift+R）してください。

## GitHub Pagesの設定（初回のみ）

リポジトリの Settings → Pages で次のように設定します。

- Source: Deploy from a branch
- Branch: `main` / `/ (root)`
