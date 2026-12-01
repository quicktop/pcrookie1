# A-Zheng｜阿正老師的數位教育實驗室

正式網址：https://pcrookie.tw

以 Next.js 靜態輸出部署至 Cloudflare Pages。網站內容與圖片保留自原 Sites 專案。

## 本機執行

需要 Node.js 22.13 以上。

```sh
npm ci
npm run dev
```

## Cloudflare Pages

- Production branch: `main`
- Build command: `npm run build`
- Build output directory: `out`
- Environment variable: `NODE_VERSION=22`
- Custom domain: `pcrookie.tw`

推送至 main 後，Cloudflare Pages 會自動建置與發布。網域、canonical、Open Graph 圖片、分享預覽與 sitemap 使用 https://pcrookie.tw。

## 網域切換順序

1. 在 Cloudflare 確認 `pcrookie.tw` zone 已啟用，且註冊商使用該 zone 指定的名稱伺服器。
2. 在既有 Pages 專案的 Custom domains 加入 `pcrookie.tw`，由 Pages 建立對應 DNS 記錄。
3. 等待網域與 HTTPS 憑證啟用，確認首頁及圖片可正常讀取後，再合併此網域更新至 `main`。
4. 確認正式部署的 canonical、分享圖片、`/robots.txt` 與 `/sitemap.xml` 均使用新網域。
5. 在 `pcrookie.net` zone 建立僅比對主機名稱 `pcrookie.net` 的 301 轉址，目標為 `https://pcrookie.tw` 加上原始路徑，並保留查詢字串。若有使用 `www.pcrookie.net`，另確認其 DNS、憑證與轉址。
6. 保留舊網域與必要的 DNS 設定；`coding.pcrookie.net` 是獨立服務，不套用本次首頁轉址。
7. 在 Search Console 驗證新網域、提交 sitemap，並視舊站驗證狀態提交網址變更。

請勿以涵蓋所有子網域的規則轉址 `*.pcrookie.net`，以免影響程式教學平台等服務。
