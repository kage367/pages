# pages

kage367 のアプリのページ（プライバシーポリシー・サポートページ）を GitHub Pages で公開する。

公開先: https://kage367.github.io/pages/

```
index.html            アプリ一覧
style.css             共通スタイル
.nojekyll             Jekyll の変換を使わず、ファイルをそのまま公開する
flashcard/
  index.html          ぴよカードの紹介ページ（App Store の「サポートURL」）
  privacy.html        ぴよカードのプライバシーポリシー（App Store の「プライバシーポリシーURL」）
  icon.png            アプリアイコン（flash_card リポジトリの Tools/draw_app_icon.swift で作ったもの）
reshiripi/
  index.html          レシリピの紹介ページ（App Store の「サポートURL」。アプリ内の問い合わせ先・User-Agent の連絡先にも使う）
  privacy.html        レシリピのプライバシーポリシー（App Store の「プライバシーポリシーURL」）
  icon.png            アプリアイコン（my_recipe リポジトリの AppIcon.png を 256px に縮小）
watchpic/
  index.html          Watch Pic の紹介ページ（App Store の「サポートURL」）
  privacy.html        Watch Pic のプライバシーポリシー（App Store の「プライバシーポリシーURL」）
  icon.png            アプリアイコン（watch_pic リポジトリの iPhone 用 AppIcon.png を 256px に縮小）
sukusuku/
  index.html          すくすくの紹介ページ（App Store の「サポートURL」。アプリの設定からも開く）
  privacy.html        すくすくのプライバシーポリシー（App Store の「プライバシーポリシーURL」。アプリの設定からも開く）
  icon.png            アプリアイコン（sukusuku リポジトリの AppIcon.png を 256px に縮小）
```

| ページ | URL |
|---|---|
| アプリ一覧 | https://kage367.github.io/pages/ |
| ぴよカード | https://kage367.github.io/pages/flashcard/ |
| プライバシーポリシー | https://kage367.github.io/pages/flashcard/privacy.html |
| レシリピ | https://kage367.github.io/pages/reshiripi/ |
| レシリピのプライバシーポリシー | https://kage367.github.io/pages/reshiripi/privacy.html |
| Watch Pic | https://kage367.github.io/pages/watchpic/ |
| Watch Pic のプライバシーポリシー | https://kage367.github.io/pages/watchpic/privacy.html |
| すくすく | https://kage367.github.io/pages/sukusuku/ |
| すくすくのプライバシーポリシー | https://kage367.github.io/pages/sukusuku/privacy.html |

## 公開のしかた

1. 変更を `main` に入れて push する
2. 初回だけ: リポジトリの Settings > Pages で
   「Source: Deploy from a branch」→ ブランチ `main` / フォルダ `/ (root)` を選んで保存する
3. 数分で上の URL に反映される

## アプリを増やすとき

1. `flashcard/` と同じ形でアプリごとのフォルダを作る（`index.html` と `privacy.html`）
2. ルートの `index.html` のアプリ一覧に1行足す
3. リンクは相対パスで書く（`../style.css` など）

## 注意

- App Store に出しているあいだ、プライバシーポリシーの URL は生きている必要がある。
  このリポジトリを非公開にしたり、名前を変えたり、ファイルを移動したりすると URL が切れる
- ポリシーの内容を変えたら、ページ内の「最終更新日」も更新する
- `reshiripi/` の URL はアプリ本体(my_recipe の `AppInfo.supportURL`)にも埋め込んでいる。
  フォルダ名を変えるとアプリ内のリンクとサイトへの名乗りの連絡先が切れる
- `sukusuku/` の 2 つの URL もアプリ本体（sukusuku の `AppLinks`）に埋め込んでいる。フォルダ名・ファイル名を変えない
