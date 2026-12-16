# kogoren-live

兵庫県高等学校・中学校ゴルフ連盟の大会運営システムの、Google の外に置く入口のページ（GitHub Pages）。

- `live/` 暫定成績（`?live=鍵`）
- `attest/` アテスト確認（`?t=鍵`）

どちらも自動で作ったファイルです。直すときは golf-taikai-shiryo の `src/LivePage.html`・`src/AttestPage.html` を直し、`tools/build-live-page.js`・`tools/build-attest-page.js` で作り直してください。成績などのデータはここには置きません。
