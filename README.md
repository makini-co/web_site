# web_site

Maziwa Lab の Web サイト: <https://maziwa-lab.github.io/web_site/>

今は1ページだけ（company #36）。

## これからの予定（ロードマップ）

| 時期 | やること | Issue |
|---|---|---|
| 2027年7月 | 会社名を決めたら、同じ名前の .com などのドメインを取り、サイトをそのドメインにする。会社の情報と会社のメールも足す | company #38 |
| 2028年8〜9月 | 撃退器の製品のページ（値段・保証と修理・特定商取引法の表示）を足す | company #39 |

ドメインを付けると、サイトはドメインのトップ（例: https://ドメイン/）で開くようになる。

## 直し方

- `index.html` を直して main にプッシュすると、1分ほどで変わる
- 日本語と英語は `class="ja"` と `class="en"` で並べて書き、右上のボタンで切り替える。日本語は `<wbr>` の所でだけ折り返す
- sns の `伏せる言葉.txt` にある言葉（仕組み・値段・計画の日付・町の名前など）は入れない（company #24 まで）
- ロゴは company/logo から写した物。ロゴを変えたら `logo.svg`・`mark.svg`・`icon.svg`・`apple-touch-icon.png` も替える
- 共有したときの画像 `og.png` は `tools/og.html` から作る:

```
google-chrome --headless=new --hide-scrollbars \
  --window-size=1200,630 \
  --screenshot=$PWD/og.png \
  file://$PWD/tools/og.html
```
