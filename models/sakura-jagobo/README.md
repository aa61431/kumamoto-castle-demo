# 櫻花樹模型 Jagobo《Cherry Blossom Trees》（KC-01U 選樣）

- 作者：Jagobo（https://sketchfab.com/Jagobo）
- 來源：https://sketchfab.com/3d-models/cherry-blossom-trees-f69be55d2e4f4f73b568ebb185bd8496
- 授權：CC BY 4.0（Creative Commons Attribution，http://creativecommons.org/licenses/by/4.0/）。可商用，必須標示作者。
  - GLB 內 `asset.extras` 也寫著同樣的作者、來源與授權。
- 發布：2023-07-22（Sketchfab API `publishedAt`）。
- 作者說明：內含「three cherry blossom trees in various sizes」（三棵大小不同的櫻花），幾何由 florasynth.com 產生。
  - Sketchfab 標示 156,838 面、110,342 頂點。
- 取得：使用者下載到 `<使用者的素材資料夾>`，2026-11-26 複製進專案，檔案內容未修改。

| 檔名 | 大小 | SHA-256 |
|---|---|---|
| `cherry_blossom_trees.glb` | 18,103,428 | `247b961b973ce4411ef6ef0f3dee3f4a3cac47b1e67be8a70d4dba21ff96d6b3` |

## 本專案顯示時的改動（執行時，不改檔案）

程式在 `src/castle/sakuraSample.ts`：

- 依空間位置把檔內的網格分成三棵樹。檔內沒有地面或背景網格。
- 單位當作 10 cm（大樹 9.75 m），三棵的相對大小不變。
- 花瓣材質：原本是半透明混合（BLEND），改成鏤空（alpha 0.5）。
- 鏤空門檻依 mip 層級提高，讓遠看時花瓣比例不流失。
- 花片法向往天空偏 60%，並加少量花瓣自發光，和城內其他櫻花的打光一致。
- 網址加 `&raw=1` 可看未重新打光的原材質（仍為鏤空）。

頁面底部的出處列標示作者與授權。KC-01U 只在選樣網址標示；KC-01V 起，正式頁面也一直標示。

## KC-01V：全城使用（B、C、D）

從 KC-01V 起，正式遊戲頁的櫻花除 A（Tevy）外，都用這三棵。程式在 `src/castle/sakuraKinds.ts`，執行時另外產生中景、遠景兩級，檔案本身不改：

- **樹幹與枝條：** 用 meshoptimizer 簡化。
  - B、C：中景 30%、遠景 7% 的三角形。
  - D：中景 30%、遠景 15%（保留斜幹）。
- **花片：** 抽留一部分，每片放大 1/√保留比，總花瓣面積不變。
  - 中景留 40%，遠景留 13–16%。
- **很遠時（mip 第 7–8.5 層以後）：**
  - 鏤空改成依 alpha 機率保留，花冠由重疊的花片自然填滿；
  - 顏色除以 alpha：貼圖的透明處是黑色，縮小後顏色會變暗紅。
