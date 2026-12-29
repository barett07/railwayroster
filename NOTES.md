# NOTES — railwayroster 技術細節與踩坑記錄

## Supabase 資料表

### `workers`
| 欄位 | 型態 | 說明 |
|---|---|---|
| employee_id | text (PK) | 員工編號(如 651692) |
| name | text | 姓名 |

### `shifts`(備援,不再維護)

工作班定義已改為單一來源:前端與 iCal 都讀 railwayshift 改點快照 `data/shift-versions.json` 依日期選版(見 CLAUDE.md)。此表只在快照抓不到時當備援顯示,內容可能過時,不要再更新它,也不要把顯示邏輯改回讀它。
| 欄位 | 型態 | 說明 |
|---|---|---|
| id | text (PK) | 班次代號(如 `550`、`576V`) |
| name | text | 班次名稱 |
| start_time | text | 上班時間(HH:MM) |
| end_time | text | 下班時間(HH:MM) |
| special_note | text | 備註 |
| is_overnight | boolean | 是否跨日(勿依賴此欄,用時間比較判斷) |

### `monthly_schedules`
| 欄位 | 型態 | 說明 |
|---|---|---|
| year | int | 年 |
| month | int | 月(1–12) |
| employee_id | text (FK → workers) | 員工編號 |
| day | int | 日(1–31) |
| shift_code | text | 班次代號或「休」「例假」「—」等 |

Unique constraint: `(year, month, employee_id, day)`

## 狀態變數(index.html)

```javascript
let employeeId   = '';          // 目前查詢的員工編號(localStorage: 'rr_emp_id')
let employeeName = '';          // 員工姓名(localStorage: 'rr_emp_name')
let shiftsMap    = {};          // 備援定義 id → shift 物件(快照抓不到時用)
let shiftVersions = [];         // railwayshift 改點快照版本陣列(依 effectiveFrom 排序,含 map)
let adminVersionIdx = null;     // 管理員資料庫檢視版本索引,null = 最新版
let monthCache   = {};          // 'YYYY-MM' → { day: shift_code },每月查詢一次後快取
let calY = new Date().getFullYear();
let calM = new Date().getMonth() + 1;
let homeOffset   = 0;           // 首頁相對今天的偏移天數
let tempOverrides = {};         // localStorage: 'rr_to_<員工編號>'(個人臨時修改,每個員工編號一份)
let _parsedUpload = null;       // 上傳 Excel 解析結果暫存
let shiftFilter   = 'all';     // 工作班列表篩選
```

## 資料流

### 查詢流程
1. 使用者輸入員工編號 → 儲存至 localStorage
2. `loadMonth(y, m)` 呼叫 Supabase REST API 撈 `monthly_schedules`,存入 `monthCache['YYYY-MM']`
3. `getDayInfo(ds)` 解析日期:**tempOverrides → monthCache**,無資料回傳 `{ type: 'unknown' }`
4. `codeToInfo(code)` 把班次代號轉成 `{ type, shiftId?, note? }`

**月底首頁「明日」卡在載入中(2026-09-30 修)**:init / setEmp 只載入當月,首頁卡片跨到下個月(月底、箭頭翻頁、1 號回看前一天跨夜班、開著跨午夜)時該月從沒被抓,`getDayInfo` 回 `unknown` 永遠顯示「資料載入中」;切去月曆翻到下月會順便載入,所以回首頁又好了。現在 `renderHome()` 結尾會檢查前一天/d1/d2 所屬月份,缺哪個就 `loadMonth` 後再重畫一次。新增會顯示別的月份資料的畫面,也要自己補載入,不能假設 init 抓過

### getDayInfo 優先順序
```
tempOverrides[ds]  →(若有)直接回傳,不查 monthCache
  ↓
monthCache['YYYY-MM'][day]  →  codeToInfo(code)
  ↓
{ type: 'unknown' }  →  顯示「資料載入中...」
```

### codeToInfo 規則
| shift_code 值 | type | 說明 |
|---|---|---|
| `休`、`—`、`-` | rest | 休班 |
| `例假` | off | 例假 |
| `特休` | leave | 特休 |
| 其他非空字串 | work | shiftId = code |
| 空字串 | rest | 視為休班 |

## tempOverrides 結構

儲存在 `localStorage['rr_to_' + employeeId]`(JSON 物件),**每個員工編號各存一份**,切換員工編號時重新載入(`index.html:750-754`)。

⚠️ **只存在該台裝置的瀏覽器,不進資料庫**,所以換裝置查同一個員工編號看不到臨時修改,iCal 訂閱(`calendar` Edge Function 只讀 `monthly_schedules`)也吃不到。這是刻意的設計:railwayroster 只憑員工編號查詢、沒有身分驗證,若把修改寫進資料庫,知道員工編號的人就能改別人的班表顯示。要做跨裝置同步必須先解決身分驗證(個人 PIN 或同步碼),2026-07-29 討論後決定擱置。

```javascript
{
  'YYYY-MM-DD': {
    type: 'work' | 'rest' | 'off' | 'leave',
    shiftId: '550',           // type=work 時
    customStartTime: 'HH:MM', // 選填,覆蓋工作班預設
    customEndTime:  'HH:MM',  // 選填,覆蓋工作班預設
    note: '備註文字',          // 選填
  }
}
```

`getRealDayInfo(ds)` — 不走 tempOverrides,直接查 monthCache,供臨時修改 modal 預填使用。

### 臨時修改操作

- 觸發:首頁日卡右上角「臨時修改」按鈕
- 預填順序:`tempOverrides[ds]` → `getRealDayInfo(ds)` → 空白
- 選擇工作班下拉後,上下班時間欄位自動同步(`tempShiftChange` 函式)
- 已臨時修改的卡片右上角顯示「已臨時修改」(青藍色 `#22d3ee`)
- 清除後恢復顯示原班表資料

## 班卡顯示規則(buildDayCard)

| type | 顯示內容 |
|---|---|
| work | 工作班號 + 上下班時間 + 班卡圖片 |
| rest | 顯示「昨日跨夜工作班」+ 前一天的工作班圖片(若前天為 work) |
| off | 例假 |
| leave | 特休 |
| unknown | 「資料載入中...」 |

休班(rest)的前一天如果不是 work,則顯示空白休班卡。

## 月曆導覽規則

- `calMove(dir)`:前後翻月前先呼叫 `loadMonth`,若該月 monthCache 為空(`{}`)則取消翻頁並顯示 toast
- 點選月曆格子 → `goToDate(ds)` → 切換首頁並跳到該日(`homeOffset` 設定)
- 首頁/月曆的當前位置在切換頁籤時**保留**,只有**再次點同一頁籤**才重置

```
再次點首頁 → homeOffset = 0(回今天)
再次點月曆 → calY/calM 重置為今天所在月份
```

### 月曆今日標示

今日格子的日期數字以橘色實心圓(`--acc`)顯示,不用外框(`.cal-cell.today .cc-day`,白字 30px 圓)。

### 月曆臨時修改標示(2026-07-19 補)

有 `tempOverrides[ds]` 的格子加 `.ex` class,日期數字染青藍(`--cyan`);今天同時有臨時修改維持橘底白字(`.cal-cell.today.ex .cc-day{color:#fff}`)。圖例列有青藍點「臨時修改」。做法與 railwayshift 一致。

### 月份下拉

以**目前檢視月**為基準列「前 1～後 3 個月」(不是以真實今天為基準),目前月 `.cur` 橘色粗體;選項 `white-space:nowrap` 防兩位數月份折行。

## Apple Design 介面(2026-07-19 從 railwayshift 移植)

與 railwayshift 同一套設計語言,規範細節見 railwayshift 的 `docs/ui.md`,這裡記 railwayroster 要注意的:

- **色彩**:iOS 系統色 + `prefers-color-scheme` 深淺雙主題,全走 `:root` 變數;新增顏色兩個主題都要定義,不要寫死色碼
- **字體**:系統字體(已移除 Google Fonts CDN),數字用 `font-variant-numeric:tabular-nums`
- **底部液態玻璃 Tab Bar**(`.tabbar` + `.tab-lens` 透鏡):**手動切分頁(不走 `showPage()`)必須同步 `_pageIdx`、`_slideIn()`、`requestAnimationFrame(_moveTabLens)`**,否則透鏡停在舊位置(本專案 `goToDate` 有走 `showPage`,目前安全)
- **hover reset**:有狀態 class 的元素要用 `:not(.active)` 排除,否則 reset 蓋掉 active 色(`.nav-tab` 的寫法照抄)
- **手機 Modal = 彈簧底部面板**:新 modal 一律走 `setModal()`/`closeM()`,不要自己動 overlay 的 `open` class;管理員驗證中(`_adminAuthPending`)拖曳把手只會彈回、不會關閉
- **滑動手勢**:首頁/月曆左右滑(`_addSwipe`),有 `employeeId` 才觸發;月曆滑到未匯入月份由 `calMove` 原本的 toast+回退邏輯處理
- **`body{overflow-x:hidden}` 不可移除**:轉場 `translateX` 需要,否則桌面切頁時水平捲軸閃動
- **頂欄**:品牌＋員工膠囊(`#empChip`,點擊 confirm 後 `changeEmp()`;原首頁「目前查詢」卡片已移除,`#empDisplay` 現在在膠囊內)＋時鐘＋連線燈;**背景=不透明 `var(--bg)`,不可用毛玻璃/半透明**(iOS 26 會對狀態列區域自行取樣模糊,半透明頂欄會與系統效果不同步出現色差割裂),捲動 >8px 加 `.scrolled` 只浮現底部細分隔線
- **首頁切日期鈕 `.cal-nav-btn.glass`**:毛玻璃+光邊(同 railwayshift);月曆切月鈕維持平面,Stan 指定
- **admin 本地預覽旁路**:`_verifyToken` 在 `localhost`/`127.0.0.1` 直接放行(Edge Function CORS 白名單只允許正式網域,本地驗證必失敗);僅供看 UI,實際寫入仍被 CORS 擋。**iPhone 用區網 IP 預覽時旁路不生效**

## 上傳流程(doUpload)

1. 解析 Excel(`_parsedUpload` 暫存)→ 顯示預覽
2. 確認後執行 doUpload:
   a. **workers upsert**(`resolution=merge-duplicates`)— 注意要先用 Map 去重,同一批次內不能有重複 employee_id
   c. DELETE `monthly_schedules` 該年月
   d. INSERT 所有排班行

**重要**:PostgREST 的 `resolution=merge-duplicates` 只處理與資料庫既有行的衝突,同一批次內重複的行仍會 500 (code:21000)。必須在 client 端去重:

```javascript
const wMap = new Map();
for (const w of workers) {
  if (w.id) wMap.set(String(w.id), { employee_id: String(w.id), name: w.name });
}
const wRows = [...wMap.values()];
```

### Excel 解析踩坑(2026-09-30,115 年 9 月班表漏人)

- **每頁都重複一次日期表頭**(「司機員 / 填入月份 / 1…31」+「姓 名 / 日期序號 / 星期」)。舊版只挑「日期數字最多」的一列當表頭並從它往下讀;9 月第一頁表頭只到 30、第二頁範本多一個 31 → 選到第二頁,第一頁 15 人整批漏掉。10 月兩頁都到 31、同分取前者才沒事。現在改成從**第一個日期 1–28 對得上的列**開始讀,並跳過所有表頭列與「姓名」列(以前會被當員工寫進 `workers`:`司機員/填入月份`、`姓  名/46266` 這類)
- **員工編號以 B 欄為準**:姓名格第二行可能是備註(如 `R、PP`),舊版優先取第二行,導致三人共用假編號、班表互相覆蓋。B 欄是純數字就用 B 欄
- 驗證方式:用 node 載入同版 SheetJS 跑 `parseUploadXLSX` 的解析段,新舊版輸出逐人比對

## iCal 訂閱

- 路徑:`supabase/functions/calendar/index.ts`
- Endpoint:Supabase Edge Function `calendar`,查詢參數帶員工編號(完整網址見 `index.html` 的 `subscribeCalendar()`)
- 公開(no JWT),Apple/Google 日曆可直接訂閱
- ⚠️ **無身分驗證**:知道員工編號就能取得該員完整班表。這與網頁查詢頁的門檻一致(見「tempOverrides」段),2026-07-29 評估後決定維持現狀;要補洞需先做個人 PIN 驗證
- 涵蓋:今天前 3 個月到後 13 個月的工作日(休假不輸出)
- 工作班時間依日期讀 railwayshift 改點快照選版(過去月份用當時定義),抓不到退回 `shifts` 表備援
- 提醒:2 小時前(`TRIGGER:-PT2H`)
- 事件名稱格式:`{班次代號} 工作班`
- 跨日判斷:`endTime <= startTime`(不依賴 is_overnight)

### iCal 格式注意事項(踩過的坑)

- **VTIMEZONE 必須附帶**:只要 DTSTART/DTEND 有 `TZID=Asia/Taipei`,iCal 裡就必須有 `BEGIN:VTIMEZONE` 元件,否則 Google Calendar 伺服器拒絕解析,顯示「無法新增日曆,請檢查網址」
- **結尾 CRLF**:`lines.join('\r\n')` 後面要加 `+ '\r\n'`,最後一行才有結尾符
- **Android 訂閱 URL 的 `cid` 必須用 `webcal://`**:`https://calendar.google.com/calendar/r?cid=webcal%3A%2F%2F...`,用 `https://` 在部分 Google Calendar 版本會失敗

## 班卡圖片

- 存放:railwayshift repo `images/`(跨站讀取)
- 分版路徑:`images/{effectiveFrom}/{班號}.jpeg`,依該日期生效版本選圖;假日變班(AV/V)共用本班圖;快照未載入時退回最新版路徑 `images/{班號}.jpeg`
- 載入失敗自動隱藏(`onerror="this.style.display='none'"`)

## UI/UX 行動裝置規範(重要)

與 railwayshift 保持一致。修改 CSS 前務必遵守,否則 mobile Safari 體驗會嚴重劣化:

### 1. 表單輸入框字體 ≥ 16px
所有 `.fi, .fs, .srch` 字體**必須 ≥ 16px**。iOS Safari 對字體 < 16px 的 input 會自動放大頁面。

### 2. 觸控目標 ≥ 36-40px
按鈕類元素需要 `min-height`:`.nav-tab`、`.btn`、`.btn-sm` ≥ 40px;`.filter-btn` ≥ 36px。

### 3. 鍵盤焦點外框(`:focus-visible`)
全域 `:focus-visible` 規則只在鍵盤導航時顯示橘色外框,不影響滑鼠/觸控 — **不要用 `:focus` 設外框**(會被觸控觸發殘留)。

### 4. 觸控裝置 `:hover` 殘留(最易踩雷)

mobile Safari 點完按鈕後 `:hover` 狀態會「卡住」。修法:CSS 末尾的 `@media (hover: none)` 區塊把所有 `:hover` 規則 reset 到「未 hover」狀態。

**🚨 必讀規則**:
- reset 區塊**必須放在所有 `:hover` 規則之後**(CSS「後者勝出」原則),否則被原本的 `:hover` 規則覆蓋
- **新增任何 `:hover` 規則時**,必須同時在 reset 區塊內加對應的 reset 行(reset 為該元素的「未 hover」狀態值)

### 5. 純圖示按鈕需加 `aria-label`
例:`<button aria-label="上一個月">‹</button>`、`<button aria-label="刪除班次 ${s.name}">🗑</button>`。否則螢幕閱讀器會念出無意義字元。

## 資安架構(重要)

### 管理員模式
- **網址**:`?admin=1`(舊的 `?admin=651692` 已廢棄,無效)
- 頁面載入時立即呼叫 `_initAdminAuth()`,透過後端驗證密碼後才套用 `admin-mode` class
- 密碼存在 `localStorage['rr_write_token']`;驗證失敗或 key 不存在則跳出密碼框(不可關閉)

### 寫入保護
- `shifts`、`workers`、`monthly_schedules` 的 RLS:anon 只能 SELECT,**不能寫入**
- 讀取 policy 每張表**只留一條 `public read`**(涵蓋 anon + authenticated)。2026-07-09 已刪除重複的 `ms_select`、`workers_select`(效能考量,前後實測讀取行為不變)。之後加 policy 前先查 `pg_policies`,避免再出現同 role 同 action 的重複 policy
- 所有寫入走 Edge Function `admin-write`(`adminFetch(action, payload)`),帶 `X-Write-Token` header
- Supabase Secret:`WRITE_SECRET`(本專案專用,**與其他專案各自獨立,不共用**;2026-07-29 分離,原本與 railwayshift 同一組)
- **改密碼一律走 Supabase Dashboard 的 Functions → Secrets 網頁介面**,不要用 `supabase secrets set` CLI(密碼會留在終端機歷史與對話紀錄裡)。改完必須跑 `./deploy.sh` 重新部署,Edge Function 才讀得到新值
- 支援的 action:`verify`、`upsert-workers`、`delete-schedules`、`insert-schedules`、`update-shift`、`delete-shift`、`delete-all-shifts`、`upsert-shifts`

### XSS 防護
- `escapeHtml()` 定義在 CONFIG 區塊下方(STATE 上方)
- **buildDayCard 和 renderShifts 中,所有來自 Supabase 的文字欄位都必須套用 `escapeHtml()`**

### 部署 Edge Function
```bash
cd "/Users/stan/Claude Code/railwayroster"
supabase functions deploy admin-write --project-ref pgvrnhzbxgwcqbzeanai
supabase functions deploy calendar --project-ref pgvrnhzbxgwcqbzeanai --no-verify-jwt
```

⚠️ **verify_jwt 陷阱**(stock-tracker 曾因此連續失敗 6 週):`calendar` 必須 `verify_jwt = false`(行事曆訂閱端不帶 JWT)。CLI 部署要帶 `--no-verify-jwt`;用 Supabase MCP `deploy_edge_function` 部署時**預設是 true**,必須明確傳 `verify_jwt: false`,否則會被靜默改回 true、訂閱直接壞掉。

### 其他資料庫記錄
- `rls_auto_enable()`(建表時自動開 RLS 的 event trigger)已於 2026-07-09 收回 anon/authenticated/public 的 EXECUTE 權限(消除 advisor 警告,不影響其運作)

## 區網預覽時管理模式顯示「密碼錯誤」(2026-07-26)

`_verifyToken()`(`index.html`)會打 `admin-write` 的 `{action:'verify'}` 驗證密碼,但 Edge Function
的 CORS 白名單只有 `https://barett07.github.io`。用手機連區網 IP 預覽時 fetch 被擋 → 例外被
`catch` 吞掉 → 回傳 false → 顯示**「密碼錯誤，請重試」**,但密碼其實是對的。

`isPreviewHost()` 一度放行 localhost、`.local` 與三段私有 IP(`10/8`、`192.168/16`、`172.16/12`),
**同日稍晚收回成只認 `localhost` / `127.0.0.1`**——改用 iOS 模擬器測試後,模擬器開的是
`http://localhost:<port>/`,私有網段那幾段永遠不會執行,留著只是放著一段會放寬驗證的死碼。

要恢復手機區網預覽時,把私有網段加回 `isPreviewHost()`:
```js
|| h.endsWith('.local') || /^10\./.test(h) || /^192\.168\./.test(h)
|| /^172\.(1[6-9]|2\d|3[01])\./.test(h)
```

正式網域 `barett07.github.io` 任何版本都不符合,線上不會觸發;旁路只放行 UI,
實際寫入仍被 CORS 擋。**不要放寬 `admin-write` 的 CORS 白名單**來解這個問題。

同一套 `isPreviewHost()` 也用在 railwayshift 與 familycal,三者要一起改。
