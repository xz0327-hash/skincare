# 後宮抽獎機 維運筆記
- 前端：https://xz0327-hash.github.io/skincare/
- 中繼站：Cloudflare Worker `notion-proxy`（需按 Deploy）
- 資料庫 ID：173236131e9f80babac9fb245e6f8d2b
- 常見錯誤：401 權杖問題、404 沒授權或 ID 錯、403/CORS 代理被擋

# 後宮抽獎機 v13 排錯與建置紀錄

- 專案網址：https://xz0327-hash.github.io/skincare/
- 原始碼倉庫：https://github.com/xz0327-hash/skincare
- 對應 Notion 資料庫：產品資料庫（Database ID：`173236131e9f80babac9fb245e6f8d2b`）

## 遇到的問題
1. `corsproxy.io` 回 `403 (Forbidden)`，導致抽獎機抓不到 Notion 資料、卡在載入/連線失敗。
2. `<meta name="apple-mobile-web-app-capable" content="yes">` 瀏覽器棄用警告（非致命，順手補上 `mobile-web-app-capable`）。
3. 換成自架中繼站後出現 `401`，代表 Notion 權杖/整合驗證未通過。

## 實際操作步驟
1. 在 Cloudflare 建立 Worker `notion-proxy`（`Protect with Cloudflare Access` 維持關閉），寫入轉發 Notion API 的程式並處理 CORS。
2. 修改 GitHub `index.html` 的 `fetch`，把原本的 `corsproxy.io` 改成指向 `notion-proxy` Worker（並保留原本的解析邏輯）。
3. 在 Notion 確認權杖/整合（中文介面可見「開發人員 > 個人存取權杖 (PAT)」或整合設定），並為目標資料庫授權存取。
4. 在抽獎機頁面使用 F12 開發者工具清除舊的本機儲存空間（Local Storage）後，重新填入 Database ID 與新權杖。
5. 新增 `README.md` 作為公開維運筆記（未寫入任何 Token / 密鑰）。

## 後續檢查備忘
- 若 Worker 出現 `Invalid target` / `400`，檢查 `startsWith` 是否殘留多餘星號或空白，改回 `"https://api.notion.com/"` 後按 **Deploy**。
- 常見狀態碼：401 = 權杖無效/過期、404 = 未授權或 ID 有誤、403/CORS = 代理端攔截。
