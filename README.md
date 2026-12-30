# TRA VIS Final
臺鐵事故與異常事件時空視覺化探索（2023–2025）

課程期末 Demo：36 份官方月報、2,607 筆可取得逐筆紀錄，五個連動 D3.js 視圖。
本網站為單一靜態 HTML，資料與繪圖程式已內嵌，不需要 Node.js、npm、後端或資料庫。

## GitHub Pages 部署
1. 建立獨立 Repository（例如 TRA-VIS-Final），選 Public（確認可公開）。
2. 解壓縮後，將包內 index.html、README.md、THIRD_PARTY_NOTICES.txt 上傳到 Repository 根目錄並 Commit。
3. Repository → Settings → Pages → Build and deployment。
4. Source 選 Deploy from a branch，Branch 選 main，Folder 選 /(root)，Save。
5. 等待部署成功，在 Settings → Pages 查看實際網站網址。
官方說明：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 本機備援
直接用 Chrome 或 Edge 開啟 index.html；也可於資料夾內執行 python -m http.server 8000，
再開啟 http://localhost:8000/ （若需下載官方月報，必須有網路）。

## 驗收
- 首頁摘要 2,607 筆。
- 快速探索 2024 年 4 月：118 筆；選拿掉地震剩 49 筆。
- 2025 年 7 月：98 筆；一般行車事故 4 筆。
- 重設、站間地圖、事件明細均能操作。

## 資料與公開注意
資料來源：臺鐵官方 2023–2025 年行車事故月報及車站資料。事件紀錄數不是事故率。
月報標題總計 2,612 件，逐筆資料 2,607 筆；五筆缺少明細，未自行補造。
公開包不包含原始 PDF、擷取明細、Excel、CSV、處理腳本或其他私人資料。
index.html 仍內嵌展示用事件資料，請於公開前確認所有欄位適合公開，及資料來源使用條件；GitHub Pages 通常對網際網路公開。
D3.js、臺灣輪廓及字型授權見 THIRD_PARTY_NOTICES.txt。
