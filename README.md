# 軟軟-POE2查價器（SoftPoE2-Price）

Path of Exile 2 繁中查價與攻略懸浮窗。在遊戲裡游標移到物品上按 Ctrl + D，市場價直接出現在旁邊。

## 安裝

1. 到 [Releases](https://github.com/SofterTW/SoftPoE2-Price/releases/latest) 下載 `SoftPoE2-Price-Setup-<版本>.exe`，其他檔案不用下載。
2. 執行它。安裝檔沒有數位簽章，Windows 可能跳藍色警告：按「其他資訊 › 仍要執行」。
3. 遊戲用無邊框或視窗模式。

之後會自動更新：程式新版在關閉程式時安裝，攻略、倉庫位置和市價過濾器會直接換上。可以在「設定 › 啟動與更新」關掉。

## 功能

- 大字市價：按 Ctrl + D，查價面板最上方直接寫「約 X 崇高石」，稀有 / 魔法裝備自動查市場。
- 全中文：掛單的通貨名稱、按鈕、標記都是中文。
- PoE2 第 1～6 章詳細攻略：「設定 › 章節助手」打開。
- 換界石、碑牌危險詞綴檢查：先到「設定 › 熱鍵」設一個鍵。
- 查價紀錄：最近 200 筆，可以再查一次並比價。
- 倉庫標價：打開通貨類分頁就顯示每格價格。
- 物品過濾器：「設定 › 過濾器」按一下，就把練功（1～65 等）、刷圖（65～99 等）共六種階段的過濾器放進遊戲資料夾，價格每小時跟著市價更新；也可以自己設計一份。進遊戲「選項 › 遊戲 › 物品過濾器」選 `Mystic_` 開頭的那幾個。

問題請回報到這裡的 [Issues](https://github.com/SofterTW/SoftPoE2-Price/issues)。

## 授權

以 GPL-3.0 授權釋出（全文見 `LICENSE`）。程式碼基於 Hsiung-Shao 的 [ExileAppraiser](https://github.com/Hsiung-Shao/exile-appraiser) 0.7.0（MIT）修改；「設定 › 工藝計算器」的機率引擎改寫自 poe2brain（GPL-3.0）。與原作者和 Grinding Gear Games 無關；第三方元件見 `NOTICE.md`。

原始碼：每個版本的[下載頁](https://github.com/SofterTW/SoftPoE2-Price/releases)都附有 `SoftPoE2-Price-<版本>-source.zip`。

Based on poe2brain by lifan-builds (https://github.com/lifan-builds/poe2brain)
