# maziwa-lab.github.io

Maziwa Lab の Web サイト（https://maziwa-lab.github.io）。今は1ページだけ（company #36）。

- `index.html` を直して main にプッシュすると、1分ほどで変わる
- 日本語と英語は `class="ja"` と `class="en"` で並べて書き、右上のボタンで切り替える。日本語は `<wbr>` の所でだけ折り返す
- sns の `伏せる言葉.txt` にある言葉（仕組み・値段・計画の日付・町の名前など）は入れない（company #24 まで）
- ロゴは company/logo から写した物。ロゴを変えたら `logo.svg`・`mark.svg`・`icon.svg`・`apple-touch-icon.png` も替える
- 共有したときの画像 `og.png` は `tools/og.html` から作る:

```
google-chrome --headless=new --hide-scrollbars --window-size=1200,630 --screenshot=$PWD/og.png file://$PWD/tools/og.html
```
