# 鬼（武士）模型：KhoaMinh「Cyber Samurai」，本專案加骨架與動畫的 v3（KC-ONI-SAMURAI）

- 原作：KhoaMinh「Cyber Samurai」，Sketchfab：https://sketchfab.com/3d-models/cyber-samurai-26ccafaddb2745ceb56ae5cfc65bfed5
- 作者頁：https://sketchfab.com/duongminhkhoa231
- 授權：CC BY 4.0（https://creativecommons.org/licenses/by/4.0/）。
  - 可以再散布、修改、商用，條件是標示作者、作品、授權，並說明有修改。
  - 原檔 GLB 的 `asset.extras` 與 Sketchfab API 都寫明 CC Attribution、可下載。
  - 原檔發布日期：2021-08-02。
- 原始下載：`cyber_samurai.glb`，保存在使用者的素材資料夾（22,953,836 bytes，SHA-256 `1558c832…94fa13`；1024² 貼圖版），本專案未覆蓋。

## 本專案做的修改（標示「已修改」）

- 用 Blender 5.3 加骨架、蒙皮與四段動畫：Idle、Walk（原地 1.0 m/s）、Run（原地 3.3 m/s）、Slash。
  - 流程與數據見 `docs/kc-samurai-anim-01`～`04`。
  - 使用者已於 2026-11-27 目視驗收 v3。
- 袴：
  - 前片權重改為隨大腿；
  - 加兩個修正形狀 `crease_R`、`crease_L`，由各段動畫的 morph weights 驅動。
- 網格、材質、貼圖：沒有改。

## 檔案

| 檔案 | 大小 | SHA-256 | 說明 |
|---|---|---|---|
| `samurai_oni_v3.glb` | 23,356,800 | `7b9975183f18c01c1050db8a0028c86d8a7d2d8a7ab5898a44259ebb0765df1c` | 即 `work/KC-SAMURAI-ANIM-01/Samurai_Animated_v3.glb`（SHA-256 `8549fdb9…ace1`），只在 glTF `asset` 加上 `copyright` 與 `extras`（作者、作品、來源、授權、修改說明），二進位資料不變 |

## 執行時的改動（`src/castle/samuraiOni.ts`，檔案不動）

- 金屬鎧甲加上城內天空的反射（同 KC-SAMURAI-01）。
- 衣料半透明改成鏤空（alpha 0.5）。
- 腳下改用柔和圓形影子，不投進城的陰影貼圖（每格 0.27 m，人影只會糊成一團）。
- 每隻鬼各一份骨架、動畫與修正形狀權重；網格、材質、貼圖共用。

頁面底部 `#credit` 一直標示作者、作品頁與授權連結，並註明本專案加上骨架與動畫、修改袴。
