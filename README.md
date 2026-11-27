# 熊本城《時空逃亡》展示版

用瀏覽器開啟就能玩，不用安裝，也不用帳號。

- 網址：https://aa61431.github.io/kumamoto-castle-demo/
- 版本：`077cbbd 2026-11-27 15:54Z`（同樣記在 `version.json`）

## 需要什麼

- 電腦版 Chrome 或 Edge（支援 WebGPU；不支援時改用 WebGL2）。
- 鍵盤和滑鼠。
- 第一次開啟約下載 70 MB，之後由瀏覽器快取。
- 筆電：若瀏覽器用的是內建顯示晶片，請在 Windows「設定 → 系統 → 顯示器 → 圖形」把瀏覽器設為「高效能」。

## 畫質

- 位置：右上角面板（按鈕「開始鬼抓人」下方）的「畫質」選單。
- 選項：自動（預設）／流暢／標準／高畫質。瀏覽器會記住你的選擇。
- 自動會依實際幀時間調整。先降遠景樹木的細節，再降 3D 解析度；小地圖和文字不受影響。
- 流暢的抗鋸齒在重新整理後才會套用。

## 效能測試

- `perftest.html`：一鍵跑同一段路線三次，比較修改前、修改後・高畫質、修改後・自動，結果可以複製。

## 操作

| 按鍵 | 動作 |
|---|---|
| 點一下畫面 | 開始用滑鼠轉頭（不用按住）；Esc 叫回游標 |
| W／A／S／D | 走 |
| Shift | 衝刺 |
| C | 蹲 |
| M | 地圖 |
| B | 開始鬼抓人：鬼數到 8 之後開始找人 |
| R | 這一局重來 |
| N | 回到自由探索 |

- 打開網頁時是自由探索，城裡沒有鬼。
- 按 B 開局後，鬼（武士）會巡邏；發現你就跑過來。
- 撿到信物，鬼會多一隻。

## 出處與授權

地形與建物（現況資料，只用來定位與比例，不是 1608 年的復原）：

- 標高：國土地理院 標高タイル（DEM1A／DEM5A／DEM10B），國土地理院コンテンツ利用規約。出典：國土地理院。
- © OpenStreetMap contributors，ODbL 1.0（https://opendatacommons.org/licenses/odbl/1-0/）。
  - `data/features.json`、`data/plants.json`、`data/walls.json` 由 OpenStreetMap 資料整理而成，依 ODbL 1.0 提供。
- 國土交通省 Project PLATEAU 熊本市 2022（3D 都市模型），公共資料利用規約 PDL1.0。加工して作成。

3D 模型：

- 鬼（武士）：KhoaMinh「Cyber Samurai」
  - 模型頁：https://sketchfab.com/3d-models/cyber-samurai-26ccafaddb2745ceb56ae5cfc65bfed5
  - 授權：CC BY 4.0（https://creativecommons.org/licenses/by/4.0/）
  - **已修改**：加上骨架與動畫（待機、走、跑、揮刀），修改袴的權重並加修正形狀。
- 櫻花樹（入口）：Tevy「Cherry Blossom Tree」
  - 模型頁：https://tevy.dev/models/cherry-blossom-tree
  - 授權：CC0 1.0
- 櫻花樹：Jagobo「Cherry Blossom Trees」
  - 模型頁：https://sketchfab.com/3d-models/cherry-blossom-trees-f69be55d2e4f4f73b568ebb185bd8496
  - 授權：CC BY 4.0
  - 執行時：花瓣改為鏤空、重新打光。
- 橡樹、楓樹：LOLIPOP
  - 「Oak trees pack (17var, LODs, seasons, gameready)」：https://sketchfab.com/3d-models/oak-trees-pack-17var-lods-seasons-gameready-a5e4e64f9f1d4089bdcc6170a9333393
  - 「Maple trees pack (lowpoly, game ready, LODs)」：https://sketchfab.com/3d-models/maple-trees-pack-lowpoly-game-ready-lods-b5d2833c258f4054a01ee2b4ef85adf0
  - 授權：CC BY 4.0
  - 已修改：只抽出部分品種。

各模型的檔案大小、SHA-256 與修改內容，見 `models/*/README.md`。

程式庫：three.js（MIT）、camera-controls（MIT）、Basis Universal 轉碼器（Apache 2.0）。授權全文見 `THIRD-PARTY-NOTICES.txt`。

城郭建物的細部是程式依日本城郭的類型產生，不是任何人的模型或圖面。官方實景照片沒有收進這個展示版。
