## 👋 Hi, I'm Icy Hu | Product & Market Analyst

🎯 **Connecting Data Insights with User Pain Points & Business Execution**

我是一位兼具**數據分析實戰力**與**市場業務敏感度**的跨界實踐者。非傳統技術科班出身，擁有 **Account Executive (AE)**、**Content Marketing** 與**跨界專案營運**的第一線背景，擅長從真實業務場景中發現痛點，並透過數據工具與產品思維將解決方案落地。

目前專注於**產品分析（Product Analytics）**、**市場洞察（Market Research）與數據驅動決策**，能夠獨立完成從「痛點調研 ➔ 數據清洗與建模 ➔ 產品原型部署 / 商業可行性驗證」的完整閉環。

> 作品開發方式：由我主導產品方向、數據規則設計與實測驗收，程式開發結合 AI 協作完成。

---

## 🛠️ Tech Stack & Core Competencies

### 📊 Data & Analytics

**Python** | **SQL** | **Tableau** | **Excel** | **Streamlit**

- **Data Pipeline & Analysis:** 探索性數據分析 (EDA) | 數據清洗與型態控制 | 進階 SQL 關聯查詢 | 金融與複利量化建模 (`Pandas` / `NumPy`)
- **Automation & AI Integration:** 自動化排程 (`GitHub Actions`) | LLM API 串接與容錯機制 (Fallback) | 非結構化 PDF 文本解析 (`pypdf`)

### 💡 Product & Market Insights

- **0-to-1 Product Ideation:** 市場痛點分析 | 商業可行性評估 (Business Feasibility) | 單元經濟與成本控管模型
- **User Research & QA:** UX 用戶訪談指南 (SOP) | 滿意度指標 (CSAT) 拆解 | UAT 用戶驗收測試計畫與測試案例設計
- **Business & Communication:** 客戶需求挖掘 (AE) | 內容行銷與受眾洞察 (Content Marketing) | 跨部門與外部利益相關者協作

---

## 🚀 Portfolio & Featured Projects

### 1️⃣ Data Products & Financial/Insurance Tools（數據產品與商業工具）

| 專案名稱 | 核心解決痛點與商業價值 | 技術棧 | 連結 |
| --- | --- | --- | --- |
| **HK MPF Performance & Portfolio Analyzer**（香港強積金績效與組合分析器） | 解決香港強積金數據分散與高管理費（FER）痛點。內建 11 家受託人、446 隻成分基金數據，提供跨受託人複利模擬、一鍵投資組合再平衡計算及四象限同儕透視。 | `Python` `Pandas` `NumPy` `Streamlit` `Plotly` | [🌐 Live App](https://hk-mpf-analyzer.streamlit.app/) \| [📂 Repo](https://github.com/icybbin/hk-mpf-analyzer) |
| **Medical Insurance Comparator**（香港醫療險保單 PDF 對比工具） | 針對保險從業人員比對保單條款繁瑣的痛點，自動提取 PDF「保障利益表」並生成 14 大核心維度對比表（附原文頁碼標註），支援即時 HTML 報告匯出與快取加速。 | `Python` `Streamlit` `pypdf` `OpenRouter API` | [🌐 Live App](https://hk-medical-compare.streamlit.app/) \| [📂 Repo](https://github.com/icybbin/medical-insurance-comparator) |
| **FIND MOVIE — 找片推薦工具** | 面向香港市場的電影推薦網站，整合 IMDb、TMDB、豆瓣公開數據共 57,484 部電影；以數據規則（心情、時間、類別、地區、語言、評分加權）配對，不用即時 AI 分析。主導嚴格 Cult 定義、港台中譯名分工與官方海報標準，設每月自動更新。 | `JavaScript` `Python` `GitHub Pages` `GitHub Actions` | [🌐 Live App](https://icybbin.github.io/select_movie_tool/) \| [📂 Repo](https://github.com/icybbin/select_movie_tool) |

---

### 2️⃣ 0-to-1 Product Ideation & Validation（產品孵化與商業驗證）

#### 🧠 [Mindust (碎碎念) — 0 到 1 產品概念孵化與商業驗證專案](https://github.com/icybbin/Product-Ideation)

- **專案定位：** 面向非線性思維創作者的輕量化靈感捕捉畫布（研發啟動前全流程需求與驗證基準設計）。
- **核心產出：**
  - **商業可行性報告 (`Business Feasibility Report`)：** 拆解市場結構性痛點，制定三階段產品路線圖（Roadmap）與 Go/No-Go 指標，設計 Freemium 與終身制定價及 AI 成本控管模型。
  - **用戶研究與品質驗證 (`UX SOP & UAT`)：** 撰寫標準化 UX 訪談指南、UAT 測試計畫與 15 項核心測試案例（CSV），確保產品體驗與商業邏輯閉環。

---

### 3️⃣ Data Analytics & Automation（數據分析與自動化管線）

#### 🩺 [Medical Appointment Data Analytics Project (醫療預約不赴約分析)](https://github.com/icybbin/Medical_appointment)

- **分析目標：** 透過 110,521 筆歷史就診數據，挖掘患者「不赴約 (No-show)」的核心影響因子與行為趨勢。
- **執行架構：** 使用 `Python (Pandas)` 進行數據清洗與防錯處理 ➔ 透過 `SQL` 關聯查詢年齡、預約週期與簡訊通知（SMS）的赴約率差異 ➔ 以 `Tableau` 建構互動式商業洞察儀表板。

#### 📈 [Daily US Stocks & ETFs News Bot (美股與 ETF 自動化情報簡報)](https://github.com/icybbin/Daily_US_Stocks_ETFs_News_Bot)

- **解決痛點：** 解決每日財經資訊過載問題，自動抓取大盤指數與科技股行情、計算 5 日/20 日均線多空趨勢並繪製 30 日走勢圖。
- **自動化架構：** 結合 `yfinance`、`Matplotlib` 與多模型 AI 輪詢機制，透過 `GitHub Actions` 實現零伺服器定時排程，每日自動發送響應式 HTML 簡報至信箱。

---

## 📫 Connect with me

- 💼 **LinkedIn:** [www.linkedin.com/in/icy-hu-7bb28928b](https://www.linkedin.com/in/icy-hu-7bb28928b)
- 📧 **Email:** icyhu0525@gmail.com / hubingqing@163.com
- 💬 **Let's chat about:** Data Analytics, Growth Marketing, or Social Impact Projects!
