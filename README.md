# ptw-web

作業許可單系統的員工網頁（GitHub Pages）。後端是 Google Apps Script（`doPost`），登入用共用的 Google 登入小程式（`a=ptw`）。

- `index.html`：頁面（目前是登入測試頁：Google 登入後顯示自己的權限）
- `config.js`：後端與登入小程式網址（不是秘密）

裝置金鑰存在本網域的 localStorage（`deviceKey_v1`，與同網域其他系統共用）；身分由後端依「裝置金鑰 → 員工代碼」判斷。
