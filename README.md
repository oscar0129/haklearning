# 𠊎未來个頭路——客語職涯任務闖關｜3D 互動課程導覽

> 115 學年度數位學習內容設計期末專案  
> 以苗栗客庄微縮 3D 鐵道場景，串連「第一站～第六站」六軍企劃模組，結合客語職涯情境、語音朗讀與互動學習資源。

---

## 1. 專案概覽

| 項目 | 內容 |
| --- | --- |
| 主要檔案 | `index.html`（單檔，含 HTML / CSS / Three.js 場景 / 互動邏輯） |
| 前端技術 | Tailwind CSS CDN、Three.js r128、Google Fonts（Noto Serif/Sans TC）、Font Awesome 6.4 |
| 執行方式 | 直接以瀏覽器開啟 `index.html`（需連網載入 CDN） |
| 遠端儲存庫 | `https://github.com/oscar0129/haklearning.git`（分支 `main`） |
| 文件大小演變 | 57,368 bytes（初版）→ 110,617 bytes（現行，2,020 行） |
| 製作團隊 | 楊采霖 T11455110（客語語料／音檔）、曹桑瑋 T11455116（網站互動／題庫）、黃麟雁 T11455109（文件／影片／插畫） |

### 主要互動功能

- **3D 微縮客庄**：圓形木質底座、起伏茶園山丘、客家三合院、勝興木造車站、龍騰斷橋、起點牌樓、油桐花樹、五隻動態小動物，以及沿 Catmull-Rom 曲線行駛的四節自強號列車。
- **隧道系統**：以「軌道是否進入綠色山體」自動偵測交會區間，動態挖出通道並建立石砌洞門與內壁。
- **六大站點**：左側桌面側邊欄（可收合）、手機／平板底部快捷列、3D 浮動站牌（卡片＋小倒三角箭頭），點擊可聚焦鏡頭、開啟詳情卡片並朗讀。
- **五個核心操作入口**（頂部按鈕列，可橫向捲動）：
  1. 導覽教學影片：<https://youtu.be/KaVKydWiKMU>
  2. 線上學習網站：<https://haklearning-offfht4v.manus.space/>
  3. 課後遊戲評量：<https://oscar0129.github.io/hakka-monopoly/>
  4. 即時口說練習：<https://taihakka.tycg.gov.tw/home>（附「訪客可用」標籤與滑鼠／觸碰提示）
  5. 開發歷程：頁內彈窗，分「版本比較／AI 協作提示詞／測試與迭代修正」三頁，頁尾可連結至 GitHub 完整 README
- **其他**：總覽探索地圖與語音導覽開關（置於右下角「客語職涯任務服務台」正上方）、問答小幫手、拖曳旋轉／滾輪與雙指縮放。

---

## 2. 開發歷程與版本比較

截至 `cfcd722` 共 **32 次提交**，依時間與性質分成五個主要階段：

### 階段對照表

| 版本 | Commit 範圍 | 日期 | 行數 / 大小 | 重點差異 |
| --- | --- | --- | --- | --- |
| **v0 初始版** | `ffb5ffa` | 2026-12-15 | 1,001 行 / 57 KB | 六大站資料、3D 客庄、連續雙軌鐵道、四節自強號、資訊卡、TTS、問答服務台全部建立 |
| **v1 場景與隧道迭代** | `c2e7fe3` ～ `da4e082` | 2026-12-15 | 1,243～1,269 行 / 72～74 KB | RWD 調整、洞門偏移、起／終點隧道嘗試、第一站牌樓、第 5–6 站隧道山丘、油桐花與軌道避讓 |
| **v2 視覺動效與小動物** | `97d4fe6` ～ `98969bb` | 2026-12-15 | 1,295～1,440 行 / 75～85 KB | 站牌浮動／發光動畫、側邊欄藍色主題（後回復）、OpenCode 專案技能、五隻動態小動物（兔子／石虎／五色鳥／山羌） |
| **v3 3D 崩潰修復與效能** | `c547a7c` | 2026-12-28 | 1,511 行 / 88 KB | 修復初始化 `ReferenceError`、起／終點真實洞口、移除半圓拱環、InstanceMesh 批次化、手機畫質調節、雙指縮放、站牌一體化 |
| **v4 入口與版面擴充** | `22c710a` ～ `cfcd722` | 2026-12-28 | 1,546～2,020 行 / 90～108 KB | 左側欄收合／展開、第 4 個「即時口說練習」與訪客提示、第 5 個「開發歷程」頁內彈窗、地圖與語音控制移至任務服務台上方 |

### 關鍵版本比較：v2 → v3（效能與穩定性）

| 指標 | 修正前（`98969bb`） | 修正後（`c547a7c` 起） |
| --- | --- | --- |
| 3D 初始化 | 終點山體觸發 `tEnter is not defined`，頁面空白 | 正常，6 立牌／6 站點卡片／4 處隧道 |
| 起／終點洞口 | 洞門埋在綠色山內（`t=0.02 / 0.98`），列車穿出實心山壁 | 在實際山體交會點（`t≈0.076 / 0.926`）挖出可見洞口 |
| 隧道挖洞計算 | 每個頂點呼叫 121 次 `curve.getPointAt()` | 先快取 121 個採樣點，重複使用 |
| 枕木 | 181 個獨立 Mesh＋Geometry | 1 個 `InstancedMesh` |
| 隧道內壁 | 每隧道 84 個 Mesh × 4 | 每隧道 1 個 `InstancedMesh` |
| 樹木 | 22 個 Mesh＋11×2 Geometry | 3 個 `InstancedMesh` |
| Draw call（總覽） | 503 | 171 → 165（移除半圓拱環後）→ 159（移除立柱後） |
| 手機畫質 | DPR ≤ 2、陰影 2048² | DPR ≤ 1.5、陰影 1024² |
| 立牌投影 | 每幀 new Vector3＋DOM 寫入 | 重用 Vector3，鏡頭未動時略過 DOM 寫入 |
| 列車／鏡頭速度 | 隨幀率浮動 | delta time 正規化 |
| 雙指縮放 | 未實作 | Pointer Events pinch zoom＋中斷釋放 |

### 站牌造型迭代（2026-12-28 連續三次調整）

1. **初版**：卡片＋16px HTML 短柱＋黑色陰影橢圓，下方另有 3D 圓柱 → 旋轉時兩段透視不一致而折斷。
2. **一體成型立柱**：移除 3D 圓柱，改由單一 `.stand-post` 依「柱頂／柱底」兩 3D 投影點即時計算長度與傾角 → 不再折斷，但立柱在部分視角過長。
3. **最終版**：拿掉整根立柱，改在站牌下加一個小倒三角向下箭頭（`.stand-arrow`），最簡潔且不會有斷裂問題。

---

## 3. AI 協作提示詞紀錄

> 2026-12-15 的迭代已濃縮於上方 git commit message；以下為 2026-12-28 在 OpenCode 協作時使用的**原始提示詞**，依執行順序整理。

| # | 提示詞（原文） | 意圖／對應提交 |
| --- | --- | --- |
| 1 | `可以讀到這個資料夾的index.html並修正嗎` | 讀取並健檢單檔專案；先完成 JS 語法檢查與 3D 邏輯分析 |
| 2 | （選項回覆）`只做 3D 場景/效能修正` | 限定範圍，避免更動 UI／排版 |
| 3 | `目前在本端已修正 github也同步了嗎` | 確認本端與遠端同步狀態（當時尚未 commit／push） |
| 4 | `有兩處隧道口有 半圓形的物體 可以移除嗎` | 移除洞門半圓拱環 `archOuter` → `c547a7c` |
| 5 | `每一站的告示牌 可以一體成型嗎 旋轉畫面 會斷開 無法整根連在一起` | 將站牌與立柱合為單一投影連動結構 → `c547a7c` |
| 6 | `拿掉立柱 用在站牌下 加入小小的倒三角形向下箭頭` | 改為小倒三角指向箭頭 → `c547a7c` |
| 7 | `幫我提交跟同步` | commit `c547a7c` 並 push `origin/main` |
| 8 | `https://taihakka.tycg.gov.tw/translate 幫我加入這個功能 4.即時口說練習 並調整版面配置 網頁左邊的欄位可以製作收合功能` | 新增第 4 入口＋左側欄收合 → `22c710a` |
| 9 | `幫我` | commit `22c710a` 並 push |
| 10 | `修改4.即時口說練習網址https://taihakka.tycg.gov.tw/home 滑鼠或平板觸碰到按鈕或提示用訪客即可使用功能` | 更新網址＋訪客提示氣泡／標籤 → `11d2ff8` |
| 11 | `好幫我` | commit `11d2ff8` 並 push |
| 12 | `我想知道開發歷程:補充版本的比較、AI協作提示詞、測試與迭代修正紀錄。可以幫我整理並寫入readme的檔案嗎` | 整理本 README → `463d9d1` |
| 13 | `好 另外我有一個問題 我想讓瀏覽者也知道這個檔案的內容 你有什麼建議呢` | 提交 README，並評估四種讓瀏覽者看到 README 的做法 → 推薦「頁內彈窗＋GitHub 連結」 |
| 14 | `先測試A就好` | 實作「📖 開發歷程」分頁彈窗並實測 → `aa6e252` |
| 15 | `同步` | commit + push `aa6e252` |
| 16 | `開發歷程變成5.開發歷程 總覽探索地圖 以及語音開關 請放到任務服務台上方` | 按鈕改為「5. 開發歷程」，地圖／語音控制移至右下角服務台上方 → `cfcd722` |
| 17 | `推送 並更新readme` | commit + push `cfcd722`，同步更新本 README |

### 協作方式筆記

- 每次修改均先定位精確程式碼區塊再作小範圍 edit，避免整檔重寫造成回歸。
- 遇到「畫面會壞掉」類問題時，不以猜測處理，而以無頭瀏覽器擷取主控台例外，定位到真正根因。
- 專案內另建三份 OpenCode 技能（`714a96e`）：`frontend-design`、`performance-3d`、`webapp-testing`，作為後續修改的檢查清單。

---

## 4. 測試與迭代修正紀錄

### 測試環境與方法

| 項目 | 做法 |
| --- | --- |
| JS 語法 | 擷取 `<script>` 最後區塊後執行 `node --check` |
| 瀏覽器 | Google Chrome `--headless=new` + DevTools Protocol（WebSocket） |
| 桌面視角 | 1440×900（DPR 1）、1366×768 |
| 行動視角 | 390×844（DPR 3，mobile emulation） |
| 觀測方式 | 監聽 `Runtime.consoleAPICalled`、`Runtime.exceptionThrown`；用 `Runtime.evaluate` 讀取 DOM、`renderer.info`、變數與計算樣式 |
| 互動模擬 | `selectModule()`、`resetCamera()`、`toggleChat()`、`askQuickQuestion()`、`toggleSidebar()`、`toggleTTS()`、`openDevLog()`／`switchDevLogTab()`、PointerEvent（滾輪／pinch／touch）、MouseEvent hover、Escape 鍵 |

### 修正紀錄

| 編號 | 發現問題 | 根因 | 修正與驗證 |
| --- | --- | --- | --- |
| T1 | 3D 頁面整片空白、0 個立牌 | `findTrackIntervalsInsideHill()` 末行 `intervals.push({ tEnter, tExit: tEnd })` 誤用未定義變數（應為 `enterT`），終點山丘觸發 `ReferenceError` 使 `buildMiaoli3DDiorama()` 中斷 | 改為 `{ tEnter: enterT, tExit: tEnd }`；驗證 6 立牌、6 側欄卡片、4 隧道、0 錯誤 |
| T2 | 起／終點看不到隧道口，列車從實心山壁穿出 | 舊紅磚洞門固定於 `t=0.02 / 0.98`，實際山體交會在 `t≈0.076 / 0.926`，洞門深埋山內 | 起／終點山丘納入顏色偵測挖洞；略過貼近端點、埋在山內的洞門；移除舊紅磚洞門 |
| T3 | 隧道口出現突兀半圓形物體 | `makePortal()` 附加 `RingGeometry(..., 0, Math.PI)` 半圓拱環 | 移除 `archOuter` 與對應 `archGeo`／`tunnelFrameMat`；驗證 `RingGeometry` 數為 0 |
| T4 | 旋轉時站牌與立柱折斷、無法連成一根 | HTML 短柱為固定螢幕垂直，3D 圓柱隨透視傾斜，兩段不在同一直線上 | 先改單一投影連動立柱，後依回饋精簡為卡片下小倒三角箭頭；移除重複 3D 圓柱 |
| T5 | 初始化與旋轉卡頓 | 隧道挖洞 O(頂點×採樣) 重複弧長搜尋；181 枕木＋336 內壁＋22 樹木各自獨立 draw call | 快取採樣點、InstanceMesh 批次化；draw call 503→159，三角面數維持 41,188 |
| T6 | 手機發熱／卡頓 | DPR 2＋2048² 陰影貼圖、每幀配置 Vector3 與寫入 6 組 DOM 樣式 | DPR ≤1.5、陰影 1024²、重用暫存向量、鏡頭未變時略過 DOM 更新 |
| T7 | rotate 時拖曳卡住、雙指縮放無效 | 缺少 `pointercancel`／`lostpointercapture` 與 pinch 處理 | 以 `activePointers` Map 管理多指，補 pinch 與中斷釋放；實測 pinch 40→20、dragging 回復 false |
| T8 | 不同 refresh rate 列車速度不一致 | `trainProgress += 0.0012` 按幀遞增 | 改用 `THREE.Clock` delta time（`dt * 0.072`，60fps 等效），並正規化鏡頭 lerp |
| T9 | 新增第 4 按鈕後桌面標題列空間不足／overflow | 按鈕數增加 | 按鈕列加 `min-w-0` 維持橫向捲動；左側欄收合時以 `--sidebar-shift` 連動標題列 `320px→0px`、底部路線列 `336px→16px`、站點鏡頭偏移 `-1.5→0` |
| T10 | 平板不易發現即時口說練習無需登入 | 單純連結無法傳達訪客權限 | 加「訪客可用」標籤＋最上層浮動提示氣泡（hover／focus／touch 觸發，原生 title 輔助） |
| T11 | GitHub README 內容無法在互動網頁內直接看到 | `file://` 直接開啟時 `fetch('README.md')` 受 CORS 限制，且需額外 Markdown 解析器 | 改於 `index.html` 內嵌分頁彈窗（版本比較／提示詞／測試紀錄）＋GitHub 原文連結，支援 ✕／背景／Esc 關閉 → `aa6e252` |
| T12 | 按鈕編號不連續、地圖控制與語音開關佔用頂部空間 | 開發歷程加入後頂部列按鈕過多 | 「5. 開發歷程」補齊編號；地圖與語音控制改為右下角玻璃擬態列，固定於任務服務台上方；手機站點列上移至 `bottom-[7.5rem]` 避免重疊 → `cfcd722` |

### 最終驗證結果（commit `cfcd722`）

- JS 錯誤／例外：**0**
- 3D 立牌：6 個（各附 1 個倒三角箭頭、0 根立柱）；隧道交會 4 處（`0.01–0.076`、`0.589–0.663`、`0.866–0.962`、`0.926–0.99`）
- 桌面 1440px：側邊欄收合／展開位移與鏡頭偏移連動正確；地圖控制列 `778–824px` 位於任務服務台按鈕 `832–884px` 上方；5 個頂部入口編號 1～5 正確
- 手機 390px DPR3：站點列 `686–724px`、地圖控制 `734–780px`、服務台 `788–836px`，三者無重疊
- 開發歷程彈窗：桌面／手機皆正常開啟與切換三分頁（3 表 21 列／12 條提示詞／10 條修正），Esc 與背景點擊可關閉，頁尾連結 `https://github.com/oscar0129/haklearning#readme` 正確
- 第 4 按鈕：href 為 `https://taihakka.tycg.gov.tw/home`，hover／touch 皆顯示「💡 訪客即可使用，無需註冊登入」

---

## 5. 已知限制

- 使用 Tailwind CDN，主控台會出現 `cdn.tailwindcss.com should not be used in production` 警告（屬預期提示，不影響功能）；正式部署可考慮改為 PostCSS／CLI 編譯。
- CDN 資源（Tailwind、Three.js、字型、圖標）需網路連線。
- 3D 浮動站牌為 HTML 疊層，不受 3D 山體遮擋；此為刻意設計以確保站點隨時可點選。
- 語音朗讀使用瀏覽器 `speechSynthesis`，發音品質依裝置與系統語音而定。

---

## 6. Git 提交一覽

| Commit | 日期 | 訊息 |
| --- | --- | --- |
| `cfcd722` | 2026-12-28 | Renumber devlog button and move map/TTS controls above chat |
| `aa6e252` | 2026-12-28 | Add in-page development log modal with README highlights |
| `463d9d1` | 2026-12-28 | Add development history, version comparison, AI prompts and test log |
| `11d2ff8` | 2026-12-28 | Update speaking practice URL and add guest-access hint |
| `22c710a` | 2026-12-28 | Add live speaking practice link and collapsible sidebar |
| `c547a7c` | 2026-12-28 | Fix 3D init crash, tunnel portals, station markers and render performance |
| `98969bb` | 2026-12-15 | Revert animal count/model optimization |
| `713238a` | 2026-12-15 | Increase animals and refine animal models |
| `2d3f52b` | 2026-12-15 | Add animated small animals to scene |
| `09ec4eb` | 2026-12-15 | Revert sidebar color change |
| `87a755a` | 2026-12-15 | Change sidebar hover/active colors to blue theme |
| `35d3089` | 2026-12-15 | Add glowing flash effect to station signs |
| `79a7833` | 2026-12-15 | Add animated station sign effects |
| `714a96e` | 2026-12-15 | Add project OpenCode skills for frontend, testing, and performance |
| `9be4c68` | 2026-12-15 | Restore previous tree placement |
| `a7635db` | 2026-12-15 | Increase spacing between trees and from hills |
| `0ef9ff3` | 2026-12-15 | Avoid tree overlap on green hills between stations 3-6 |
| `d911226` | 2026-12-15 | Add tunnel hill between station 5 and 6 |
| `bbec7ee` | 2026-12-15 | Move tree off track between station 5 and 6 |
| `104b05d` | 2026-12-15 | Move tung trees farther from railway |
| `3d68f39` | 2026-12-15 | Center station 1 gate on railway |
| `a7c009d` | 2026-12-15 | Widen station 1 gate to avoid train collision |
| `66c75b1` | 2026-12-15 | Add simple station 1 Hakka gate landmark |
| `eb69de5` | 2026-12-15 | Revert station 1 archway due to display issue |
| `97d4fe6` | 2026-12-15 | Add Hakka archway landmark for station 1 |
| `da4e082` | 2026-12-15 | Restore version before first/last station tunnel changes |
| `d6929ca` | 2026-12-15 | Use color-based tunnel method for first/last station hills safely |
| `15bc1cb` | 2026-12-15 | Fix page break by restoring stable tunnel logic |
| `34f6daf` | 2026-12-15 | Apply color-based tunnel portals to start/end hills |
| `40a40fd` | 2026-12-15 | Adjust tunnel portal offset toward railway |
| `c2e7fe3` | 2026-12-15 | Improve responsive layout and add tunnel/building updates |
| `ffb5ffa` | 2026-12-15 | Add Hakka career 3D interactive webpage |
