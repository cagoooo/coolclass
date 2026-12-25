# Changelog · 教室小幫手

> 所有重大變更會記錄在這個檔案。
> 格式參考 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)，
> 版本號採 [語意化版本（Semantic Versioning）](https://semver.org/lang/zh-TW/) 的精神。
> 永久線上版：<https://cagoooo.github.io/coolclass/>

---

## [4.11.0] · 2026-12-25 · 介面 UI／UX 全面打磨（浮動停靠列、首頁工具搜尋、手機破版修復與觸控放大）

### Added
- 首頁（`index.html`）新增「🔍 快速找工具」即時搜尋框與 6 組分類篩選膠囊（晨間基礎／課堂控場／班級學生／老師日常／教學與設定），不必再滑 12 個手機螢幕找工具。

### Fixed
- 右側浮動按鈕（`nav.js`、`crayon.css`）由四層垂直堆疊改為貼底單排停靠（手機改為 44px 緊湊圓鈕，並在導航面板頁尾加上「💬 回報問題」入口），徹底解決遮住計時器、情緒卡、積點榜與首頁卡片的問題。
- 修正學期評語生成頁（`evaluation.html`）座號選單切字與手機版「資料：⚠ 不足」爆出卡片外框的問題。
- 修正情緒打卡牆（`emotion.html`）手機版 5 欄情緒按鈕橫向溢出 4px（394px > 390px）的問題。
- 移除首頁重複出現的「QR Code 工具」卡片，並於尚未設定名單時自動隱藏頂部重複的「設定班級名單」按鈕及干擾文字的裝飾波浪線。

### Changed
- 放大高頻操作觸控區：班級積點榜加減分（`points.html`）、跑馬燈刪除與倒數快捷（`marquee.html`）、隨機抽號與評語模式膠囊（`picker.html`、`evaluation.html`）及首頁收藏星星（`index.html`）。
- 備份與還原頁（`backup.html`）深紫摘要卡內「尚無資料」工具清單改為高對比可收合 `<details>`，讓「匯出備份」按鈕一開頁即可看見。

## [4.10.0] · 2026-12-25 · 行動備份一鍵分享、評語去識別 AI 提示詞、儀表板錯誤排行

### Added
- 備份與還原頁（`backup.html`）新增「📤 傳給自己（LINE／雲端）」按鈕，手機與平板可直接透過系統分享把 JSON 備份檔送到 LINE Keep 或雲端硬碟，不支援分享的桌機則自動改下載並提示；班級名單頁（`roster.html`）同步加入順手備份入口與首次存檔提醒。
- 學期評語生成頁（`evaluation.html`）新增單人與全班「🤖 複製 AI 潤稿提示詞」，自動把該生累積的情緒、出勤、積點、行為、閱讀紀錄整理成去識別化提示詞（隱藏真實姓名改以座號代稱），方便直接貼給 Gemini／ChatGPT 潤飾。
- 使用儀表板（`dashboard.html`）與後端 `coolclassStats` 新增「🔥 前端錯誤排行」彙整卡片，改以獨立查詢讀取錯誤事件不再被工具開啟事件擠出，清楚呈現近 7 天、近 30 天、累計次數與影響裝置數。

### Changed
- 更新 `PROGRESS.md` 至 v4.10.0（同步 32 工具完成進度與後續路線圖）。
- 升級雲端函式相依套件 `firebase-functions` 至 `^7.4.1` 並修補 `npm audit` 相依套件漏洞。

## [4.9.0] · 2026-12-25 · 爬蟲過濾、32 工具分享圖與圖示、WebView 引導、每日全天戰報與錯誤節流

### Added
- 補齊 PNG 圖示 `apple-touch-icon.png`（180×180）、`icon-192.png`、`icon-512.png`，並同步寫入全站 `<link rel="apple-touch-icon">`、`manifest.json` 與 `sw.js` 離線快取，改善 iPhone 加入主畫面圖示。
- 內建瀏覽器引導（`inapp-escape.js`）新增 Android WebView（`; wv)`）偵測與「📋 複製網址」按鈕，方便 iPhone Meta／Threads 或無法自動跳轉的環境改用 Safari／Chrome。
- 後端 `js_error` 即時通知加上每種錯誤每天第 1 次、之後每滿 10 次通知（一天最多 8 種）的頻率保護，資料仍完整留底不遺漏。

### Changed
- 前後端（`line-notify.js`、`functions/index.js`）全面過濾爬蟲與自動化程式（`HeadlessChrome`、`ExaSearchBot`、`navigator.webdriver` 等），儀表板與戰報亦自動排除歷史爬蟲裝置。
- 重新產製 32 個免費小工具版本的 `og-image.png`，全站 41 頁同步更新社群分享描述與 `?v=` 快取雜湊。
- 每日戰報排程改為每天早上 07:30 彙整「昨天全天」使用狀況（含 transaction 去重防重複發送，無人使用時也送出正常運作心跳）。

## [4.8.2] · 2026-12-01 · 增加常駐問題回報入口

### Changed
- （後端，2026-12-25 補上）Google Chat 通知（前端錯誤、老師回饋、每日戰報、每週週報與儀表板手動預覽）改走小工具專屬聊天室機密 `SMALL_TOOLS_CHAT_WEBHOOK_URL`，避免被共用聊天室淹沒，且不影響同專案其他應用；另於發送紀錄留下 `spaces/<空間>/messages/...` 方便核對空間，並在管理 API 補上不寫入資料庫的 `testChat` 連線測試動作。

### Added
- 在首頁及工具頁增加「💬 回報問題」浮動按鈕，直接開啟教師回饋表。

## [4.8.1] · 2026-12-01 · 修正 Meta iPhone 內建瀏覽器偵測與錯誤誤報

### Fixed
- （後端，12/01 晚間補上）`notifyLine` 也略過 Meta iPhone 內建瀏覽器的 `window.webkit.messageHandlers` 橋接錯誤，還在跑舊版快取的手機送來時不再記進資料庫、不發通知，也不會算進每日戰報的「前端錯誤」。前端版本號不變，不會跳更新通知。
- 偵測 Meta 新版 iPhone 內建瀏覽器的 `Barcelona`／`IABMV` 使用者代理標記，顯示「請改用瀏覽器開啟」引導。
- 忽略 Meta 內建瀏覽器注入的 `window.webkit.messageHandlers` 橋接錯誤，避免把外部瀏覽器程式誤報成本站故障。

## [4.8.0] · 2026-11-24 · 依後台數據改良：LINE 自動跳瀏覽器、名單引導、快速入口

> 依據：11/23～11/24 共 58 台裝置的後台統計。Android 25 台中 24 台在 App 內建瀏覽器（多半是 LINE）；57 台只有 4 台填了班級名稱；19 台只看首頁就離開。

### Added
- `inapp-escape.js`（全站 41 頁的 `<head>` 最前面）：從 LINE 打開時自動加 `openExternalBrowser=1` 改用手機預設瀏覽器；臉書／IG 等在 Android 先畫引導再用 `intent://` 叫出 Chrome（每分頁只試一次、`iabEscape=1` 防迴圈）；iPhone 只顯示引導；引導可按「先留在這裡」關閉
- 已在 LINE 裡存了班級資料的老師不直接跳走，改顯示「搬到瀏覽器」：資料複製到剪貼簿後開到瀏覽器的備份頁 `#move`，按「貼上搬家資料」完成；讀不到剪貼簿時改用手動貼上框
- 首頁「🔥 老師最常用」6 個快速按鈕（依熱門排行），手機可左右滑
- 統計多送三個旗標（App 內建瀏覽器種類、完成引導、設定名單），裝置資訊保留完整 300 字；儀表板新增「使用漏斗」

### Changed
- 首頁提示：還沒設定班級名單時，優先顯示「第一步：設定班級名單」，並保留「從備份還原」
- 首次引導：工具數改為 32、分類加「教學好幫手」；最後一步在還沒設定名單時多一顆「先設定班級名單」

## [4.7.0] · 2026-11-24 · 更新通知改版

### Changed
- 「有新版本」通知從擠成一條的膠囊改成卡片：電腦版置中卡片、手機版從底部滑出的面板，按鈕加大到 46px、避開 iPhone 底部橫條
- 通知會顯示「這次更新了什麼」（讀 version.json 的 notes）與好讀的版本時間，並註明資料不會受影響
- 按「稍後」後同一版本 30 分鐘內不再跳出（以前每 3 分鐘又跳一次）
- 備份提醒改用同款卡片；已經在備份頁時不提醒；更新通知出現時先收起備份提醒，兩張卡不會疊在一起

## [4.6.0] · 2026-11-23 · 保護老師的班級資料＋每日戰報

### Fixed
- **備份漏掉 20 多種工具的資料**：以前只備份固定 13 種（名單、情緒、出勤…），座位表、課表、行為觀察、親師溝通、班費、閱讀紀錄、學習單、作品牆圖片等都沒進備份檔。現在備份本機所有 `akai_` 資料（排除裝置代號等本機設定），作品牆圖片也一起帶走；還原時同樣全部還原
- **「升級到 IndexedDB」會讓工具讀不到資料**：舊按鈕把大資料搬進瀏覽器資料庫並刪掉原本那份，但各工具都直接讀 localStorage。現在任何頁面載入時都會自動把資料搬回來，升級按鈕也已移除

### Added
- 首頁「資料安全」提示：顯示上次備份是幾天前；沒有資料時提示「換了新電腦？從備份還原」
- 自動請瀏覽器保留這個網站的資料（Firefox 除外，備份頁有手動按鈕）
- 每日戰報 `coolclassDailyDigest`：每天 21:00 發一則 Google Chat 彙整（活躍裝置、新加入、熱門工具、備份、回饋與錯誤），當天沒人使用就不發
- 儀表板新增「資料備份情況」、裝置表「備份」欄、今日戰報預覽按鈕

### Changed
- 「新使用者首次完成引導」「備份」不再每次即時發 Chat，改併入每日戰報；回饋與前端錯誤仍即時通知
- 備份提醒由 30 天縮短為 14 天，關閉後 7 天再提醒
- 舊版備份檔還原時會提醒「舊版可能缺少部分工具資料」

## [4.5.0] · 2026-11-23 · 使用儀表板＋每週週報

### Added
- 新增管理用 `dashboard.html`：今天／近 7 天／近 30 天活躍裝置、30 天每日長條圖、熱門工具排行、完整回饋、最近活躍裝置、前端錯誤（要輸入管理金鑰，金鑰只存在本機 `.env`）
- 新增後端 `coolclassStats`：驗證管理金鑰（只比對 SHA-256 雜湊、錯誤嘗試限流）後回傳統計
- 每週一早上 8 點後的第一個事件自動發上週週報到 Google Chat（不用排程器、一週只發一次），儀表板可手動發預覽

### Changed
- 回饋頁標籤「不收集個資」改為「Email 可不填」（填了 Email 會存進後台）

## [4.4.0] · 2026-11-23 · 後端紀錄補齊

### Added
- 後端 `notifyLine` 每個事件都寫進 Firestore（`(default)` 資料庫，集合一律 `coolclass_` 前綴）：
  - `coolclass_events`：每一筆事件
  - `coolclass_feedback`：回饋表單完整內容（含「其他想說的話」「是否推薦」與 Email）
  - `coolclass_devices`：每台裝置第一次／最後一次出現、用過哪些工具
  - `coolclass_daily`：每天（台北時間）的事件數、工具開啟數、活躍裝置、新裝置數
- 前端匿名裝置代號 `akai_device_id_v1`（隨機字串，不含個資），用來分辨新老師與同一人換頁
- 工具使用統計 `tool_open`：每個工具頁每天只記一次，只存資料庫、不發通知
- 送失敗（斷線、伺服器忙）自動暫存到 `akai_notify_queue_v1`，下次開頁或恢復連線時補送

### Changed
- 限流改成兩層：寫資料庫每分鐘 300 則、發 Google Chat 每分鐘 10 則；研習時大量老師同時打開不會再漏記
- 回饋卡片補上「是否推薦」「其他想說的話」，身分改顯示中文
- 回饋頁送出後依實際結果顯示「已送達」或「已暫存稍後補送」

## [4.3.2] · 2026-11-17 · 修正離線快取誤刪

### Fixed
- 修正離線快取只清除自己的舊快取，不再誤刪同網域其他工具的快取（sw.js 與 sw-update.js 只清除 `akai-classroom-` 開頭的快取）

## [4.3.1] · 2026-11-17 · 升版更新離線快取

### Changed
- 頁尾署名改連阿凱老師教育科技創新專區（升版讓離線快取更新）

## [4.3.0] · 2026-05-22 · LINE 通知正式啟用 ✅

### Deployed
- ✅ **Cloud Function `notifyLine` 已部署**：`teachers-ai-assistant-g4iph` / asia-east1
- ✅ **Cloud Function `notifyLineHealth` 已部署**：健康檢查 endpoint
- ✅ **Secrets 已設定**：`COOLCLASS_LINE_CHANNEL_ACCESS_TOKEN` + `COOLCLASS_LINE_ADMIN_USER_ID`（用 Node.js 寫檔避開 Windows CRLF 雷）
- ✅ **Pre-deploy self-test 通過**：直接打 LINE Push API 200 OK
- ✅ **End-to-end 測試通過**：透過 Cloud Function 推 feedback_submitted Flex Card 收到 ✓
- ✅ **`line-notify.js` ENDPOINT 已更新**：指向實際部署的 URL

### 部署細節
| 項目 | 值 |
|---|---|
| Firebase 專案 | `teachers-ai-assistant-g4iph` |
| Region | asia-east1（台灣） |
| Runtime | Node.js 20 |
| Endpoint | `https://asia-east1-teachers-ai-assistant-g4iph.cloudfunctions.net/notifyLine` |
| Health | `https://asia-east1-teachers-ai-assistant-g4iph.cloudfunctions.net/notifyLineHealth` |
| maxInstances | 5（控成本） |
| Rate limit | 60 秒 10 條 |

### 預期通知情境（已驗證）
- 🆕 使用者填寫 feedback.html → LINE 收藏卡 ✓
- ✅ 使用者完成 backup.html 匯出 → LINE 收綠卡
- 🎉 使用者首次完成 onboarding → LINE 收藍卡
- ❌ 前端發生 JS 錯誤 → LINE 收紅卡

---

## [4.2.0] · 2026-05-22 · LINE 通知整合（前端 + 後端 + 4 觸發點）

### Added — 後端
- 🆕 **`functions/index.js`**：Cloud Function `notifyLine` (asia-east1)，接 POST 推 LINE Flex Card
- 🎨 **5 個事件對應的 Flex Card 模板**：`feedback_submitted`（藍）/ `backup_exported`（綠）/ `first_install`（藍）/ `js_error`（紅）/ `tool_first_use`（藍）
- 🛡 **三層防護**：CORS + maxInstances:5 + rate limit（60 秒最多 10 條）
- 🔐 **Fail-open**：secrets 未設時不擋部署（避免 deploy 失敗）
- 🔁 **Flex fail-safe**：Flex 失敗自動 fallback 純文字（雷 #9）

### Added — 前端
- 🆕 **`line-notify.js`**：全域 `AkaiNotifyLine(event, payload)` API
- 🔇 **預設靜默失敗**：永不影響使用者操作
- ⏱ **同事件 60 秒去重**：避免重複觸發洗版
- ⚙️ **可關閉**：`localStorage.setItem('akai_line_off', '1')` 單裝置關閉；空 endpoint 全站關閉
- 🐛 **window.error / unhandledrejection 全域監聽**：自動回報 JS 錯誤
- 🎉 **first_install 偵測**：onboarded_v1 從 '' → '1' 時自動推一次

### Added — 4 個觸發點接線
- `feedback.html` 送出時 → `feedback_submitted`（含星級/身分/常用/卡關/期望/Email）
- `backup.html` exportAll 成功時 → `backup_exported`（含班級/資料大小/工具數）
- `onboarding.js` 首次完成時 → `first_install`（含班級/裝置/頁面）
- 全頁 window 錯誤 → `js_error`（含訊息/檔案/位置）

### Added — 文件
- 🆕 **`SETUP_LINE.md`** 完整部署手冊（給阿凱老師親自跑的 5 步驟）
- 🆕 **`firebase.json`** + `functions/package.json` + `functions/.gitignore`

### Changed
- 📦 `sw.js` CORE_ASSETS 加入 `line-notify.js`
- 📝 30+ HTML 全部注入 `<script src="line-notify.js" defer>`

### 部署狀態
- ✅ 前端程式碼已就緒（Endpoint 預設指向 smes-e1dc3 既有 Firebase 專案）
- ⏳ 後端 Cloud Function 待阿凱老師親自跑 5 步驟（OAuth 不能由 Claude 代執行）→ 看 [SETUP_LINE.md](SETUP_LINE.md)
- 🎯 部署完成後：使用者填回饋表 / 備份 / 首次安裝 / 發生錯誤時，LINE 自動收 Flex Card 通知

---

## [4.1.0] · 2026-05-22 · 推廣完整版（D+F+G 四項齊發）

### Added
- 💬 **D2 教師回饋表 `feedback.html`**：6 段問卷（身分/星級/常用工具/卡關/期望/推薦意願 + Email），「📋 複製到剪貼簿」「📧 用 Email 寄出」「📋 預留 Google Form 連結」三種收集方式。
- 📘 **D1 教師示範頁 `tutorial.html`**：32 工具一張卡，包含「使用情境一段話 + 3 步驟上手 + 立刻試試 CTA」。8 個分類 chip（晨間/上課/班務/親師/投影/活動/報表） + 即時搜尋（200ms debounce）。
- ✍️ **F3 學期評語生成 `evaluation.html`**：分析 5 個工具的學生資料（情緒/出勤/積點/行為觀察/閱讀紀錄）自動產出 5 種文風（溫暖鼓勵/客觀描述/成長導向/積極進取/制式正式）+ 3 種字數（短 50/中 80/長 120）的個性化評語草稿。可單獨生成 / 全班批次 / CSV 匯出。
- 🌐 **G3 SEO 優化**：新增 `sitemap.xml`（40 個 URL）+ `robots.txt`。30 個 HTML 全部補 `<meta name="description">`。`manifest.json` description 更新為 32 工具版。

### Changed
- 📦 `sw.js` CORE_ASSETS 加入 5 個新檔
- 🧭 `nav.js`「設定與輔助」加入 3 個新項目
- 🏠 `index.html` 新增 G 區「v4.1 推廣與進階輔助」三卡

---

## [4.0.0] · 2026-05-22 · 新工具六件套（C 階段，總數達 32 工具）🎉

### Added — 6 個新工具

| # | 工具 | 檔案 | 一句話介紹 |
|---|---|---|---|
| 27 | 📖 **閱讀紀錄表** | `reading.html` | 每位學生獨立紀錄書名/作者/心得字數/評語、月度排行、學期閱讀獎狀 A4 列印 |
| 28 | 📝 **學習單產生器** | `worksheet.html` | 4 種題型（選擇/填空/簡答/連連看）拖曳排版 + 即時預覽 + 含/不含答案雙版列印 |
| 29 | 🏃 **體適能成績登錄** | `fitness.html` | 5 項成績（仰臥起坐/坐姿體前彎/立定跳遠/心肺/身高體重）自動算 PR + 金銀銅 + CSV |
| 30 | 🎵 **節拍器 + 律動計時** | `metronome.html` | BPM 30-220、2/3/4/6 拍號、視覺+聲音+振動、暖身範本、語音「換動作」提示 |
| 31 | 🌱 **環保 / 蔬食日打卡** | `eco.html` | 自帶餐具 / 蔬食 / 不剩飯三項打卡 + 月度排行 + 三項全勤學生統計 |
| 32 | 🎤 **課堂錄音轉文字** | `dictation.html` | Web Speech API 即時辨識中文、自動分段時間戳、匯出 Markdown / TXT |

### Changed
- 📦 `sw.js` CORE_ASSETS 加入 6 個新 HTML
- 🧭 `nav.js` 工具導航：「課堂控場」+ 3、「教室生態」+ 3，總數 26 → 32
- 🏠 `index.html` 首頁加新區塊「v4.0 新工具六件套」分兩排顯示

---

## [3.9.0] · 2026-05-22 · 防呆穩定包（B 階段 4 項）

### Added
- 💪 **B1 IndexedDB 升級**：新增 `akai-store.js` 統一儲存層；提供 `AkaiStore.get/set/migrateAll/getUsage` API。大資料（情緒/出勤/行為觀察/親師溝通等 10 個 keys）可一鍵搬到 IndexedDB，**解 localStorage 5MB 死線**。寫入 localStorage 遇 QuotaExceededError 自動 fallback 到 IndexedDB。被動式 quota guard：localStorage 用量 ≥ 80% 自動跳粉紅 banner 引導升級。
- 🔄 **B2 還原版本相容檢查**：備份 JSON 加 `_meta.schemaVersion` + `appVersion`。還原時：(1) 顯示備份距今天數；(2) 比對 schema 版本差異提示；(3) 預覽每個 key 預估筆數；(4) 自動把 BIG_KEYS 還原到對應儲存（IndexedDB or localStorage）。
- 👥 **B3 缺資料情境引導**：新增 `empty-state.js` 全頁注入；偵測 14 個依賴 roster 的工具，若名單為空 → 頁面頂部插入提示 banner「3 步驟設定名單」。對 birthday/contact/student 三個重視姓名的工具，名單只有號碼沒姓名時也會提示。每 session 同工具只提示一次。
- 🩺 **B4 資料健康檢查**：backup.html 新增「🩺 開始檢查」按鈕。自動掃描：(1) 班級名單一致性；(2) 情緒記錄/積點榜/行為觀察是否有超出名單範圍的「孤兒」學生號；(3) 上次備份距今天數；(4) 儲存空間使用率。分「✅ 正常 / ⚠️ 需注意」兩欄顯示。

### Changed
- 📦 `sw.js` CORE_ASSETS 加入 `akai-store.js` + `empty-state.js`
- 📝 30 個 HTML 全部注入新兩個 script
- 📋 `backup.html` 新增 2 個區塊（升級到 IndexedDB / 資料健康檢查）
- 📤 匯出改用 `buildBackupAsync()` 同時包含 localStorage + IndexedDB 資料

---

## [3.8.0] · 2026-05-22 · 體驗微調包（A 階段 5 項）

### Added
- 📖 **A1 Onboarding 升級到 v3.7 版本**：5 卡 → 6 卡，新增第 3 卡「6 大組 26 工具分類速覽」+ 第 6 卡「右下角三顆按鈕介紹」（🧭 + ⬆ + 🎨），第 1 卡更新提到 26 工具總數。
- ⭐ **A2 首頁「我的常用工具」置頂**：每張工具卡右上角加 ☆ 收藏按鈕（點變 ⭐），首頁開頭多一個亮黃色「⭐ 我的常用」區塊顯示已收藏的（最多 8 個）。Hover 卡片有 ✕ 快速移除。
- 🔊 **A3 跑馬燈訊息語音播報**：marquee.html 設定區新增「🔊 語音 + 語速」控制；開啟後自動依序朗讀勾選的訊息（含「自動讀今日重點」產生的），中間停 1.5 秒。自動過濾 emoji 讓朗讀自然。
- ⌨️ **A4 鍵盤快捷鍵總覽頁**：寫 `shortcuts.js` 全頁注入，按 `?` 鍵彈 modal 列出「本頁專屬 + 全域通用」快捷鍵。按 `/` 自動聚焦工具導航搜尋框。
- 🎨 **A5 主題色再加 3 組**：tweaks 主色從 5 種變 8 種，新增 🎄 聖誕（深紅+綠+金）、🧧 春節（紅+金+黃）、🌳 環保（自然綠+棕）。

### Changed
- 📦 `sw.js` CORE_ASSETS 加入 `shortcuts.js`
- 📝 30 個 HTML 全部注入 `<script src="shortcuts.js" defer></script>`
- 🎨 `crayon.css` 新增 3 個 `[data-accent]` 主題色 CSS

---

## [3.7.0] · 2026-05-21 · 全頁導航 FAB

### Added
- 🧭 **工具導航 FAB**：所有 30 個頁面右下角新增「🧭 工具導航」浮動按鈕，點開展示 26 工具分類面板（含搜尋框）。一鍵跳到任何工具，**不用回首頁再點**。
- ⬆ **回到頂部 FAB**：捲動超過 300px 時右下角浮現「⬆ 回頂部」按鈕，點一下平滑滾回頁首。
- 🆕 **`nav.js`** 通用模組：與 `tweaks.js` / `sw-update.js` 同款一鍵注入；含 ESC 關閉、點外圍關閉、列印自動隱藏、手機 RWD 縮小尺寸、目前頁自動標記「目前」chip。

### Changed
- 📝 30 個 HTML 全部注入 `<script src="nav.js" defer></script>`
- 📦 `sw.js` CORE_ASSETS 加入 `nav.js`

---

## [3.6.0] · 2026-05-21 · 推廣升級包

### Added
- 🆕 **跑馬燈「自動讀今日重點」一鍵按鈕**：自動讀取今日能量卡引言、生日壽星、情緒打卡統計、未完成待辦、本月行為觀察、積點榜冠軍，產生 3〜7 則跑馬燈訊息。深度整合 6 個工具的資料。
- 🆕 **30 天備份提醒**：sw-update.js 內建被動偵測，若 30 天未備份且確有資料，右下角會跳粉紅提醒 banner。可設「14 天先別煩我」。`backup.html` 匯出 / 複製成功後自動標記時間戳。
- 🆕 **CHANGELOG.md**（本檔案）：完整版本歷史紀錄。
- 🆕 **README 重寫**：26 工具完整列表、嵌入截圖、新功能說明。

### Changed
- 📝 `backup.html` 匯出與複製到剪貼簿後自動呼叫 `window.AkaiMarkBackup()` 更新最後備份時間。

---

## [3.5.0] · 2026-05-21 · Phase J 老師日常 9 工具

### Added — 9 個全新工具，總數達 **26**

| 工具 | 檔案 | 一句話介紹 |
|---|---|---|
| 🪑 **座位表** | `seating.html` | 拖曳排座位、列印 A4、可儲存多套 |
| 📅 **課表** | `schedule.html` | 一週課表、列印給家長 |
| 🎂 **生日榜** | `birthday.html` | 月曆顯示壽星、可一鍵推到跑馬燈 |
| 🍱 **午餐點餐** | `lunch.html` | 主餐選單統計 + 不吃豬牛海鮮過敏標記 |
| 📞 **親師溝通記錄** | `contact.html` | 通聯時間、主題、家長意見、處理結果 |
| 🎯 **行為觀察記錄** | `behavior.html` | 正向 / 提醒紀錄、月度統計、可給家長簽 |
| 📋 **代課老師交接單** | `substitute.html` | 一日交接：課表 / 提醒 / 重點學生 |
| 🎒 **戶外教學助手** | `field-trip.html` | 點名清單 + 緊急聯絡 + 集合提醒 |
| 📚 **教案備忘** | `lesson.html` | 教學流程 / 教具 / 評量、可複製到 Word |

---

## [3.4.0] · 2026-05 · Phase I 教室生態 3 工具

### Added
- 🎲 **`lottery.html` 萬用抽籤箱**：任意名單抽籤，公平模式、抽完不重複。
- 📜 **`rules.html` 班級公約展示**：大字幕展示、可投影、可印 A3。
- 🖼️ **`gallery.html` 學生作品牆**：IndexedDB 存圖避免 localStorage 大小限制，網格瀏覽。

---

## [3.3.0] · 2026-05 · 學生視角工具

### Added
- 🧒 **`emotion-kiosk.html` 學生 kiosk 打卡**：班上學生自己點打卡，老師端同步看到。
- 📱 **`qr.html` QR Code 工具**：產生連結 QR Code（用 api.qrserver.com）。
- 🎓 **`student.html` 學生個人成長報告**：單一學生跨工具資料聚合。
- 💰 **`finance.html` 班費記帳**：收支記錄、月結。
- 🔊 **抽號語音播報**（picker.html）：抽中後唸出號碼或姓名。
- 🔗 **G1 整合**：缺席學生在情緒打卡頁顯示「請假 / 缺席」狀態。
- 🔗 **G2 整合**：picker 抽中後可一鍵 +1 積點到 points.html。

---

## [3.2.0] · 2026-04 · RWD 全面響應式

### Changed
- 📱 **A1〜A8 全部 17 個工具完成 RWD 適配**：手機 / 平板 / 桌機 / 觸控大屏皆可用。
- 🎨 **能量卡 4 項 UX 改良**（B1-B4）：複製引言、長句自動縮字、抽卡歷史 ←→、收藏粒子動畫。

### Fixed
- 🐛 **抽卡仍卡在卡背的 root cause**：Chrome 對特定元素組合的 rotateY 渲染失效。改用 `@keyframes opacity` 淡入淡出取代 3D 翻轉，穩定可靠。
- 🐛 **抽卡點了沒反應**：transition 失效偵測 + 改寫。

---

## [3.1.x] · 2026-04 · Crayon Pop 修補 + 推廣準備

### Added
- 📦 **`backup.html`** 一鍵全資料備份 / 還原（v3.1）
- 📊 **`report.html`** 每月班級報告
- 🏆 **`points.html`** 班級積點榜
- 🔔 **`bell.html`** 上下課鈴聲（多時段、可關閉）
- 📷 **`og-image.png`** 社群分享預覽圖（透過 Claude Preview + canvas 自動產生）
- 📝 **README 截圖陣列 + Demo gallery**
- 📢 **`SHARE.md`** 教師社群分享文範本（LINE / Facebook / 晨會口頭三版）
- ⏱️ **計時器多計時器並行**（最多 4 個）
- 💾 **能量卡下載成圖**（canvas.toDataURL）
- 📈 **`emotion-history.html`** 情緒打卡歷史趨勢頁

---

## [3.0.0] · 2026-04 · Crayon Pop 設計大改版

### Changed
- 🎨 **採用 Crayon Pop 設計系統**：深紫墨色（#2a1f4a）+ 暖奶油底（#fff8e8）+ 飽和原色 + 粗黑邊 + 偏移實心投影。
- 🎨 **`crayon.css`** 1100+ 行設計系統，**所有工具統一視覺語言**。
- 🛠 **`tweaks.js`** 視覺微調面板：5 種主色、深色模式、扁平模式、字級調整。
- 📖 **`onboarding.js`** 首次使用 5 卡引導。
- 🖼️ **`icon.svg`** 笑臉彩虹 App icon。
- 🏫 **移除阿凱老師個人色彩**（除 footer 署名），改為通用工具，所有老師都能用。

### Fixed
- 🐛 Onboarding skip 按鈕與 5 顆進度圓點重疊 → 加 `padding-right: 76px`。

---

## [2.0.0] · 2026-03 · PWA + 自動更新

### Added
- 📲 **PWA 可裝成 App**：manifest.json + sw.js + icon。Chrome / Edge / iOS Safari / Android Chrome 都能裝。
- 🎯 **`picker.html` 隨機抽號**：大字幕轉盤、抽中音效、公平模式。
- ⏱️ **`timer.html` 教室計時器**：8 預設、最後 30 秒警示、結束鈴聲。
- 👥 **`grouper.html` 隨機分組**：洗牌、自動選組長 👑、10 色配對、A4 名牌列印。
- 🏠 **`index.html` 首頁儀表板**：所有工具入口。
- 🔔 **自動更新通知系統**：
  - `sw.js` BUILD_VERSION 占位 + postMessage SW_ACTIVATED
  - `sw-update.js` 雙線偵測（SW lifecycle + version.json 3 分鐘輪詢）+ 粉紅 banner
  - `version.json` + `bump-version.sh` 每次部署自動升版
  - 老師按「立刻更新」自動清快取 + reload
- 👥 **`roster.js` + `roster.html` 共用班級名單模組**：所有工具共用一份名單。
- 📅 **每日今日能量卡**：每天固定一張作為「今日心錨」。
- 🕐 **跑馬燈時鐘 + 倒數**：投影時可顯示。

### Changed
- 🌐 所有 HTML `<title>` 改通用、移除學校資訊（推廣到其他老師）。
- 📝 `marquee.html` 預設訊息改通用。
- 🌈 `cards.html` 類別名改通用。

---

## [1.0.0] · 2026-03 · 初版 5 工具

### Added — 第一批 5 工具
- 😊 **`emotion.html` 情緒打卡牆**：1-N 號學生 × 5 種情緒，三步驟貼牆。
- 📝 **`todo.html` 班級 To-Do List**：紅 / 黃 / 綠三欄拖曳、自動存檔、JSON 匯出。
- 🌈 **`cards.html` 彩虹能量卡**：103 句阿德勒風小語、可收藏到能量牆。
- 📋 **`attendance.html` 學生出勤記錄表**：自動扣週末、4 種狀態、PDF + CSV 雙匯出。
- 📢 **`marquee.html` 跑馬燈通知**：8 種主題色、大字幕。
- 🚀 **GitHub Pages 部署**：永久線上版 <https://cagoooo.github.io/coolclass/>

---

## 設計與技術原則

- **純 HTML / CSS / vanilla JS** — 無建構流程、無框架、無外部依賴（僅 Google Fonts）
- **localStorage 統一 `akai_*_v1` 命名空間**
- **Service Worker network-first**，BUILD_VERSION 占位確保更新一定被偵測
- **響應式設計**，手機 / 平板 / 桌機 / 觸控大屏都能用
- **MIT License** — 自由使用、修改、再散佈

---

Made with ❤️ by 阿凱老師（[桃園市龍潭區石門國民小學](https://cagoooo.github.io/Akai/)）
