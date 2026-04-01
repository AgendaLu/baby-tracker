# 🌱 寶寶發展追蹤 Baby Development Tracker

根據職能治療領域的兒童發展篩檢里程碑，依照寶寶實際月齡與週數，顯示個人化的發展任務清單。

**[👉 線上 Demo](https://your-username.github.io/baby-tracker)**

---

## 功能

- 輸入寶寶姓名與出生日期，自動計算**月齡 + 週數**
- 依目前月齡顯示**五大領域發展任務清單**（粗動作、精細動作、語言溝通、認知感知、社會情緒）
- **勾選已觀察到的行為**，記錄存於瀏覽器 `localStorage`，重開仍保留
- 顯示 0–24 個月發展進度條及距下一階段倒數天數
- 預覽接下來的里程碑
- 特定月齡自動顯示警示指標

## 資料範圍

涵蓋 0–24 個月，分為 10 個發展階段，參考來源：
- Denver Developmental Screening Test II（DDST-II）
- 台灣嬰幼兒綜合發展測驗（CDIIT）
- 美國職能治療學會（AOTA）兒童發展指引

> ⚠️ 本工具供觀察參考，不取代專業醫療評估。若有發展疑慮，請諮詢兒童職能治療師或發展兒科醫師。

---

## 使用方式

### 方法一：直接下載

下載 `index.html`，用任意瀏覽器打開即可，**不需要伺服器或網路連線**。

### 方法二：GitHub Pages 部署

```bash
git clone https://github.com/your-username/baby-tracker.git
cd baby-tracker
# 推上 GitHub 後至 Settings → Pages → 選擇 main branch → Save
```

部署後即可透過 `https://your-username.github.io/baby-tracker` 分享給家人使用。

---

## 技術細節

- 純靜態 HTML / CSS / JavaScript，零依賴（字型透過 Google Fonts CDN 載入）
- 資料儲存使用瀏覽器 `localStorage`，不上傳任何資料
- 支援多個寶寶（切換資料後各自保留獨立的勾選記錄）

## License

MIT
