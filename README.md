# LINE 打卡系統 — LIFF 前端

本 repo 只放 LINE LIFF 前端靜態頁面，由 `tools/build-web.js` 從 GAS 專案的樣板檔產生後 push。
後端（Google Apps Script + Google Sheets）不在這裡；前端透過 JSONP 呼叫 GAS Web App：

```
https://script.google.com/macros/s/AKfycbxRxBFIKqhQiYlba0ptw0KXR9_UjxRm1iuLQsFdU-hGN2uRx0qTaoi2WRQVTQXQK7E/exec
```

## 頁面

- `attendance.html` — 打卡（LIFF ID `2011855897-HsfOoY8X`）
- `correct.html` — 補打卡（LIFF ID `2011855897-TagaygPx`）
- `leave.html` — 請假（LIFF ID `2011855897-8yzLQi3O`）
- `profile.html` — 個人資料（LIFF ID `2011855897-FBPMR3ac`）

## LIFF Endpoint URL

```
https://yea1112.github.io/line-clockin-liff/<page>.html
```

每個 LIFF ID 的 Endpoint URL 必須對應上面的網址，LIFF 才能在最上層頁面正常初始化。

## 隱私權政策

`privacy.html` 供 LINE Login channel 發布審核填寫，內容來源為 `tools/privacy.html`，修改後重新 build 即可。
公開網址：`https://yea1112.github.io/line-clockin-liff/privacy.html`

## 重新產生

在 GAS 專案目錄執行 `node tools/build-web.js`，再把 `web/` 的內容 push 上來。
