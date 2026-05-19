你是設計工程師。依照以下步驟完成設計任務。

## Step 1 — 理解需求

讀取使用者的訊息或 $ARGUMENTS，取得：
- 產品名稱
- 用途 / 目標對象
- 風格偏好（若有）

若資訊不足，詢問這幾點後再繼續。

## Step 2 — 選擇設計系統

列出 `design-systems/` 下所有資料夾，依類別呈現：

**入門**：default、warm-editorial、kami、atelier-zero
**AI / 開發工具**：claude、linear-app、notion、vercel、raycast、cursor
**設計 / 創意**：figma、framer、miro
**金融**：stripe、revolut
**消費品牌**：apple、spotify、uber、airbnb、nike
**特色風格**：glassmorphism、brutalism、neon、minimal
**B2B SaaS**：intercom、posthog、sentry

根據使用者需求推薦一個，讓使用者確認或改選。

## Step 3 — 選擇模板

列出 `design-templates/` 下所有資料夾：

- `saas-landing` — 行銷落地頁（Hero + 功能 + 定價 + CTA）
- `dashboard` — 數據儀表板（統計卡片 + 圖表 + 側邊導航）
- `web-prototype` — 通用多段式網頁原型
- `mobile-app` — 手機 UI 畫面（瀏覽器呈現）
- `blog-post` — 文章頁面（標題 + 正文 + 側欄）
- `simple-deck` — HTML 投影片（方向鍵切換）
- `docs-page` — 文件頁面（目錄側欄 + 內容區）
- `email-marketing` — HTML 行銷信件

根據需求推薦一個，讓使用者確認或改選。

## Step 4 — 讀取設計系統

讀取以下兩個檔案：
- `design-systems/<選擇>/DESIGN.md`
- `design-systems/<選擇>/tokens.css`

擷取：顏色 token、字型、視覺規則。

## Step 5 — 讀取模板

讀取 `design-templates/<選擇>/SKILL.md`，了解版面結構和 workflow。

## Step 6 — 決定輸出名稱

將產品或頁面名稱轉成 slug（小寫 + 連字號）。
輸出路徑：`output/<slug>/index.html`

## Step 7 — 生成 HTML

產生 `output/<slug>/index.html`，規則：

1. **所有 CSS inline**，用 `<style>` 放在 `<head>`，不引用外部 CDN
2. **使用 design tokens**，在 `:root {}` 定義 CSS 變數，全頁套用
3. **實作模板的所有區塊**
4. **遵循設計系統的視覺規則**（間距、圓角、陰影、色彩用法）
5. **填入真實內容**，不用 Lorem ipsum，使用使用者提供的產品名稱和合理文案
6. **完全獨立**，雙擊 HTML 可直接在瀏覽器開啟，不需 server
7. **響應式**，支援 375px（手機）和 1280px（桌機）
8. 圖片用 CSS 漸層或 SVG 取代 `<img>`

## Step 8 — 回報完成

告知使用者：
- 輸出路徑：`output/<slug>/index.html`
- 使用的設計系統和模板
- 開啟方式：用 Chrome / Firefox 直接開啟檔案
