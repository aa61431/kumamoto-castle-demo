# 櫻花樹模型（KC-01T 試作）

- 來源：Tevy《Cherry Blossom Tree》v1 — https://tevy.dev/models/cherry-blossom-tree
- 授權：CC0 1.0（公眾領域貢獻宣告，https://creativecommons.org/publicdomain/zero/1.0/）。GLB 內的 `asset.copyright` 也寫著 `CC0 1.0, https://tevy.dev`。
- 取得：使用者下載到 `<使用者的素材資料夾>`，2026-11-25 複製進專案，內容未修改。

| 專案內檔名 | 原始檔名 | 大小 | SHA-256 |
|---|---|---|---|
| `cherry-blossom-tree-v1-lod0.glb` | `lod0.glb` | 1,778,124 | `47ca17561d08a92bb61777dcd524657ef94b85be1d0a29980c2dceeae1815482` |
| `cherry-blossom-tree-v1-lod1.glb` | `cherry-blossom-tree-v1-lod1.glb` | 559,696 | `02bffd00e029da46e51c26ba92bff3d97046ea4a02419a9fc68130335e006225` |
| `cherry-blossom-tree-v1-lod2.glb` | `cherry-blossom-tree-v1-lod2.glb` | 167,632 | `76c6ce16b2cd483df97a9a5b6ca56d4af45e83f2d5bdbca9ffb435f0a6c02e7f` |

LOD0 的原始檔名是 `lod0.glb`，複製時改成和另外兩個一致。

三個檔都用了 `EXT_meshopt_compression`、`KHR_mesh_quantization`、`KHR_texture_basisu`（KTX2 貼圖）：

- meshopt 解碼器：three.js addons 內建。
- Basis 轉碼器：從 `three/examples/jsm/libs/basis/` 複製到 `public/libs/basis/`（Apache 2.0，Binomial LLC）。

載入程式在 `src/castle/sakuraModel.ts`，用專案相對路徑 `${BASE_URL}models/sakura-tevy/…`。
