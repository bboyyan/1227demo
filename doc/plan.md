# LUMIÈRE SPA 官網開發計畫 (Astro + React + Framer Motion)

這份計畫旨在將現有的 React 原型與 PRD 需求，轉換為使用 **Astro** 作為框架的高效能網站。我們將利用 Astro 的靜態生成 (SSG) 優勢來處理內容，並結合 **React** 與 **Framer Motion** 來處理豐富的互動效果。

## 1. 專案初始化與環境設定

### 1.1 建立 Astro 專案
使用 `create-astro` 初始化專案。

- **指令**: `npm create astro@latest` (依照提示選擇)
    - **Where should we create your new project?**: `./` (當前目錄) 或 `./lumiere-spa`
    - **How would you like to start your new project?**: `Empty` (空專案) 或 `Basics` (推薦，包含基本結構)
    - **Install dependencies?**: `Yes`
    - **Do you plan to write TypeScript?**: `Yes` (強烈建議)
    - **How strict should TypeScript be?**: `Strict`

### 1.2 安裝必要依賴
安裝整合模組與 UI 庫。

```bash
# 安裝 Astro 整合
npx astro add react tailwind

# 安裝其他依賴
npm install framer-motion lucide-react clsx tailwind-merge
```

### 1.3 設定 Tailwind CSS
配置 `tailwind.config.mjs` 以符合 PRD 的設計規範 (顏色、字體、圓角)。

- **字體**: 引入 `Playfair Display` (標題) 和 `Cormorant Garamond` (內文)。
- **色彩**: 定義 `neutral` 與 `rose` 色系。
- **圓角**: 定義 `rounded-40px` 等特殊圓角。

## 2. 專案結構規劃

建議的目錄結構：

```
src/
├── components/
│   ├── ui/                 # 通用 UI 元件 (Button, Card...)
│   ├── layout/             # 佈局元件 (Navbar, Footer, Container)
│   ├── home/               # 首頁特定區塊 (Hero, Philosophy, Treatments...)
│   └── icons/              # (如果沒有用 lucide-react 的話)
├── layouts/
│   └── Layout.astro        # 全域佈局 (包含 <head>, SEO, Global Styles)
├── pages/
│   └── index.astro         # 首頁入口
└── styles/
    └── global.css          # 全域樣式 (字體引入)
```

## 3. 開發步驟細節

### 步驟 1: 基礎建設 (Scaffolding)
1.  **字體設定**: 在 `Layout.astro` 或 `global.css` 中引入 Google Fonts。
2.  **全域樣式**: 設定背景色 `#F2F0EB` 與基本字體設定。
3.  **Layout 元件**: 實作 `Layout.astro`，包含 SEO meta tags 與全站容器 (Desktop 帶有圓角陰影的卡片效果)。

### 步驟 2: UI 元件拆解 (Component Decomposition)
將 `doc/code.md` 中的巨大元件拆解為獨立的 React 元件。

1.  **Navbar (React)**
    *   需處理 Desktop/Mobile 不同的呈現。
    *   使用 Framer Motion 處理 Mobile Menu 的展開動畫。
    *   因為有互動，需在 Astro 中使用 `client:load`。

2.  **Hero Section (React)**
    *   實現圖片背景與文字進場動畫 (`animate-slide-up`)。
    *   文字進場使用 `<motion.div>` 搭配 `initial`, `animate`。
    *   懸浮預約選單 (Desktop) 與 sticky bottom button (Mobile)。

3.  **Philosophy Section (Astro/React)**
    *   Zig-Zag 佈局。
    *   圖片的特殊圓角處理與畫中畫效果。

4.  **Treatments Section (Astro/React)**
    *   圓形遮罩圖片。
    *   列表呈現與 Hover 效果。

5.  **Stats/Social Proof (Astro/React)**
    *   雜誌風格排版。
    *   數字滾動效果 (可選，使用 Framer Motion)。

6.  **CTA & Footer (Astro/React)**
    *   非對稱式 CTA 區塊。
    *   簡約 Footer。

### 步驟 3: Framer Motion 動畫整合
將 CSS 動畫 (`animate-slide-up`, `animate-fade-in`) 替換為 Framer Motion。

- **進場動畫**: 使用 `<motion.div initial={{ opacity: 0, y: 20 }} whileInView={{ opacity: 1, y: 0 }} viewport={{ once: true }}>`。
- **互動效果**: Button Hover scale, Image Hover scale。

### 步驟 4: 響應式優化與細節調整
- 確保所有區塊在 Mobile/Desktop 皆符合 PRD 的佈局要求。
- 檢查字體大小 (`text-5xl md:text-8xl`) 與間距 (`p-6 md:p-16`)。
- 實作 Glassmorphism (毛玻璃) 效果。

## 4. 實作順序建議

1.  **Setup**: 專案建置與 Tailwind Config 設定。
2.  **Layout**: 建立 `Layout.astro` 與全域背景容器。
3.  **Navbar**: 優先完成導覽列與手機版選單。
4.  **Hero**: 完成首頁主視覺。
5.  **Sections**: 依序完成各個內容區塊。
6.  **Polish**: 調整動畫參數與細節修飾。

---

此計畫將 `doc/code.md` 的單一 React 檔案重構為更模組化、效能更好的 Astro 架構，同時保留所有視覺設計與動畫需求。
