# 橡樹、楓樹模型 LOLIPOP《Oak trees pack》《Maple trees pack》（KC-01W）

城內原本以程式產生圓樹冠的常綠闊葉樹點位（共 176 處），KC-01W 起改用這兩包的模型。

- 作者：LOLIPOP（https://sketchfab.com/lolipop_1707）
- 授權：CC BY 4.0（Creative Commons Attribution，http://creativecommons.org/licenses/by/4.0/）。可商用，必須標示作者。
  - 兩個原始 GLB 的 `asset.extras` 都寫著同樣的作者、來源與授權；本資料夾的兩個檔案保留這些欄位。
- 取得：使用者下載到 `<使用者的素材資料夾>`。

| 包 | 來源 |
|---|---|
| Oak trees pack (17var, LODs, seasons, gameready) | https://sketchfab.com/3d-models/oak-trees-pack-17var-lods-seasons-gameready-a5e4e64f9f1d4089bdcc6170a9333393 |
| Maple trees pack (lowpoly, game ready, LODs) | https://sketchfab.com/3d-models/maple-trees-pack-lowpoly-game-ready-lods-b5d2833c258f4054a01ee2b4ef85adf0 |

## 原始檔

| 檔名 | 大小 | SHA-256 |
|---|---|---|
| `oak_trees_pack_17var_lods_seasons_gameready.glb` | 63,405,656 | `45c831d896ea1829f4a64becaa83a89a802aaba883c1e6c25cb4b0dadb1c4027` |
| `maple_trees_pack_lowpoly_game_ready_lods.glb` | 37,543,112 | `89a7d2ad49428460f292ed98a86e4f5293360e385dedf5c7659d4d687bbe6796` |

## 本資料夾的檔案（從原始檔抽出部分，未重新編碼）

`scripts/kc01w-glb-subset.mjs` 只保留選用品種的 LOD0／1／2 網格，以及它們用到的材質、貼圖與上層節點；頂點與像素都沒有改動。

- 不保留：各品種的看板（Billboard）、棋盤地面、人形比例尺。
- 拿掉頂點屬性 `TANGENT`（材質沒有法線貼圖，用不到）；楓樹另外拿掉沒有材質使用的 `TEXCOORD_2`。

| 檔名 | 內容 | 大小 | SHA-256 |
|---|---|---|---|
| `oak.glb` | Medium oak 001–003、Big oak 001–004；另含包內沒有網格使用的春季葉材質 `Cluster_Mat_Spring_EX` | 15,582,772 | `def1fe84e339039882aba1c914fa3590aae227bcaf898471936e85560f7a474d` |
| `maple.glb` | Acer medium 1–3 | 11,473,720 | `86a10a585f788a41989acb50de1dae6799c646decc1f8b09bdc5579e87f479c5` |

重新產生：

```
node scripts/kc01w-glb-subset.mjs "<使用者的素材資料夾>" public/models/trees-lolipop/oak.glb "^(Medium|Big)_oak_tree__00[1-4]_LOD[012]_" --extra-materials "^Cluster_Mat_Spring_EX$" --drop-attributes TANGENT
node scripts/kc01w-glb-subset.mjs "<使用者的素材資料夾>" public/models/trees-lolipop/maple.glb "^Acer_medium_[123]_LOD[012]_" --drop-attributes TANGENT,TEXCOORD_2
```

## 本專案顯示時的改動（執行時，不改檔案；`src/castle/broadleaf.ts`）

- 葉片：原本是半透明混合（BLEND），改成鏤空（alpha 0.45），雙面。
- 葉片法向：往天空偏 50%，背光面不會發黑（同 KC-01U 的花片做法）。
- 橡樹改用包內的春季葉材質（遊戲季節是春天）。
- 每個品種、每個 LOD 依自己樹幹的根部移到原點。
- 依點位縮放 0.7–1.2 倍，大橡樹會縮得較多。

頁面底部的出處列標示作者、來源與授權。
