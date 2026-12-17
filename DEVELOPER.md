# 開發者說明

抗生素劑量查詢系統（羅東博愛醫院藥劑科）。純前端靜態網頁，沒有建置流程、沒有外部套件：每個 `.html` 都是單一檔案（HTML＋CSS＋JS），直接放到任何靜態主機即可執行。目前部署在 GitHub Pages：<https://wst-0819.github.io/AntibioticsAPP/>。

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 主程式：劑量查詢表、特殊族群表、個人化建議、藥費、釘選、工具抽屜 |
| `vanco.html` | Vancomycin 計算器（Initial dosing／TDM、個人模板） |
| `amg.html` | Aminoglycoside 計算器（Gentamicin／Amikacin；傳統給藥、EID Urban & Craig） |
| `sulb.html` | CRAB high dose sulbactam 劑量建議表（依院內對照圖，查表型） |
| `privacy.html` | 隱私權政策 |

計算器由主程式以 iframe 開啟**同資料夾**的檔案（`openBuiltin()`），所以這幾個檔案必須放在一起。

## 資料來源：Google 試算表

- 試算表 ID：`SHEET_ID`；分頁以 gid 指定：`GID`（劑量主表，成人＋各族群欄）、`PRICE_GID`（藥價）。
- 以 Google Visualization API 的 JSONP 讀取（`jsonp()`，免 CORS）。試算表需設為「知道連結的人可檢視」。
- 讀到的原始資料存進 `localStorage`（`abx_cache`、`abx_price`），離線或讀取失敗時沿用快取。

### 劑量主表格式（`parse()` 依表頭自動判讀）

- 第 1 欄可為「生效」狀態欄：只有標示 Y／是／✓ 的列會納入（`splitStatus()`）。
- 第 1 列為分類標題（例：基本資料、血液透析-HD、幼兒、ECMO…），第 2 列為欄名。分類標題決定欄位歸屬哪個族群（`COLG`、`colTraits()`）。
- 基本區（前 `BASIC_COLS` 欄）：藥品名稱｜藥品成分｜途徑｜速效劑量｜維持劑量｜頻率｜肝功能調整｜資料來源…
- 儲存格內的書寫慣例（程式以此解析）：
  - 一行一段劑量；條件寫在行首，例：`CrCl 30 - 60：1 - 2 g`。
  - 條件也可獨立一行當小標題，底下縮排各行為該條件的情境，例：
    ```
    CrCl > 30
      Standard dose：4-6 mg/kg
      Severe infection：8-12 mg/kg
    ```
  - 頻率欄與劑量欄**逐行對齊**（第 n 行頻率對應第 n 行劑量）；只有一行時視為共用。
  - 備註欄也依換行位置對齊到同一行劑量；寫在最後一段劑量之後的行歸到最後一段。
  - 「-」「—」「N/A」「無」視同空白。

### 藥價分頁

欄位：英文品名｜醫囑名稱｜規格/含量｜劑量累計｜累積時間限制｜給藥單位｜健保價｜自費價。主表的藥名對應到唯一一列（`priceRows()`）。

## index.html 程式結構

`<script>` 內依區段排列（區段標題為 `/* ===== … ===== */`）：

1. **讀取試算表**：`jsonp()`、`load()`、`parse()`。
2. **病人資訊**：`PT`（輸入值）、`calc()`（IBW／AdjBW／BMI／BSA、CrCl Cockcroft-Gault、Schwartz eGFR…）。
3. **特性（traits）定義**：`TRAITS` 陣列。每個特性（腎臟替代治療、腎功能、肥胖、低體重、ECMO、重症、肝功能、兒科、高齡）定義何時符合（`active`）、對應哪些欄位、結論說明。
4. **條件解析引擎**：`VARS`（crcl／egfr／bmi／wt／age…）、`numConds()`、`matchSeg()`。多變數採「變數之間 AND、同變數之內 OR」；CrCl／eGFR 先四捨五入至整數再判定。
5. **逐藥品彙整**：`segCtx()`（依縮排與空白行讀出條件／情境結構）、`itemsOf()`（把劑量欄拆成「適應症｜條件｜劑量」項目並對齊其他欄）、`resolveTrait()`、`synth()`（綜合各特性得出這位病人的建議）。
6. **工具與額外按鈕**：`TOOLS`（右下工具抽屜）、`EXTRAS`（掛在特定藥品名稱下的按鈕，例如 vancomycin → 劑量計算、sulbactam → CRAB）。**新增計算器或連結只要各加一筆。**
7. **畫面**：`render()` 依 `MODE` 切換：`0` 基本資料表（`cards()`→`subTable()`）、`1..n` 特殊族群表（`table()`→`subTable()`）、`-1` 個人化建議（`personal()`→`conclusion()`、`doseLines()`、`detailBlock()`）。窄螢幕另輸出卡片版（`mobileCards()`，CSS 切換）。
8. **體重劑量與兒科上限**：`doseWeight()`（肥胖才用 AdjBW）、`obwCalc()`（mg/kg 換算）、`pedsCap()`（換算後核對備註上限）、`pedsObese()`（衛福部兒童 BMI 標準）。
9. **藥費估算**：`parsePrice()`、`priceRows()`、`costFor()`、`costData()`（依規格無條件進位、劑量累計）。
10. **複數查詢：釘選**。

### 內部約定

- 解析後的劑量文字以隱形分隔字元 `SEP`（U+2063）串「適應症／條件／劑量」，只在程式內流通；輸出前一律清除。
- 所有輸出到畫面的試算表文字都要經過 `esc()`。
- 新增畫面邏輯時，劑量表（`subTable()`）、手機卡片（`mobileCards()`）、個人化建議（`doseLines()`）、詳細資料（`doseFreqBody()`）四處的呈現要一致。

## 計算器與主程式的溝通

- 主程式開啟計算器時以 `postMessage({type:"abx-pt", pt:{age, sex, ht, wt, scr, wsel, crclman, dial}})` 帶入病人資料（`syncBuiltin()`），左側病人資料變動時會再送一次。
- 計算器在檔尾的 `applyPT()` 接收並填入。新增計算器時照抄這段即可。
- 開啟網址加時間戳（`?v=`），避免瀏覽器快取舊版。
- 計算器與主程式同網域，`localStorage` 共用（例：Vancomycin 個人模板 `vanco_tpl_v1`）。

## 程式寫法

- 四個 `.html` 的 JavaScript 統一以 Prettier 排版：`prettier --parser babel --print-width 120 --trailing-comma none --arrow-parens avoid`（雙引號、分號、2 格縮排）。CSS 維持一條規則一行。
- 註解一律中文；區段以 `/* ===== 標題 ===== */` 分隔，公式與醫學依據寫在函式上方。

## 修改與部署

1. 直接編輯 `.html`；沒有建置步驟。
2. 推上 GitHub `main` 後約 1 分鐘 GitHub Pages 生效。
3. 建議驗證：至少用「成人一般腎功能、CrCl < 30、HD、5 歲兒童」幾種病人，各看基本資料表、一個特殊族群表、個人化建議，確認沒有錯誤、劑量對齊正確；手機寬度（< 700px）確認卡片版。
