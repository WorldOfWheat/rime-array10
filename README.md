# 行列 10 Rime 方案

**行列 10** 是一種只需要 `0`～`9` 十個數字鍵即可輸入中文的輸入法。由於行列 10 過往僅有 gcin 與萊姆輸入法可用，而萊姆輸入法已停止開發，因此本專案提供了一個基於 [Rime](https://rime.im/) 引擎的行列 10 輸入方案。

本方案主要設計給手機使用，目前針對 Android 上的 [Trime（同文輸入法）](https://github.com/osfans/trime) 進行了完整配置。也歡迎協助移植到其他平台。

## 功能特色

- 以 `0`～`9` 數字鍵輸入行列 10 編碼，並支援空白鍵、刪除鍵與方向鍵。
- 內建行列 10、字母、數字與符號四種鍵盤，可直接於鍵盤上切換。
- 主鍵盤支援長按快捷動作，例如剪下、複製、貼上、復原、重做、全選與輸入全形標點。
- 支援候選字選取、繁簡轉換與重複字過濾。
- 包含多種配色主題，以及可切換的符號／表情／顏文字等「液態鍵盤」分頁。
- 提供完整行列 10 碼表，包含符號與多碼候選。

## 系統需求

- Android 裝置
- [Trime（同文輸入法）](https://github.com/osfans/trime) **3.0 或更新版本**

> 本專案的 Trime 設定已升級為 `config_version: "3.0"`，舊版 Trime 可能無法正確載入鍵盤與樣式設定。

## 檔案說明

| 檔案 | 用途 |
| --- | --- |
| `array10.schema.yaml` | Rime 方案定義，包含輸入引擎、組件與拼字設定（字母表為 `1234567890`） |
| `array10.dict.yaml` | 行列 10 碼表，提供字詞與其對應的數字編碼 |
| `array10.trime.yaml` | Trime 的鍵盤、按鍵、配色與液態鍵盤設定 |
| `LICENSE` | 本專案授權條款（MIT License） |

## 安裝方式

1. 安裝 [Trime（同文輸入法）](https://github.com/osfans/trime)。
2. 找到 Trime 使用的 `rime` 資料夾（可於 Trime 設定中查看使用者資料夾）。
3. 將以下檔案複製到 `rime` 資料夾中：
   - `array10.schema.yaml`
   - `array10.dict.yaml`
   - `array10.trime.yaml`
4. 開啟 Trime 設定，於「方案（Schemata）」中啟用「行列 10」。
5. 於「主題與配色（Theme & Color/Themes）」中啟用並選擇本方案提供的主題／配色。
6. 重新部署 Trime（或在輸入法選單中選擇「部署」），即可開始使用。

若 Trime 的 `Schemata` 中仍找不到「行列 10」，請先重新部署；若專案中有提供 `build` 資料夾，也可將其連同上述檔案一併複製到 `rime` 資料夾後再部署一次。

## 鍵盤使用說明

### 行列 10 主鍵盤

主鍵盤為 4 列配置，使用數字鍵輸入行列 10 碼：

- 第一列：`字母`、`1`、`2`、`3`、`退格`
- 第二列：`空白`、`4`、`5`、`6`、`空白`
- 第三列：`數字`、`7`、`8`、`9`、`刪除`
- 第四列：`符號`、`←`、`0`、`→`、`Enter`

長按數字鍵可執行快捷功能：

| 按鍵 | 長按功能 | 按鍵 | 長按功能 |
| --- | --- | --- | --- |
| `1` | 剪下 | `2` | 複製 |
| `3` | 貼上 | `4` | 復原 |
| `5` | 全選 | `6` | 重做 |
| `7` | 輸入 `？` | `8` | 輸入 `，` |
| `9` | 輸入 `。` | `0` | 輸入 `！` |

### 切換鍵盤與功能鍵

- 點選左下角「字母」鍵可切換至英文 QWERTY 鍵盤。
- 點選「數字」鍵可切換至數字／計算機式鍵盤。
- 點選「符號」鍵可切換至標點與符號鍵盤。
- 各鍵盤均可透過對應的切換鍵返回行列 10 主鍵盤。
- 字母鍵盤的 `h`、`j`、`k`、`l` 可長按作為方向鍵使用；`a`、`z`、`x`、`c`、`v` 等鍵亦提供全選、復原、剪下、複製與貼上等長按功能。
- 符號鍵盤中的「更多」鍵可開啟液態鍵盤，使用符號表、表情、顏文字、拼音、注音、假名、希臘文、俄文等分類符號。

## 自訂鍵盤配置

建議僅修改 `array10.trime.yaml` 來調整鍵盤配置、按鍵動作、配色與樣式，修改方式可參考 [Trime 官方文件](https://github.com/osfans/trime/wiki)。修改後請於 Trime 中重新部署設定。

## 常見問題

### 找不到「行列 10」方案

確認三個 `array10.*` 檔案皆已放入正確的 `rime` 使用者資料夾，並於 Trime 中重新部署。若仍無法顯示，檢查 Trime 版本是否為 3.0 以上。

### 鍵盤配置沒有生效

確認已於「主題與配色」中選擇本方案的主題／配色並重新部署；部分設定可能需要重新啟動 Trime。

### 我的平台不是 Android

本專案目前僅針對 Trime 進行配置。若要在其他 Rime 前端（如桌面版 Rime）使用，至少需要 `array10.schema.yaml` 與 `array10.dict.yaml`，鍵盤配置則需依平台另行調整，歡迎提交移植。

## 貢獻

歡迎回報問題、提供建議或協助移植到其他平台。回報問題時，請盡量提供 Trime 版本、Android 版本與重現步驟，以便排查。

## 授權

本專案採用 [MIT License](LICENSE) 授權。

## 特別感謝

- 行列輸入法發明人：廖明德先生
- 行列 10 碼表：[gontera/array10](https://github.com/gontera/array10)

## 參考資料

- [rime-array](https://github.com/rime/rime-array)
- [Rime 官方文件](https://github.com/rime/home/wiki/)
- [Trime 官方文件](https://github.com/osfans/trime/wiki)
- [Android 上的 RIME 输入法 trime 同文输入法使用](https://einverne.github.io/post/2021/04/use-trime-input-method-rime-on-android.html)
- [关于以数字键小键盘为输入方式的纵横码配置 #718](https://github.com/rime/home/discussions/718)
- [預設鍵盤檔 trime 3.2.14 只剩注音](https://github.com/oniondelta/Onion_Trime_Files/issues/1)
