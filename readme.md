# 蔡易辰 Yi-Chen Cai｜UX Designer · 專案管理 PM · 個人作品集與介紹網站

行動版優先（Mobile-First）的響應式一頁式個人網站，採用**淡藍色系 × 淡粉色系**藝術策展感視覺設計，並整合 **SEO / GEO / AEO 結構化資料**、**深淺色模式切換**、**背景音樂開關**、**置中懸浮聯繫表單（含格式驗證）**，以及 **Google Apps Script（GAS）寫入 Google 試算表**。全站使用原生 HTML / CSS / JavaScript，不依賴任何外部前端函式庫。

---

## 專案亮點與功能說明

1. **淡藍 × 淡粉藝術策展視覺與 RWD 版面**
   - 手機與桌機皆可完整瀏覽、易於閱讀，採用柔和淡藍與淡粉漸層光暈與卡片層次。
   - 支援 **淺色 / 深色雙模式切換**（自動記憶偏好設定，並同步更新 `theme-color`）。
   - 內建 **背景音樂開關**，可自由播放或暫停指定音軌。
   - 形象照／LOGO 區塊採完整自適應顯示，避免裁切。

2. **SEO / GEO / AEO 架構**
   - 具備完整 `<meta>`、Open Graph 社群分享標籤。
   - 內建 JSON-LD 結構化資料（`Person`、`ProfilePage`、`FAQPage`），利於搜尋引擎、問答引擎與生成式 AI 擷取職涯與實戰資訊。
   - 提供可摺疊展開的「常見問答與職涯方向」區塊。

3. **置中懸浮聯繫表單與格式驗證**
   - 點擊右上角或聯絡區的「與我聯繫」後，於畫面正中間彈出懸浮 Modal（支援 `Esc` 鍵與點擊背景關閉）。
   - 「交流主題」包含：`UX 設計師職涯機會`、`專案管理（PM）職涯機會`、`教育／NPO 幕後團隊或課程合作`、`視覺設計／作品集交流`、`其他`。
   - 前端即時與送出前驗證「稱呼」、「聯繫方式（Email／台灣手機／Line ID，含嚴格 Email 格式檢查）」與「交流內容字數」，格式不符時會標示欄位並提示修正。

4. **Google Apps Script（GAS）寫入 Google 試算表**
   - `Code.gs` 頂部宣告 `/** @OnlyCurrentDoc */`，限制腳本僅能存取目前繫結的這份 Google 試算表（最小權限原則）。
   - 透過 `LockService` 避免多人同時送出造成寫入錯亂，並對開頭含 `=、+、-、@` 的文字做前導單引號清理，防範試算表公式注入。
   - 前端以 `URLSearchParams` 搭配 `text/plain;charset=utf-8` 與 `no-cors` 傳送資料，避開自訂標頭觸發的 CORS Preflight 預檢問題。

---

## 檔案結構

```text
.
├── index.html   # 單一完整前端網頁（含 RWD 樣式、SEO/GEO/AEO 結構化資料與原生 JS 互動）
├── Code.gs      # Google Apps Script 後端寫入腳本（含 @OnlyCurrentDoc 與測試函式）
└── README.md    # 專案說明文件
```

---

## 快速使用與部署方式

### 1. 部署靜態網頁（GitHub Pages 或任意靜態主機）
- 將 `index.html` 上傳至 GitHub Repository。
- 在 GitHub 儲存庫的 **Settings > Pages** 啟用 GitHub Pages（選擇部署分支與根目錄 `/`），即可取得公開網址。

### 2. 設定 Google 試算表與 Apps Script（`Code.gs`）
1. 開啟你的目標 **Google 試算表**，點選上方選單的 **擴充功能 > Apps Script**。
2. 將 `Code.gs` 的內容貼入編輯器並儲存。
3. 在編輯器上方函式選單選擇 `testAppendSampleRow` 並點擊 **執行**，完成授權並確認試算表順利建立「聯繫表單紀錄」工作表與寫入測試列。
4. 點選右上角 **部署 > 新增部署作業**（類型選「網頁應用程式」）：
   - **執行身分**：`我`
   - **誰可以存取**：`所有人`
5. 複製產生的 `/exec` 網址，填入 `index.html` 中的 `GAS_WEB_APP_URL` 常數即可啟用表單寫入。
   - 若後續修改 `Code.gs`，請至 **部署 > 管理部署作業 > 編輯（鉛筆圖示） > 版本選「新版本」 > 部署** 使變更生效。

---

## 相關連結

- **設計作品集**：[https://canva.link/esiwkl9i1di66ah](https://canva.link/esiwkl9i1di66ah)
- **Facebook**：[https://www.facebook.com/cai.yi.chen.407405/](https://www.facebook.com/cai.yi.chen.407405/)
- **Instagram**：[https://www.instagram.com/cai.yichen/](https://www.instagram.com/cai.yichen/)
- **LinkedIn**：[https://www.linkedin.com/in/yi-chen-cai/](https://www.linkedin.com/in/yi-chen-cai/)