# 第三方授權聲明 / Third-party notices

本程式(軟軟-POE2查價器 / SoftPoE2-Price)是 Hsiung-Shao 的 ExileAppraiser / 流亡鑑價 0.7.0(https://github.com/Hsiung-Shao/exile-appraiser ,MIT)的修改版,
與原作者無關。2026-12-17 起內含由 poe2brain(GPL-3.0-only)衍生的工藝計算器(`craft-calc/`),**整個程式以 GPL-3.0-only 授權釋出**(全文見 `LICENSE`);
原版 ExileAppraiser 的 MIT 授權全文保留在 `LICENSES/exile-appraiser.MIT`。

Based on poe2brain by lifan-builds (https://github.com/lifan-builds/poe2brain)

原版 ExileAppraiser / 流亡鑑價以 MIT 授權釋出(見 `LICENSES/exile-appraiser.MIT`)。以下元件之程式碼或資料被逐檔複製、
修改後併入本專案;各自的授權全文放在 `LICENSES/`。

| 元件 | 用途 | 授權 | 來源 |
|---|---|---|---|
| Awakened PoE Trade(SnosMe)與其繁中 fork awakened-poe-trade-zh-TW(Hsiung-Shao) | PoE1 剪貼簿 parser、篩選器、交易查詢組裝、`data/poe1/*` 資料檔、Vue 篩選器元件、聊天指令 / 倉庫搜尋熱鍵(`main/src/text-box.ts`、`renderer/src/web/settings/tabs/Chat.vue`、`ipc/reserved-hotkeys.ts`)、倉庫頁籤捲動 Ctrl + 滾輪(`main/src/stash-scroll.ts`)、查價面板通貨價格區與堆疊價值(`poe1/src/web/price-check/trends/PriceTrend.vue`、`expected-value/StackValue.vue`) | MIT | https://github.com/SnosMe/awakened-poe-trade 、https://github.com/Hsiung-Shao/awakened-poe-trade-zh-TW |
| Exiled Exchange 2(Kvan7)與其繁中 fork Exiled-Exchange-2-zh-TW(Hsiung-Shao) | PoE2 剪貼簿 parser、篩選器、交易查詢組裝、`data/poe2/*` 資料檔(`trade/` 快照除外)、Vue 查價元件(含通貨價格區 `trends/PriceTrend.vue`、`stack-value/StackValue.vue`、`ui/CoreCurrencyImg.vue`,及 PoE1 通貨價格區的成交量區塊、PoE1 查價結果懸停浮窗 `poe1/src/web/price-check/trade/{TooltipItem.vue,TradeItem.vue,display-item.ts}` 的移植改寫)與 `renderer/public/images` 的 PoE2 圖示 | MIT | https://github.com/Kvan7/Exiled-Exchange-2 、https://github.com/Hsiung-Shao/Exiled-Exchange-2-zh-TW |
| PoENavi(Buri) | 設計參考:PoE1/PoE2 一體化查價流程、容差選單、限流與未解析詞綴呈現方式;另 `scripts/build-desecration-tiers.mjs` 逐段移植其 `scripts/build_poetore_poe2_desecration_tiers.py`(PoE2 褻瀆 Tier 資料表產生規則) | MIT | https://github.com/buri34/poenavi |
| Path of Building Community(PoE2 版) | `data/poe2/desecration/*` 由其 `Data/{ModItem,ModJewel,ModVeiled}.lua`、`Data/Bases/*.lua` 的詞綴 / 底材資料衍生;裝備比較(2026-12-19)的無介面模式:`main/src/pob/lua/SimpleGraphic.def.lua` 逐字複製其 `src/_SimpleGraphic.def.lua`、`main/src/pob/lua/headless.lua` 改寫自其 `src/HeadlessWrapper.lua` 與 `Classes/ItemsTab.lua` 的裝備比較邏輯(執行時載入使用者自己安裝的 PoB2,不隨本程式散佈),授權全文 `LICENSES/path-of-building.MIT` | MIT | https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2 |
| poe-disenchant-tool(deronek)與 @alserom 的 poe-dust gist | 拆粉排行:`data/dust/poe-dust.json`(由 `data/dust/poe-dust.js` 逐筆轉 JSON)的 goldCost / slots 與交叉比對用數值;數值最初由 @alserom 整理(https://gist.github.com/alserom/22bdd4106806cbd4f85a5cb8c4345c08) | MIT | https://github.com/deronek/poe-disenchant-tool |
| exile-leveling(HeartofPhos) | PoE1 章節助手:`data/poe1/campaign/guide.json` 的路線步驟(由 `seed/routes/act-*.txt` 以 `scripts/sync-campaign-guide.mjs` 轉出;區域 / 任務 / 頭目 / 獎勵名稱改取 GGPK),授權全文 `LICENSES/exile-leveling.MIT` | MIT | https://github.com/HeartofPhos/exile-leveling |
| Exile UI(Lailloken) | PoE1 倉庫價格疊層:`data/poe1/stash/layouts.json`(由 `data/global/[stash-ninja] tabs.json` 的碎片頁三子頁轉出)與格子換算規則(`core/src/stash/layout.ts`,移植自 `modules/stash-ninja.ahk`);PoE2 倉庫版面 `data/poe2/stash/layouts.json` 同樣由它轉出 | MIT | https://github.com/Lailloken/Exile-UI |
| Koffi(Niels Martignène) | 裝備比較(2026-12-19):main 的 PoB2 計算行程用它載入使用者自己安裝的 PoB2 `lua51.dll`(npm 套件 `koffi`,只打包 Windows x64 的原生檔),授權全文 `LICENSES/koffi.MIT` | MIT | https://koffi.dev 、https://github.com/Koromix/koffi |
| poe2brain(lifan-builds) | 設定 › 工藝計算器(`craft-calc/`,打包後在 `renderer/public/craft-calc/index.html`):機率引擎 `craft-calc/src/engine.js` 是 poe2brain `crafting/pool.py` 等的 JavaScript 移植(已修改),詞綴池 / 權重 / 通貨與預兆規則由 `craft-calc/build.py` 從 poe2brain 的資料匯出。Based on poe2brain by lifan-builds (https://github.com/lifan-builds/poe2brain);依其 GPL 第 7 條附加條款保留此標示、標明為修改版、不使用「poe2brain」名稱(條款全文 `LICENSES/poe2brain-ATTRIBUTION.md`) | GPL-3.0-only | https://github.com/lifan-builds/poe2brain |

懸浮選單的速查表不附帶任何圖片,只顯示使用者自己匯入的圖(2026-12-17 起;原本內建的第三方密教速查表因來源未標示授權而移除)。

Path of Exile、遊戲內名詞、物品與相關資料為 Grinding Gear Games 所有。本專案與 GGG 無關,亦未獲其背書。
`core/src/speedrun/areas.ts` 的劇情區域 id 與名稱取自 RePoE 匯出的 GGPK WorldAreas 表(https://github.com/repoe-fork ,`scripts/sync-speedrun-areas.mjs` 產生)。
`renderer/public/images/poe2/` 的 PoE2 通貨圖示取自 GGG 官方圖片 CDN(web.poecdn.com,來源與雜湊見同資料夾 `SOURCE.json`)。
