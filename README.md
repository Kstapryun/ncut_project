# CryptoPet｜讓寵物陪你看懂行情與持倉盈虧

國立勤益科技大學資訊管理系實務專題。CryptoPet 讓初學者透過寵物表情觀察虛擬持倉損益，再從狀態欄查看市場變化與行情來源。

**[線上操作](https://kstapryun.github.io/ncut_project/) · [專題架構與設計決策](./docs/architecture.md)**

[第三章開發規格](./docs/chapter-03.md) · [第四章寵物設計](./docs/chapter-04.md) · [第一輪工作單](./docs/roadmap.md) · [驗收計畫](./docs/test-cases.md) · [開發入口](./CLAUDE.md)

## 專題要解決的問題

「BTC 過去一天上漲，我的比特貓怎麼還在擔心？」幣價與昨天相比可能上漲，卻仍低於自己的買入均價。這是本專題希望使用者不看 K 線也能理解的差別。

| 進度 | 內容 |
| --- | --- |
| 現有網頁原型 V5.3 | 公開或模擬行情、虛擬買賣、寵物表情、區間位置、進化與圖鑑 |
| 本機待整合 | 行情理解任務、作答紀錄及匯出 |
| 新版規劃 | 用天氣區分市場漲跌、用體型顯示投入比重，搭配互動養成、浮空島家園和桌面與手機同步 |

## 第一次展示

1. 開啟[線上操作頁](https://kstapryun.github.io/ncut_project/)，切到模擬行情。
2. 虛擬買入 BTC，點開比特貓，對照表情、買入均價與目前損益。
3. 查看行情來源和追蹤期間。剛開始累積資料時，可能還沒有足夠的價格紀錄可判讀區間。

交易只在虛擬帳戶結算。切換行情會進入另一份存檔，切回原模式即可查看先前紀錄。網頁版存檔留在目前瀏覽器，尚無帳號和跨裝置同步。

## 延伸實驗與測試

NFT 屬於延伸驗證，主要展示流程無須連接錢包或鑄造。

- Remix 版本 V2 合約：[CryptoPetNFT.sol](./CryptoPetNFT.sol)
- Hardhat 專案：[hardhat-project](./hardhat-project/)
- 專題紀錄為 8 項 Hardhat 本機測試通過。
- Sepolia V2 部署、實際 Gas 費用及使用者測試仍待完成。

合約不會驗證前端 LocalStorage 中的養成歷程。NFT 只記錄鑄造時的幣種、成熟階段、稀有度與時間。實際鑄造前，需先部署 V2 合約並更新展示頁中的合約地址。稀有度是教學展示機制，尚未驗證統計公平性。

## 檔案導覽

| 檔案 | 說明 |
| --- | --- |
| [專題架構](./docs/architecture.md) | 系統圖、設計方向、研究方法及驗收案例 |
| `index.html` | V5.3 前端展示入口 |
| `cryptopet.html` | 舊檔名的展示頁 |
| `CryptoPetNFT.sol` | 可在 Remix 使用的 V2 合約 |
| `hardhat-project/` | V2 合約、本機測試及 Sepolia 部署設定 |

## 執行說明

直接用瀏覽器開啟 HTML 頁面。即時行情和 ethers.js CDN 需要網路。展示時可選擇模擬行情。

Hardhat 測試請進入 `hardhat-project` 後執行 `npm install`，再執行 `npm test`。部署設定請參閱該資料夾的 README。不要上傳 `.env`、錢包私鑰或助記詞。
