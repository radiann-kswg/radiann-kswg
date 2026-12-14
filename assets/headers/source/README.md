# 見出しバナーの元データ

`../01-…webp` などのカテゴリ見出しバナー（2400×600）を再生成するための HTML です。
03（VRChat）は別管理のため含みません。

- `0N-*.html` … 各バナー。文字・色・余白はすべてテキストのまま編集できます（アクセント色は `#046878`）。
- `img/` … カード内の画像。現行バナーからの切り出しなので、元の画像に差し替えるとカード全面にきれいに収まります。
- Claude Design 用の編集キャンバスも同じ構成で作ってあります（アクセント色は Tweaks で変更）。

## 書き出し

ビューポート 2400×600、背景透過で撮影し、webp（品質は現行同等）で保存します。

```js
const { chromium } = require('playwright');
(async () => {
  const b = await chromium.launch();
  const p = await b.newPage({ viewport: { width: 2400, height: 600 } });
  await p.goto('file://' + process.cwd() + '/01-web-database.html', { waitUntil: 'networkidle' });
  await p.evaluate(() => document.fonts.ready);
  await p.screenshot({ path: '01-web-database.png', omitBackground: true });
  await b.close();
})();
```

フォントは Google Fonts（JetBrains Mono / Noto Sans JP）を読み込みます。
