# CFG 文法遊樂場（grammar-playground）

互動式教學網站：編輯上下文無關文法，即時計算 nullable / FIRST / FOLLOW、LL(1) 預測表與衝突，診斷左遞迴與左因子，並以預測分析器解析輸入字串、顯示堆疊步驟與剖析樹。單一 `index.html`、無外部相依、全部在本機運算。

## 功能
- 文法編輯器（`A -> α | β`，符號以空格分隔，`ε`/`eps` 為空字串，`#` 註解）
- 5 個預設：已消除左遞迴的運算式文法、歧義文法、LL(1) 教科書範例、需左因子化的 if-else、括號語言
- Nullable / FIRST / FOLLOW 迭代計算，附每輪的推導步驟說明
- 直接/間接左遞迴偵測（左角關係圖）、共同前綴與左因子化改寫建議
- LL(1) 表格，衝突格紅色高亮並列出衝突產生式
- 預測解析：堆疊/剩餘輸入/動作逐步表、巢狀清單剖析樹、錯誤訊息指出期望 token

## 使用方式
直接用瀏覽器開啟 `index.html` 即可（或部署到 GitHub Pages）。

## 技術筆記
- 只做 LL(1) 預測分析，不做 LR/LALR、錯誤復原或語意動作；剖析樹以巢狀清單呈現
- `window.__app` 暴露 `parseGrammar`、`computeNullable/First/Follow`、`buildLL1Table`、`analyze`、`parseInput` 等核心函數供測試

## 免責聲明
本網站僅供教育與學習用途，分析結果以教科書定義為準，不保證適用於任何特定編譯器產生器；正式專案請使用經過完整測試的 parser generator。
