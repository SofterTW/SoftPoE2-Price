# 軟軟-POE2查價器（SoftPoE2-Price）

Path of Exile 2 的繁體中文查價與遊戲輔助工具。在遊戲裡把游標移到物品上按 **Ctrl + D**，市場價直接出現在旁邊；另外有過濾器、工藝機率、征服者排兵、章節攻略等一整套工具。

- 💬 **Discord 社群**：<https://discord.gg/PvACZw8cDT>（下載、教學、回報問題、更新公告）
- 📥 **下載**：[最新版](https://github.com/SofterTW/SoftPoE2-Price/releases/latest)
- 🐞 **回報問題**：[Issues](https://github.com/SofterTW/SoftPoE2-Price/issues) 或 Discord

---

## 安裝

1. 到 [Releases](https://github.com/SofterTW/SoftPoE2-Price/releases/latest) 下載 `SoftPoE2-Price-Setup-<版本>.exe`，其他檔案不用下載。
2. 執行它。安裝檔沒有數位簽章，Windows 可能跳藍色警告：按「其他資訊 › 仍要執行」。
3. 遊戲用**無邊框**或**視窗**模式（獨占全螢幕時，程式畫不到遊戲上面）。
4. 第一次開會跳「使用教學」；之後隨時可以從右下角系統匣圖示 → 右鍵 →「使用教學」再看一次。

**自動更新**：程式新版在你關閉程式時安裝，不管中間跳過幾版都直接更新到最新版；攻略、倉庫位置和市價過濾器會直接換上。可以在「設定 › 啟動與更新」關掉。
查價沒反應時：系統匣圖示 → 右鍵 →「查價沒反應？自我檢查」。

---

## 功能介紹

### 查價（Ctrl + D）
游標指著物品按 Ctrl + D，旁邊跳出查價面板：最上方大字寫這件大約值多少，下面是交易站的掛單（全中文）、可以逐條調整的詞綴條件，以及一鍵「複製標價」貼回遊戲。稀有 / 魔法裝備會自動查市場；通貨、碎片等顯示 poe.ninja 兌換價和 7 天走勢。

![查價面板](images/price-panel.png)
<sub>（截圖是早期版本的畫面，名稱與部分版面已更新）</sub>

### 裝備翻譯 → Path of Building（新）
貼上遊戲裡複製的繁中裝備，翻成 Path of Building 能匯入的英文格式，數值一條一條對回英文詞綴。查價面板上也有「複製英文（PoB）」按鈕，一鍵帶去 PoB 算傷害。

![裝備翻譯](images/pob-translate.png)

### 排兵布陣（新，征服者聯盟）
選一場軍隊戰鬥，畫面列出敵軍 2 × 4 的站位、數量和戰力；輸入你的預備部隊後，幫你排出「戰力剛好達到最低需求、又克制最多敵軍」的陣容，說明為什麼這樣排。戰鬥、兵種、克制關係都是從遊戲檔讀出來的。

![排兵布陣](images/army.png)

### 物品過濾器
「設定 › 過濾器」按一下，把練功（1～65 等）到刷圖（65～99 等）六種階段的過濾器放進遊戲資料夾，價格每小時跟著市價更新。

**星等設計（新）**：每件物品依市價自動給 1～5 星，也可以把單件或整類手動改成別的星等（市價更新後仍保留）。小地圖圖示的形狀代表物品類別，光柱和音效代表值不值錢；可以選語音提示（例如「五星傳奇 頭目之冠」「黃色四星戒指」）或一般音效，並在森林 / 沙漠 / 地城的地面上預覽掉落的樣子。

![過濾器](images/loot-filter.png)
![星等預覽](images/loot-stars.png)

### 工藝計算器
選底材和想要的詞綴，比較每種通貨 + 預兆的成功率、平均次數和花費，標出最省錢的做法。

- **項鍊做法**（新）：照「精髓 → 崇高石 → 骨頭 → 完美精髓 → 朱紅金錠」的路線一次模擬幾千件，算出成品機率、平均要做幾件和花費，也能一步一步看每一步之後物品長什麼樣子。
- **底材推薦**（新）：選底材和物品等級，列出各流派值得保留的詞綴、這個等級能出的階級和洗到的機率。

![工藝計算器](images/craft.png)
![項鍊做法](images/craft-route.png)
![底材推薦](images/craft-bases.png)

### 正則（倉庫搜尋字串）
勾選想找的詞綴，產生貼進遊戲搜尋框的字串，存成書籤後一鍵貼上。新增「**貼物品測試**」：貼上遊戲複製的物品，馬上看這條字串會不會亮、每個條件命中哪一行。

![正則](images/regex.png)

### 自動辨識（靈魂之井、符文塑形）
開靈魂之井三選一時，在每個選項旁標出詞綴階級；打開符文塑形面板時，每一列旁邊標上市價。只在本機截圖辨識，不送任何按鍵。

![靈魂之井](images/well-of-souls.png)
![符文塑形](images/runeshape.png)

### 名稱對照
輸入繁中、簡中或英文的道具名稱（打一部分也可以），三種語言一起列出來，點一下就複製。看大陸或英文攻略時很好用。

![名稱對照](images/names.png)

### 懸浮選單與物價追蹤
遊戲中按查價熱鍵（沒指著物品時）叫出懸浮選單：神聖石匯率、自己釘選的物價、正則書籤、速查表都在這裡。物價追蹤可以看 poe.ninja 上所有通貨與物品的價格和走勢。

![懸浮選單](images/float-menu.png)
![物價追蹤](images/track.png)

### 第 1～6 章攻略與速通模式（新）
「設定 › 章節助手」：進入區域自動換成這一區要做的事，永久獎勵逐項打勾，附六章永久獎勵總表。打開**速通模式**後只留主線必經與永久獎勵的步驟，顯示每章目標等級與時間、必經區域順序、找路訣竅與昇華試煉的時機，區域和頭目附英文名稱；要找東西的區域附上找路示意圖（依文字訣竅畫的方位圖，實際地形每次會變）。另有可以單獨使用的「攻略懸浮窗」小程式，內容相同。

![找路示意圖](images/guide-diagram-2.png)

### 其他
- **交易密語提醒**：有人密你要買東西時右下角跳提醒，一鍵邀請、交易或回覆「已賣掉」。
- **聊天指令熱鍵**：按一個鍵就打出 `/hideout` 等指令。
- **倉庫**：Ctrl + 滾輪切換倉庫頁籤、倉庫搜尋熱鍵。
- **查價紀錄、刷圖紀錄、物價到價提醒、計時器**（練等分段 / 一般 / 倒數）。

---

## 參考與致謝

我們很感謝下面這些作品。為了說清楚哪些是「沿用」、哪些只是「借鑑」，分成兩欄：

### 一、依授權沿用程式碼或資料

這些作品的授權允許沿用與修改，我們照授權保留了原作者標示與授權全文（見 `NOTICE.md`、`LICENSES/`）。

| 作品 | 作者 | 授權 | 我們用在哪裡 |
|---|---|---|---|
| [ExileAppraiser / 流亡鑑價](https://github.com/Hsiung-Shao/exile-appraiser) 0.7.0 | Hsiung-Shao | MIT | **本程式的基礎**：查價面板、熱鍵、overlay、設定視窗等整個程式由它修改而來 |
| [Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2) 與[繁中版](https://github.com/Hsiung-Shao/Exiled-Exchange-2-zh-TW) | Kvan7、Hsiung-Shao | MIT | PoE2 物品文字解析、交易站查詢組法、查價元件、通貨圖示 |
| [Awakened PoE Trade](https://github.com/SnosMe/awakened-poe-trade) 與[繁中版](https://github.com/Hsiung-Shao/awakened-poe-trade-zh-TW) | SnosMe、Hsiung-Shao | MIT | 查價面板通貨價格區、聊天指令、倉庫頁籤捲動等元件 |
| [PoENavi](https://github.com/buri34/poenavi) | Buri | MIT | 褻瀆詞綴階級資料表的產生規則 |
| [Path of Building（PoE2）](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) | PoB Community | MIT | 褻瀆詞綴階級資料、詞綴 / 底材資料 |
| [Exile UI](https://github.com/Lailloken/Exile-UI) | Lailloken | MIT | 倉庫格子版面與換算規則 |
| [poe2brain](https://github.com/lifan-builds/poe2brain) | lifan-builds | GPL-3.0 | 工藝計算器的機率引擎（JavaScript 移植版）與詞綴權重資料 |
| [NeverSink's Filter](https://github.com/NeverSinkDev/NeverSink-Filter-for-PoE2) | NeverSink | MIT | 過濾器裡白裝 / 魔法裝的高價底材規則 |

資料來源：價格取自 [poe.ninja](https://poe.ninja)；名稱對照的英文 / 簡中名稱取自 [poe2db](https://poe2db.tw)；遊戲名稱、圖示與數值屬於 Grinding Gear Games，繁中名稱以遊戲客戶端為準。

### 二、只借鑑做法，程式全部自己寫

下面這些作品給了我們想法或是對照用的資料，**我們沒有複製它們的程式碼、規則庫、圖片或文字**，功能都是自己重新寫的。

| 作品 | 作者 | 借鑑了什麼 |
|---|---|---|
| [poe2-filter](https://github.com/heiwuseng/poe2-filter) | heiwuseng | 過濾器的圖片式編輯、一到五星設定、外觀與規則分開的概念（它的規則資料是 CC BY-NC-SA，我們一筆都沒用） |
| 一乐过滤（大陸玩家製作的過濾器） | — | 過濾器的中文語音提示、嚴格度分級的做法 |
| [流放工坊 cnpoe.com](https://cnpoe.com/poe2) | 流放工坊 | 「裝備翻譯 → PoB」、正則「貼物品測試」、「底材詞綴推薦」三個功能的點子 |
| 老瓦匠 PoE2 1.0 攻略匯總 | 老瓦匠 | 對照我們的章節攻略：補上永久獎勵總表、第 5～8 點昇華條件等內容（名稱與數值另外以遊戲客戶端核對） |
| POE魔法學院 項鍊製作教學 | POE魔法學院 | 工藝計算器「項鍊做法」模擬的製作路線 |
| [ninthsky](https://ninthskygames.com/en/poe2/guides/conquerors-of-wraeclast-army-battles-guide)、[pathofexile.gg](https://pathofexile.gg/conquerors-of-wraeclast-army-troops-guide/)、[poe2tools](https://poe2tools.wiki/conquerors-stronghold-calculator)、[metaroad](https://metaroad.gg/poe2/walkthroughs/poe2-conquerors-of-wraeclast-league-guide) 等征服者攻略 | 各站作者 | 排兵布陣的玩法與克制規則說明（戰鬥、兵種、克制數值另外從遊戲檔讀出） |
| PoE2 Wiki、PoE2DB 繁中站與多家攻略站 | 社群 | 章節攻略的步驟與頭目提示 |

---

## 常見問題

- **按 Ctrl + D 沒反應？** 系統匣圖示 → 右鍵 →「查價沒反應？自我檢查」，會逐項告訴你哪裡有問題。遊戲要用無邊框或視窗模式。
- **Windows 說這個程式有風險？** 安裝檔沒有買數位簽章，按「其他資訊 › 仍要執行」。原始碼每一版都附在下載頁，可以自己檢查。
- **會被封號嗎？** 本程式只讀剪貼簿、截圖在本機辨識、查公開的交易站和 poe.ninja；除了你自己設定的聊天指令和倉庫搜尋熱鍵（等同你自己打字），不會替你操作遊戲，也不讀遊戲記憶體。
- **支援國服 / 簡中客戶端嗎？** 介面可以切簡中，但查價只支援繁中與英文客戶端。

---

## 授權

以 **GPL-3.0** 授權釋出（全文見 `LICENSE`）。程式碼基於 Hsiung-Shao 的 [ExileAppraiser](https://github.com/Hsiung-Shao/exile-appraiser) 0.7.0（MIT）修改；「設定 › 工藝計算器」的機率引擎改寫自 poe2brain（GPL-3.0）。與原作者和 Grinding Gear Games 無關；第三方元件見 `NOTICE.md`。

原始碼：每個版本的[下載頁](https://github.com/SofterTW/SoftPoE2-Price/releases)都附有 `SoftPoE2-Price-<版本>-source.zip`。

Based on poe2brain by lifan-builds (https://github.com/lifan-builds/poe2brain)
