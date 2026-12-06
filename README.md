# tmp_pages

各類臨時網頁的共用專案，每個網頁獨立放在自己的子目錄中。

儲存庫採底線命名法（snake_case）；`bestie/` 僅存放 BESTie 觀看頁。

| 目錄 | 內容 |
| --- | --- |
| [TransVideo](https://harrylin0312.github.io/tool/bestie/transvideo/) | BESTie 繁體中文字幕播放器已遷至 tool/bestie/transvideo；[舊版備援](bestie/) |
| [biology-player/](biology-player/) | 生物課程影片、繁體中文字幕、學習筆記與測驗 |

在儲存庫根目錄執行 `python3 -m http.server 8765`，再開啟 http://localhost:8765/bestie/ 。

BESTie 新版規範：[TransVideo README](https://github.com/harrylin0312/tool/tree/main/bestie/transvideo)。本 repo 舊版只作備援，不再更新字幕。

## GitHub Pages

- 網頁集合：https://harrylin0312.github.io/tmp_pages/
- 生物課程播放器：https://harrylin0312.github.io/tmp_pages/biology-player/
- BESTie 觀看頁：https://harrylin0312.github.io/tmp_pages/bestie/

透過 GitHub Pages 從 `main` 分支根目錄發布，推送後會自動更新。
