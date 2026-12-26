# 市價過濾器(自動更新)

這個分支由維護者的電腦每小時自動更新,只放 ExileAppraiser-PoE2 下載用的檔案:

- `Mystic_data.json`:市價資料,軟軟-POE2查價器用它在玩家電腦上產生六種階段過濾器(Mystic_1～6)與玩家自訂的過濾器(Mystic_custom)
- `MysticSounds/`:語音提示
- `Mystic_market*.filter`:舊的四份過濾器,**2026-12-17 起停止更新**(價格停在那天),請改用程式「設定 › 過濾器」的 Mystic_1～6
- `filters.json`:版號與每個檔的大小、SHA-256(`data` 欄是資料檔的,`voiceIndex` 欄是 voices.json 的)
- `voices.json`:星等設計語音檔的清單

白裝與魔法裝的規則改自 NeverSink's filter(MIT License,授權全文在每份過濾器開頭)。
Based on poe2brain by lifan-builds (https://github.com/lifan-builds/poe2brain)
