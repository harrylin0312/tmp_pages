# BESTie 繁體中文字幕觀看頁

四部影片共用同一個播放器。可從頁首或播放器齒輪選片，手機橫屏也可切換。影片透過原始 YouTube 播放器播放，本專案保存字幕與網頁程式。

| 影片 | 對照字幕 | 目前中文字幕來源 |
| --- | --- | --- |
| [SBS 電台訪談](https://harrylin0312.github.io/tmp_pages/bestie/) | 韓文 | 727 段。主要以韓語原音另行辨識、翻譯與校訂。製作期間曾取得 YouTube 自動字幕，現存紀錄不足以排除部分段落曾使用。 |
| [《밥묵자》聚餐特輯](https://harrylin0312.github.io/tmp_pages/bestie/?episode=potluck) | 英文 | 783 段。以原片上傳者提供的英文字幕及時間碼翻譯，並局部校訂。 |
| [《You Quiz》朴貞秀與 BESTie](https://harrylin0312.github.io/tmp_pages/bestie/?episode=you-quiz) | 韓文 | 474 段。從韓語原音用本機 Whisper 另行轉錄及對時，再翻譯為繁體中文。已校訂人名及片尾，尚未逐句聽校。 |
| [宋多惠日常](https://harrylin0312.github.io/tmp_pages/bestie/?episode=dahye-vlog) | 韓文 | 448 段。原有 310 段依上傳者的韓文字幕製作，另從全片原音轉錄比對後補譯 138 段。模型辨識不清的句子與未翻譯歌詞可能仍有空白。 |

## 字幕製作與發布流程

翻譯與校對請參閱 [《You Quiz》人名與術語對照表](translation_reference.md)。

1. **確認來源。** 可採用上傳者提供、經確認為人工製作的字幕。若只有 YouTube 自動字幕或自動翻譯，或無法確認字幕來源，從原始音訊另行轉錄並建立時間碼。YouTube 自動字幕與自動翻譯不得作為底稿、時間軸或補缺來源。
2. **校對底稿。** 自行轉錄可用語音辨識起稿，再對照原音校正。特別核對人名、團名、節目名、歌曲名、重疊對話和辨識不清的段落。聽不清的地方如實標示。
3. **翻譯與驗收。** 將對話翻成繁體中文並保留對照文字。檢查全片時間碼、漏段、未翻譯原句和片尾，依原音核對容易誤譯的段落。記錄實際來源與校對程度。
4. **加入播放器。** 將字幕 JSON 放入 `bestie/`，在 `app.js` 登記影片 ID、片長、對照語言與字幕檔，並在 `index.html` 更新頁首與齒輪選片入口。觀看進度按影片 ID 分開儲存。
5. **測試與發布。** 在專案根目錄執行 `node --test bestie/*.test.cjs`。檢查選片、字幕同步、語言切換及續播，再推送到 `main`。確認 GitHub Pages 已載入新版入口及字幕檔。

## 播放與續播

- 同一瀏覽器會各自記住每部影片的觀看進度，播完會清除該部進度。
- 點一下畫面可顯示或隱藏控制列。左右雙擊各倒退或快轉 5 秒，暫停時跳轉會維持暫停。
- 支援原文對照、字幕大小與時間微調、播放速度、逐字稿搜尋跳轉及繁中 SRT 下載。
- 橫屏維持 16:9 置中。支援瀏覽器全螢幕，也提供全視窗備援。
- 自訂控制列的齒輪可切到 YouTube 原生畫質選單。YouTube 跳轉時可能短暫顯示原生控制列。
- 鍵盤可用空白鍵或 K 播放／暫停、左右方向鍵跳轉、F 切換全螢幕。

## 本機執行與檔案

在儲存庫根目錄執行 `python3 -m http.server 8765`，開啟 `http://localhost:8765/bestie/`。播放影片需連線至 YouTube。

| 檔案 | 用途 |
| --- | --- |
| `index.html`、`style.css`、`app.js` | 共用頁面、樣式、影片設定與播放器 |
| `player-gestures.js`、`video-layout.js` | 觸控手勢與橫屏布局 |
| `subtitles.json` | 電台訪談字幕 |
| `potluck-subtitles.json` | 聚餐特輯字幕 |
| `you-quiz-subtitles.json` | 《You Quiz》字幕 |
| `dahye-vlog-subtitles.json` | 宋多惠日常字幕 |
