# 臺鐵公司安全教育訓練資料庫

互動式員工安全教育訓練教材庫，採黑板粉筆風格 UI，整合教學簡報、互動遊戲、形成性評量與單元影片總覽。多單元持續擴充中。

🔗 **線上 Demo**：https://rontina121.github.io/safety-training/

---

## 教學單元

| 單元 | 主題 | 上架日期 | 狀態 |
|---|---|---|---|
| Unit 01 | 公司政策與安全管理 | 2026/5/8 | 已上線 |
| Unit 02+ | 待補 | — | 規劃中 |

---

## 功能特色

### 上層導覽（`index.html`）
- 教學單元卡片總覽
- 已上線單元 hover 上抬效果與快速跳轉

### 單元儀表板（`dashboard-unitNN.html`）
- **教學重點導覽列**：sticky 固定，捲動時自動高亮目前位置
- **簡報輪播**：每個重點 1 組，左右箭頭、圓點、計數器、鍵盤左右切換
- **互動遊戲（詞卡分類拖曳）**：每個 KP 一套不同主題
- **形成性評量**：每重點 3 題單選，含即時對錯回饋與顯示解答
- **單元影片總覽**：YouTube 嵌入
- **左側畫筆面板**：6 色粉筆 + 粗細調整 + 橡皮 + 清除（展開即啟動）
- **右側工具卡**：
  - 抽籤（名單 / 座號兩模式 + 滾動動畫 + 粉塵特效）
  - 計時器（1/3/5/10 分預設 + 倒數最後 10 秒閃紅）

---

## 技術棧

純 HTML + CSS + Vanilla JavaScript，無建置流程、無相依套件。

- HTML5 Drag and Drop API（互動遊戲）
- CSS Grid / Flex（自適應排版）
- Canvas 2D（畫筆繪圖）
- Google Fonts（Caveat + Noto Sans TC）

---

## 專案結構

```
safety-training/
├── index.html                   主入口（教學單元總覽）
├── dashboard-unit01.html        第一單元：公司政策與安全管理
├── slides_images_unit01/        Unit 01 簡報截圖（slide_001 ~ slide_013.jpg）
├── trc_logo.png                 臺鐵公司商標
├── README.md
└── .gitignore
```

未來新單元會以同樣模式擴充：`dashboard-unitNN.html` + `slides_images_unitNN/`。

---

## 本機開發 / 預覽

⚠️ **請勿直接雙擊 html 檔開啟**（`file://` 協定會導致 YouTube 嵌入失敗，錯誤 153）。

請以 local server 啟動：

```bash
# Python 內建 server
python -m http.server 8000
```

開啟瀏覽器訪問 `http://localhost:8000/`。

---

## GitHub Pages 部署

1. Repo Settings → Pages
2. Source 選擇 `main` 分支 / 根目錄
3. 等待部署完成後即可訪問

---

## 授權與素材說明

- 教材內容（簡報、評量題目、資訊圖表、商標等）已取得臺鐵公司授權使用，僅供員工教育訓練。
- 程式碼骨架部分：MIT License。
</content>
</invoke>