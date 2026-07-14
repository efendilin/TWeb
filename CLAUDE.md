# CLAUDE.md — 科普／衛教網頁專案

本專案用來把**科學、數學、醫學、衛教**主題做成好看又好懂的網頁。
作者為醫學影像／核醫背景，內容以繁體中文對外呈現。

## 目標與定位

- 一個題目 = 一頁**自包含 HTML**（CSS/JS/圖全部 inline）：可離線開、可攜、可用 Artifact 工具發佈分享。
- 內容來源：優先取用作者的 Obsidian vault `F:/Obsidian/MyNote`（`vault/Topics`、`vault/Resources`、`LLM-Wiki` 等），需要時再上網查證補充。
- 一律**繁體中文**，不使用簡體。

## 目錄結構

```
MyWebsite/
├── CLAUDE.md              # 本檔
├── index.html            # 首頁：所有頁面的索引（做新頁時記得加卡片）
├── pages/                # 每個主題一個 .html，檔名用 kebab-case
├── assets/               # 共用素材（若日後需要；自包含頁不依賴此處）
└── .claude/skills/
    └── sci-edu-page/     # 製作科普/衛教頁的技能（設計系統＋範本＋元件）
```

## 主要工作流

做新頁時**使用 `sci-edu-page` skill**（`/sci-edu-page` 或 Skill tool），它包含：
1. `references/template.html` — 自包含範本與設計系統（改 `:root` 變數即可換色）。
2. `references/components.md` — callout／名詞卡／步驟／表格／SVG／自我檢測等元件速查。
3. 完整流程：釐清對象 → 查 vault → 必要時上網查證 → 套範本 → 畫 SVG → 存到 `pages/` → 更新 `index.html` → 深淺色與窄視窗驗收。

畫資料圖表前先讀 `dataviz` skill；要發佈成 Artifact 前先讀 `artifact-design` skill。

## 慣例

- 顏色只改範本 `:root` 變數，不在內文硬編 hex；亮/暗色都要好看。
- 頁面本身不可橫向捲動；寬表格與寬圖放進 `.table-scroll` / `figure` 自行捲。
- **醫學／衛教內容**：標示更新日期、附參考資料與免責聲明、不做個別診斷建議；不確定就保守處理並註明「請諮詢醫師」。
- 取自 vault 的內容，在參考資料區以 `[[筆記名]]` 標註來源。

## 不要做的事

- ❌ 不要依賴外部 CDN（字型/JS/CSS）——Artifact 的 CSP 會擋，且破壞自包含。
- ❌ 不要用簡體中文。
- ❌ 不要改動 `F:/Obsidian/MyNote` 的筆記（那是另一個 vault 的工作，本專案只讀取取材）。
