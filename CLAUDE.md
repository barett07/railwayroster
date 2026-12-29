# CLAUDE.md — railwayroster

**彰化機務段輪班查詢系統** — 供單位約 120 名司機員查詢當月及次月工作班表。屬於未來工會網站的輪班查詢模組,目前獨立部署。

- 一般同仁:輸入員工編號 → 查詢個人班表 → 訂閱手機行事曆
- 管理員(Stan):`?admin=1` + 密碼 → 上傳公司月班表 Excel → 存入 Supabase

## 架構速覽

- 前端:單一 `index.html`(HTML + CSS + JS inline,無 build tool),GitHub Pages 部署
- 後端:Supabase 專案 `pgvrnhzbxgwcqbzeanai`(與 railwayshift **分開**)
- 資料表:`workers`、`monthly_schedules`;`shifts` 只剩備援用途(快照抓不到時退回,不再維護)。Edge Function:`admin-write`(寫入)、`calendar`(iCal)
- **工作班定義單一來源**:railwayshift 改點快照 `https://barett07.github.io/railwayshift/data/shift-versions.json`(四版起,依日期選版,`575AV` 別名對應 `575V`),班卡圖讀分版路徑 `images/{effectiveFrom}/{班號}.jpeg`。管理員「工作班資料庫」唯讀顯示快照(可切換歷史版),無手動新增/編輯/刪除/匯入;定義修正一律走 railwayshift 快照流程。iCal `calendar` 同樣依日期選版,抓不到退回 `shifts` 表
- 個人臨時修改只存 localStorage(`rr_to_<員工編號>`,每個員工編號各一份),**刻意不進資料庫**:換裝置查同一員工編號看不到、iCal 訂閱也吃不到,這不是 bug(原因與同步方案見 NOTES.md「tempOverrides 結構」)

## 先讀這些

- **`NOTES.md`** — 所有技術細節:資料表 schema、狀態變數、資料流(getDayInfo / codeToInfo)、tempOverrides、班卡與月曆規則、上傳流程、iCal、UI 行動裝置規範、資安架構、踩坑記錄。**動任何功能前先查對應段落。**

## ⚠️ 紅線(不知道就會犯錯,細節在 NOTES.md)

1. **innerHTML 中所有來自 Supabase 的文字必須套 `escapeHtml()`**
2. **寫入一律走 Edge Function `admin-write`**(RLS:anon 只能 SELECT);**部署一律用 `./deploy.sh`**(verify_jwt 已寫死在 `supabase/config.toml`,腳本含部署後自動驗證),避免用 MCP 部署(verify_jwt 預設 true 會被靜默重置)
3. **upsert 前 client 端先去重**:PostgREST `merge-duplicates` 不處理同批次內的重複行,會 500
4. **`is_overnight` 欄位不可信**,跨日判斷用 `endTime <= startTime`
5. CSS 行動裝置規範:input 字體 ≥ 16px、觸控目標 ≥ 40px、新增 `:hover` 必須同步加 `@media (hover: none)` reset 行、圖示按鈕加 `aria-label`
6. iCal 有 `TZID` 就必須有 `VTIMEZONE` 區塊,結尾要補 `\r\n`
7. **對比度須過 WCAG AA**(按鈕文字、表單標籤、placeholder、focus 框、錯誤訊息都算);**不要用裸 `vh`**:版面高度(`min-height`)用 `dvh`、彈窗/捲動區上限(`max-height`)用 `svh`,並保留 `vh` 那行當舊機 fallback(同仁手機版本不一)。**兩種模式下 `vh` 都大於可見高度**:Safari 分頁差約 40px(網址列)、加到主畫面的 standalone 差約 62px(狀態列,更嚴重);**不用純黑 `#000` / 純白 `#fff`**,改用 off-black / off-white
8. **畫面上的數字一律來自真實資料**;示範/假資料必須明顯標示,不可混充真實數據。**空狀態、載入中、錯誤狀態都要有畫面**,不能空白

## ✅ 改完自檢(交付前逐條確認)

- 改了 CSS?→ 新增的 `:hover` 都加進 reset 區塊了;input 字體 ≥ 16px;觸控目標 ≥ 40px;圖示按鈕有 `aria-label`
- 改了畫面?→ 對比度過 WCAG AA;高度單位對(min-height→`dvh`、max-height→`svh`,各保留 `vh` fallback);沒有純黑純白;空/載入中/錯誤狀態都有畫面;數字都是真的
- 改了 innerHTML?→ Supabase 來的文字都套了 `escapeHtml()`
- 改了上傳流程?→ upsert 前有 client 端去重
- 改了 Edge Function?→ 用 `./deploy.sh` 部署且驗證全綠
- 在本地實際開啟頁面看過改動,不是只看程式碼

## 協作規則

- **寫任何程式碼前**,先與 Stan 討論方向,等 Stan 說「開始生成」才動手,不可推測性實作
- **發布三步驟,不可跳過**:1. 本地預覽讓 Stan 確認 → 2. Stan OK 後才 `git add` + `git commit` → 3. Stan 明確說「推上去」才 `git push`
- 傾向修改現有檔案,不新增;不加非必要的 error handling、fallback 或 future-proof 設計
- 沒有 build tool、沒有 npm,直接改 index.html
