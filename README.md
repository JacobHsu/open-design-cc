# Open Design CC

在 Claude Code 中直接生成設計稿的工作區。無需 web app、無需 server，用一個指令產生可瀏覽的 HTML 設計。

## 快速開始

在此目錄下開啟 Claude Code，輸入：

```
/design
```

Claude 會引導你：
1. 描述你要做什麼（產品名稱、用途）
2. 選擇 **設計系統**（視覺風格）
3. 選擇 **模板**（頁面類型）
4. 生成 `output/<名稱>/index.html`，用瀏覽器開啟預覽

---

## 範例指令

直接在訊息中描述需求，Claude 會自動推薦設計系統和模板：

```
/design 幫我做一個 AI 寫作工具的 SaaS 落地頁，產品名稱是 WriteFlow
```

```
/design 用 stripe 風格做一個金融科技 dashboard，顯示收入、支出、餘額
```

```
/design 用 glassmorphism 做一個手機 App 的登入畫面
```

```
/design 幫我做一份產品發表的 HTML 投影片，主題是 AI 協作工具
```

```
/design 用 notion 風格做一個開發文件頁面，產品是 REST API
```

```
/design 做一封 SaaS 促銷的 HTML 行銷信件，品牌名稱是 TaskFlow
```

也可以只輸入 `/design` 讓 Claude 引導你一步步選擇。

---

## 可用設計系統（27 個）

| 類別 | 選項 |
|------|------|
| 入門 | default、warm-editorial、kami、atelier-zero |
| AI / 開發工具 | claude、linear-app、notion、vercel、raycast、cursor |
| 設計 / 創意 | figma、framer、miro |
| 金融 | stripe、revolut |
| 消費品牌 | apple、spotify、uber、airbnb、nike |
| 特色風格 | glassmorphism、brutalism、neon、minimal |
| B2B SaaS | intercom、posthog、sentry |

每個設計系統包含：
- `DESIGN.md` — 視覺風格指南（色彩、字型、元件規則）
- `tokens.css` — CSS 自定義屬性（可直接套用的 token）

---

## 可用模板（8 個）

| 模板 | 說明 |
|------|------|
| `saas-landing` | SaaS 行銷落地頁（Hero + 功能 + 定價 + CTA） |
| `dashboard` | 數據儀表板（統計卡片 + 圖表區 + 側邊導航） |
| `web-prototype` | 通用多段式網頁原型 |
| `mobile-app` | 手機 UI 畫面（在瀏覽器中呈現） |
| `blog-post` | 文章頁面（標題 + 正文 + 側欄） |
| `simple-deck` | HTML 投影片（方向鍵切換） |
| `docs-page` | 文件頁面（目錄側欄 + 內容區） |
| `email-marketing` | HTML 行銷信件（相容各大郵件客戶端） |

---

## 目錄結構

```
open-design-cc/
├── CLAUDE.md                  # Claude Code 工作區說明
├── README.md                  # 本文件
├── .claude/
│   └── skills/design/
│       └── SKILL.md           # /design 技能定義
├── design-systems/            # 27 個設計系統
│   └── <系統名>/
│       ├── DESIGN.md
│       └── tokens.css
├── design-templates/          # 8 個模板
│   └── <模板名>/
│       └── SKILL.md
└── output/                    # 生成的設計稿（自動建立）
    └── <專案名>/
        └── index.html
```

---

## 輸出說明

所有生成的 HTML 都是**獨立檔案**：
- CSS 全部 inline，無外部依賴
- 直接雙擊或用 Chrome / Firefox 開啟
- 不需要本地 server

---

## 參考

設計系統與模板精選自 [open-design](https://github.com/nexu-io/open-design/)（Apache 2.0）。
詳見 [open-design.ai](https://open-design.ai)。
