# Lights Out：給台灣觀眾的 F1 觀賽網站

看得懂、跟得上的中文 F1 網站：賽程換算成台灣時間，加上積分榜、正賽回放、進站策略模擬與新手教學。介面可切換中文與英文。

**網站：https://yuchiangko.github.io/lights-out/**

![Lights Out 網站預覽](og-image.png)

## 網站功能

- **賽程**：全年賽程與倒數，一律顯示台灣時間，並提供 2027 賽季行事曆訂閱（iPhone、Mac、Google 日曆）與 .ics 下載。
- **積分榜**：車手與車隊積分，以及每站賽後的積分走勢圖。
- **賽事回顧**：在賽道圖上回放 2026 年正賽，可看名次、車距、圈速、區段時間、輪胎、車手遙測、車隊無線電與文字稿。
- **策略教室**：用動畫模擬 Undercut 與 Overcut，可調整輪胎磨損、虛擬安全車等條件，也能重播真實比賽。
- **車隊與車手**：2026 年 11 支車隊、22 位車手與動力單元介紹。
- **新手入門、規則、術語表、歷年大事紀**：從第一次看 F1 到看懂判罰。

## 使用技術

- **HTML、CSS、原生 JavaScript**：網站主體是單一檔案 `index.html`，不使用框架，也不需要建置。
- **GitHub Pages**：推上 `main` 分支後自動部署。
- **Node.js 腳本**：產生行事曆與賽道輪廓資料，並在比賽時轉送即時資料。
- **Python 與 Whisper**：把車隊無線電錄音轉成英文文字稿。

## 本機預覽

```bash
git clone https://github.com/yuchiangko/lights-out.git
cd lights-out
python3 -m http.server 8000
```

再用瀏覽器開啟 http://localhost:8000 。直接雙擊 `index.html` 也能看，但瀏覽器會擋下 `data/` 裡的檔案，無線電文字稿不會出現。

## 檔案結構

```
lights-out/
├── index.html                  # 網站主頁面（HTML、CSS、JavaScript）
├── calendar/
│   └── f1-2027.ics             # 2027 賽季行事曆
├── data/
│   ├── radioTranscripts.json   # 車隊無線電文字稿
│   ├── trackOutlines.json      # 各賽道輪廓
│   └── liveEndpoint.json       # 直播模式的連線位址
└── scripts/
    ├── buildCalendar.mjs       # 產生行事曆檔
    ├── buildTrackOutlines.mjs  # 產生賽道輪廓資料
    ├── liveRelay.mjs           # 比賽時轉送即時資料
    ├── makeTestRecording.mjs   # 產生直播模式的測試資料
    ├── radioWorker.py          # 即時轉錄無線電（由 liveRelay.mjs 啟動）
    └── transcribeRadio.py      # 賽後轉錄無線電
```

## 資料來源

- 賽事回放：[OpenF1](https://openf1.org)
- 積分與賽果：[Jolpica F1 API](https://github.com/jolpica/jolpica-f1)
- 賽道線路：[bacinger/f1-circuits](https://github.com/bacinger/f1-circuits)（MIT）
- 維修區路線：© [OpenStreetMap 貢獻者](https://www.openstreetmap.org/copyright)（ODbL）
- 照片：[維基共享資源](https://commons.wikimedia.org/)，作者與授權清單列在網站頁尾

無線電文字稿由語音辨識自動產生，可能有誤。

## 聲明

本站為非官方愛好者網站，與 Formula 1 及各車隊無關。相關名稱與標誌為各權利人所有。
