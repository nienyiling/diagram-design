# 圖表工具

純靜態、純前端。主體是**十種填表產生器**（流程圖、泳道圖、組織圖、關係圖、家系圖、甘特圖、時間軸、
分層堆疊圖、金字塔圖、四象限），流程圖和關係圖另外有一種**畫板**畫法（`#/board`），另附 153 張現成範本可改字
（首頁預設收在 `<details>` 裡）。使用者是公務同仁，要做的是簡報與公文裡那張圖。
**「資料不離開這台裝置」是這個站存在的理由**，任何修改都不得違反。

**產生器不靠 AI，也不准靠。** 使用者填表時結構就已經給定了（哪一列是判斷、哪一項幾號開始），
剩下的只是算術。要 AI 的是「從一段自由文字猜出結構」——本站不做那件事。

## 各部分的細節放在哪

細節和踩過的坑在 `.claude/rules/`，用 Read 或 Edit 開到對應的程式檔時會自動載入。
**用 `sed` 或腳本改檔時不會自動載入，要自己先讀。**

| 改什麼 | 說明檔 |
|---|---|
| `app/gen.js`、`app/forms.js`：十種產生器、表單、復原、版面 | `.claude/rules/generators.md` |
| `app/board.js`、`app/canvas.js`：畫板、連線、拖曳 | `.claude/rules/board.md` |
| `app/core.js` 的 `svgToWordGroup()`、`buildDocx()`：Word 檔 | `.claude/rules/word-docx.md` |
| `app/core.js` 的抽 SVG 與換色、`app/editor.js`、範本與中文層、建置腳本 | `.claude/rules/templates.md` |

## 鐵律

1. **零對外連線**。不加 CDN、不加後端、不加追蹤、不呼叫 LLM、不載 webfont。
   e2e 有一項專門攔 `page.on('request')` 驗證整趟操作沒有任何外部請求，不要把它拿掉。
2. **來源標註不可拿掉**。範本取自 `cathrynlavery/diagram-design`（MIT，Cathryn Lavery），
   首頁說明卡、以及每一份「從範本來的」下載檔（SVG／PNG／HTML／Word）都要帶上來源與授權。
   **反過來也一樣重要：自己畫的圖不要掛那個來源。** 關係圖與家系圖在上游那 153 張裡
   沒有對應的範本，掛上去等於引用了一個跟這張圖無關的出處。判準是 descriptor 有沒有
   `sample`（`forms.js` 傳 `credit: !!gen.sample`），e2e 兩邊各有一項盯著。
   字串集中在 `core.js` 的 `SOURCE`，`core.unit` 有一組測試盯著它，不要各處各寫一份。
   `vendor/upstream/` 裡的 LICENSE 與 SOURCE.json 不可刪。
3. **純函式不碰 DOM**。純函式層是 `app/core.js`、`app/gen.js`、`app/board.js`
   （後兩者只相依 core.js），Node 直接 require 得動；
   `app/app.js`／`app/editor.js`／`app/forms.js`／`app/canvas.js` 才碰 DOM 與下載。
   混在一起就測不了。
4. **`data/diagrams.json` 是建置產物，但要 commit**。部署時直接送上 CDN，不在 CDN 上跑建置。
   改了 `core.js` 的轉換規則就要 `npm run build`，忘了跑 `tests/data.mjs` 會直接紅。

## 架構

- `index.html`：介面與樣式。視覺刻意跟好好用工具箱（gongwu-calc）對齊：暖紙底 `#f3f1e9`、
  印章紅 `#9d2b25`、標題襯線體、卡片白底暖灰框。**字型只寫字族名、絕不載 webfont。**
- `app/core.js`：抽 SVG、收 CSS、換字型、換色、折行、組匯出檔、分類與篩選。
  UMD 包法，瀏覽器掛 `window.DD`，Node `require` 同一份。零相依。
- `app/gen.js`：**十種產生器的純函式層**，外加「從 Excel 貼一整塊」與產生器的設定檔。
  掛 `window.DDGen`，Node `require` 同一份。
  每一種是一個 descriptor：`{id, name, use, rowName, sample, sampleTitle, help, fields, meta, example, build(rows, meta, opts)}`。
  `fields`／`meta` 是**畫面照著長出表單的規格**，不是註解——新增一種圖只要在這裡加一個
  descriptor，`forms.js` 不必動。
- `app/app.js`：載 `data/diagrams.json`、畫做圖入口與範本列表、hash 路由
  （`#/` 首頁、`#/make/<類型>` 產生器、`#/範本id` 改字；舊的 `#/flow` 轉到 `#/make/flow`）。
- `app/editor.js`：預覽與匯出。掛 `window.DDEditor`。
- `app/board.js`：**自由畫板的純函式層**。掛 `window.DDBoard`，只相依 core.js。
  形狀清單 → SVG、連線繞路、命中測試、縮放、設定檔。
- `app/forms.js`：產生器的畫面層。掛 `window.DDForms`。
- `app/canvas.js`：畫板的畫面層（指標事件）。掛 `window.DDCanvas`。
- `scripts/build-data.mjs`：`vendor/upstream/*.html` ＋ `content/zh-samples.json` → `data/diagrams.json`。
- `content/zh-samples.json`：人工寫的公務情境中文範例，一張圖一筆，`texts` 依序號對應圖上每一段。
  用 `node scripts/dump-segments.mjs <範本id>` 查序號。**只在建置時用，不部署。**
- `vendor/upstream/`：上游範例圖的原樣副本（153 個 HTML）＋ LICENSE ＋ SOURCE.json。
  只在建置時用，**不部署**（部署包只有 `index.html`、`_headers`、`app/`、`data/`）。

## 產品取捨：焦點是「Excel 做不到的圖」

使用者的痛點是**流程圖超難做**；長條圖、折線圖、圓餅圖 Excel 兩下就有。
所以十種產生器全部是 Excel 做不到的那類；範本清單預設也只給 `COMMON_TYPES`——
那份清單的判準是「Excel 做不到、自己排會排到崩潰」，**不是**「公務常見」。
長條圖與折線圖仍留在庫裡（有人就是想在這裡做各種事），只是不放在預設的視野裡。

`core.js` 的 `STARTERS`（七張範本快捷入口）退到範本區裡。改它時記得：
`tests/data.mjs` 會檢查每一張都存在且已寫好整份中文——點下去卻是滿滿英文，比沒有更糟。

## 修改紀律

1. 行為改了，就要同步改畫面上的 `hint` 說明文字與 `README.md`。
2. 信任邊界的輸入驗證、防資料遺失的錯誤處理、無障礙屬性不可省
   （e2e 有一組專測 label／`role=alert`／`aria-live`）。
3. 錯誤訊息一律講人話、講得出下一步該做什麼（例：「這張圖轉不成 PNG，請改用 SVG 或 HTML 下載」）。
4. **預覽框是唯一真相**：使用者在畫面上看到什麼，下載的檔案就是什麼。
   眉標與標題畫在 `#stageHead`，用的是匯出那支 `composeExportSvg()`，長得才會一樣。
   範例標題只配範例內容；「全部清空」會一起清掉標題，復原時救得回來。
   不要在旁邊偷偷維護一份看不見的結構。產生器則是「表單是唯一真相」，同一個道理。
5. 使用者的真實需求是「把英文範本改成中文」，而中文比英文寬。改任何跟字級、折行、
   框線有關的東西之前，先拿一張真的塞滿中文的圖看過。
6. 只做交辦的事；順手看到的其他問題列在回報最後，不要一起改。

## 測試

開發中先跑 `npm run test:unit` 和相關的項目；**推上去之前跑一次 `npm test`**，全過才推。只改 `.md` 說明檔可以免跑。

| 指令 | 內容 |
|---|---|
| `npm test` | 全部：`core.unit`（168）＋`gen.unit`（135）＋`board.unit`（38）＋`data`（25）＋`e2e`（130），約 4 分鐘 |
| `npm run test:unit` | 純函式＋資料一致性，約 3 秒 |
| `npm run test:e2e` | 只跑瀏覽器實測 |

- 單元測試直接 `require` 站上那份 `app/core.js`、`app/gen.js`、`app/board.js`，**不做副本**。
- `gen.unit` 測「填什麼就得到什麼」與「填錯時有沒有講人話」，**不測座標**——
  座標調版面時本來就會動，寫死了只會讓人不敢改版面。
- `tests/data.mjs` 會重跑一次 `scripts/build-data.mjs` 並跟 commit 進來的 JSON 逐字比對，
  這是唯一擋得住「建置產物走鐘」的關卡。
- e2e 逐一開完 153 張範本，確認每一張都畫得出來、文字清單都對得上，
  並比對純函式與 DOM 兩邊切出來的段數（中文層的安全網，見 `.claude/rules/templates.md`）。
  新增或移除範本時，張數寫死在 `tests/e2e.mjs`（多處）與 `index.html` 的說明文字裡；
  中文範本的張數也寫在 `index.html` 的說明卡與 `README.md`。
- 錯誤訊息的測試要斷言**看得見**（`isVisible()`），不能只斷言 `textContent`。
  **收在闔上的 `<details>` 裡也等於看不見**——首頁的 `#galleryErr` 就是因此刻意放在收合區外面。
- 不能用 `file://` 開來測，`fetch()` 會被擋。
- 量版面時**捲動之後不能用視窗座標比先後**：黏住的那一塊 top 是 50，捲過去的表單則是負的。
  要回到頁頂用文件座標量。
- **`package.json` 不要加 `"type": "module"`**。加了之後 `app/core.js` 會被 Node 當成 ESM，
  UMD 的 `module.exports` 那一支就走不到，`require()` 拿回來的是空的。測試檔本來就是 `.mjs`，
  不需要那個欄位。
- **無頭 Chromium 在容器裡會把非 ASCII 的下載檔名整個丟掉**（`測試檔.txt` → `download`）。
  那是測試環境的語系問題，不是站上的問題；e2e 的檔名斷言改用英文標題，
  中文檔名的組法在 `core.unit` 的 `safeFilename` 測。

## 部署

**push 到 main 就上線。** 兩條路二選一，細節與後台設定見 `README.md` 的「部署」段：

- **(a) Cloudflare 後台 Git 整合（現在用的是這條）**：輸出目錄 `dist`，不必弄 token，正式網址 `diagram-design.pages.dev`。
  建置指令是 `npm run dist`（2026-12-24 從手寫的 `cp` 指令換過來），少檔案或範本資料壞掉時建置會失敗、線上維持舊版。
  這時 `.github/workflows/deploy.yml` 仍會跑測試，但**部署那幾步自己跳過**（`steps.creds.outputs.ok`）
  ——沒憑證時跳過而不是失敗，每次推 main 都亮紅叉的話久了就沒人看 Actions 了。
- **(b) GitHub Actions 部署**：要 repo secret `CLOUDFLARE_API_TOKEN`、`CLOUDFLARE_ACCOUNT_ID`
  （每個 repo 各自獨立）。**兩條路不要同時開**，會互相蓋掉部署。
- 部署包由 `scripts/dist.mjs` 組（`npm run dist`），workflow 與 Cloudflare 後台**共用同一份清單**，
  兩邊各寫一份的話遲早會一邊上線、另一邊少檔案。
  **新增 `app/*.js` 時要同步加進 `REQUIRED`**，不然首頁看起來完全正常，
  使用者一點做圖入口才發現整支壞掉。
- Pages 專案的 production branch 寫死 `main`，不要用 `default_branch`。
- `_headers` 有 CSP（2026-10）：`script-src 'self'`，**不准內嵌程式**（新程式一律寫成 `app/` 底下的檔案）；圖片只准本站與 `data:`／`blob:`（下載 PNG、複製圖片要用）。`tests/helpers.mjs` 的伺服器照 `_headers` 送標頭，CSP 擋到東西 e2e 會紅。**要加外部資源或連線，先改 CSP。**
- 走 (b) 時網址一律從 Actions 的部署摘要讀，不要猜——Pages 子網域撞名會自動加後綴。
- 驗收不能只看首頁：要進一支產生器改一格字、加一列、下載一次 PNG 與一次 Word 檔
  （**Word 檔要真的用 Word 開一次**：確認整張圖是一個群組、右鍵可以「取消群組」、
  取消後每個方塊每段字都點得到，而且把字調大不會被文字方塊切掉——這些 CI 驗不了）；
  再進畫板拖一個方塊、連一條線，確認線黏著；範本那條路也點一張。

## 跟工具箱的關係

這是「好好用工具箱」（gongwu-calc）的衛星站台，入口卡片掛在工具箱的 `index.html`
（`diagramTemplateTool()`）。更新這支工具＝改這個 repo，工具箱的 index.html 不用動；
只有網址變了才要回去改那張卡片。

## 回報

先寫結果，再寫清楚改了什麼、哪些測試沒過、哪些沒測（例如用真的 Word 開檔、手機）、還要使用者做什麼。
