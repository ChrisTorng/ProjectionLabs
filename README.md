# ProjectionLabs

![Project preview](docs/project-preview.webp)

瀏覽器內的投影效果實驗室：歌詞、背景、換場、音樂動態與互動式 3D。可在一致的文字／舞台上比較不同技法。

[網站入口](https://christorng.idv.tw/ProjectionLabs/)

## 所有實驗室入口

| 實驗室 | 線上入口 | 原始碼入口 | 簡介 |
| --- | --- | --- | --- |
| 動態編排與轉場 | [開啟](https://christorng.idv.tw/ProjectionLabs/kinetic-slides/) | [kinetic-slides/](kinetic-slides/) | 60 種動態編排與轉場案例。 |
| 連續 3D 世界換場 | [開啟](https://christorng.idv.tw/ProjectionLabs/interactive-worlds/) | [interactive-worlds/](interactive-worlds/) | 四種連續 3D 場景、五頁歌詞與事件、環形轉場、反向與自動循環、離線 HTML 匯出。 |
| 動態效果組合室 | [開啟](https://christorng.idv.tw/ProjectionLabs/composer/) | [composer/](composer/) |  Motion Composer：七個獨立圖層、65 種非空效果、10 組預設、四種頁面排列／接力模式；三頁可編輯內容與完整播放器 HTML 匯出。 |
| HTML-in-Canvas 原生實驗室 | [開啟](https://christorng.idv.tw/ProjectionLabs/html-in-canvas/) | [html-in-canvas/](html-in-canvas/) | 7 個獨立場景：真實 HTML 排版、表單互動、2D 多層特效、卡片動畫、WebGL 原生 HTML 紋理、事件式重繪與 16:9 投影。偵測 Origin Trial 並區分原生/替代模式。 |
| 新世代 CSS 技術實驗室 | [開啟](https://christorng.idv.tw/ProjectionLabs/new-css/) | [new-css/](new-css/) | 17 個獨立案例，涵蓋 Chromium 2025–2026 已推出的新 CSS 與效能最佳實務。可切換傳統／新 CSS、複製程式碼、匯出單檔 HTML，並觀察前景影格間隔與長任務。 |
| Web Motion Atlas | [開啟](https://christorng.idv.tw/ProjectionLabs/motion-atlas/) | [motion-atlas/](motion-atlas/) |  48 種 CSS 單效果圖鑑，含強度／技術分類、收藏、時間軸、互動及捲動效果、能力偵測與獨立 HTML 下載。 |
| 音樂動態實驗室 | [開啟](https://christorng.idv.tw/ProjectionLabs/music-motion/) | [music-motion/](music-motion/) | 七類、64 種非空效果及 12 組預設。以音量、頻段、節奏控制 Canvas 背景、文字、光影與換頁；支援示範音樂、本機檔案、麥克風與無聲模擬。 |
| 光的筆跡／詩歌手繪 | [開啟](https://christorng.idv.tw/ProjectionLabs/ink-song/) | [ink-song/](ink-song/) |  80 秒、六段落的 SVG 詩歌播放器：逐筆落筆、色塊累積、場景延續、循環擦除，支援歌詞編輯、節拍音與繪畫／快轉倍率。 |
| 歌詞文字效果 | [開啟](https://christorng.idv.tw/ProjectionLabs/lyrics/) | [lyrics/](lyrics/) | 48 種效果：低調呼吸、遮罩揭露、逐字動畫、光與材質、立體變形、誇張特效。 |
| 逐字節拍同步 | [開啟](https://christorng.idv.tw/ProjectionLabs/lyrics-beat-sync/) | [lyrics-beat-sync/](lyrics-beat-sync/) | 104 BPM 多種節奏示範、28 個獨立效果、11 組預設，WebVTT 優先、ASS 相容的單檔逐字時間匯入匯出，支援休止、長音與估算提示。 |
| 投影片轉場 | [開啟](https://christorng.idv.tw/ProjectionLabs/transitions/) | [transitions/](transitions/) | 24 種效果：淡化、推移、遮罩揭露、立體翻頁與彈性換頁；以兩張投影片展示真正的前後交接。 |
| 動態背景 | [開啟](https://christorng.idv.tw/ProjectionLabs/backgrounds/) | [backgrounds/](backgrounds/) | 24 種效果：柔光、色彩流動、幾何圖樣與抽象舞台；文字保留在前景。 |

共 **12 個的獨立子目錄頁面**。上面四個入口來自既有成品，下面三個分項工作台另提供 **96 種效果**。不同實驗室的技法有重疊，各頁的數量代表該頁可選效果，不將它們相加宣稱為不重複的效果總數。

## 使用與開發

開啟各實驗室，調整效果、文字與參數；各頁支援的預覽及匯出方式以該頁為準。使用靜態 HTTP 伺服器於本機預覽；建議 Chromium，依功能偵測顯示支援狀態。HTML-in-Canvas 是實驗性 API，需要對應瀏覽器支援或 Origin Trial，不支援時使用替代模式。

[MIT License](LICENSE)。
