# CryptoPet｜讓寵物陪你看懂行情與持倉盈虧

國立勤益科技大學資訊管理系實務專題。CryptoPet 讓初學者透過寵物表情觀察虛擬持倉損益，再從狀態欄查看市場變化與行情來源。

**[線上操作](https://kstapryun.github.io/ncut_project/) · [專題架構與設計決策](./docs/architecture.md)**

[區塊鏈應用與七筆歷史紀錄](./docs/blockchain.md) · [第三章開發規格](./docs/chapter-03.md) · [第四章寵物設計](./docs/chapter-04.md) · [第五章浮空島與天氣](./docs/chapter-05.md) · [90 秒文字試玩](./docs/island-walkthrough.md#s1) · [第四章審查與 R4 工作單](./docs/r4-plan.md) · [分階段進度與實機畫面](./docs/progress.md) · [分期工作單](./docs/roadmap.md) · [驗收計畫](./docs/test-cases.md) · [開發入口](./CLAUDE.md)

新版以**金融資訊、區塊鏈應用、寵物養成**為三大核心。玩家可以從以太狐的市場資訊出發，到觀測站查區塊與歷史事件，分辨價格、帳本和鏈上證據。這是新版設計目標。

## 專題要解決的問題

「BTC 過去一天上漲，我的比特貓怎麼還在擔心？」幣價與昨天相比可能上漲，卻仍低於自己的買入均價。這是本專題希望使用者不看 K 線也能理解的差別。

| 進度 | 內容 |
| --- | --- |
| 現有網頁原型 V5.3 | 公開或模擬行情、虛擬買賣、寵物表情、區間位置、進化與圖鑑 |
| 本機開發版 | 行情理解任務、虛擬帳本、每日觀察、觀察樹、R4A 基礎家園、R4B 天氣與寵物回家、R4C 孵化與等級進化、R4D 兩種性格與共同回憶、[R4E 跨日故事與技能](./docs/progress.md#r4e)、[ISLAND-01 主島首頁與布置](./docs/progress.md#island01)、[ISLAND-02 陪伴與每週留影](./docs/progress.md#island02)、[ISLAND-03 相簿翻面與成本練習](./docs/progress.md#island03)。見[進度與畫面](./docs/progress.md)，尚未發布至線上操作頁 |
| 既有鏈上實驗 | Ethereum Sepolia 舊合約留下 1 筆部署、4 筆鑄造、2 筆進化，原始交易可直接查閱 |
| 區塊鏈開發規劃 | 多鏈架構先做 Ethereum 主網唯讀觀測與 Sepolia 歷史任務，後續將重要養成里程碑存證 |
| 新版規劃 | 用天氣區分市場漲跌、用體型顯示投入比重，搭配互動養成、浮空島家園和桌面與手機同步 |

**[最新實測 · 換掉成本收據，貓的表情怎麼變了？](./docs/progress.md#island03)**　[照片背面](./docs/screens/journal-back.png) · [左右對照](./docs/screens/journal-compare.png) · [訂正後的手帳](./docs/screens/journal-page.png)

**[陪小橘聽雨和每週生活照](./docs/screens/life-pair.png) · [主島手機畫面](./docs/screens/island-t07-390.png) · [5.5 屋簷下的木椅，文字試玩](./docs/island-walkthrough.md#s9) · [R4E 手機試玩](./docs/screens/r4e-story-home.png) · [給老師的三分鐘展示流程與口試準備](./docs/demo-readiness.md) · [5.3 探索與成長足跡](./docs/chapter-05.md#island-growth) · [5.4 布置與小角落](./docs/chapter-05.md#home-design) · [5.5 陪伴與紀念照](./docs/chapter-05.md#island-life) · [5.6 相簿與手帳](./docs/chapter-05.md#island-journal) · [5.7 天氣圖鑑與探索獎勵](./docs/chapter-05.md#weather-collection) · [晴天試玩](./docs/island-walkthrough.md#s19) · [翻相簿文字試玩](./docs/island-walkthrough.md#s13)**

## 第一次展示

1. 開啟[線上操作頁](https://kstapryun.github.io/ncut_project/)，切到模擬行情。
2. 虛擬買入 BTC，點開比特貓，對照表情、買入均價與目前損益。
3. 查看行情來源和追蹤期間。剛開始累積資料時，可能還沒有足夠的價格紀錄可判讀區間。

交易只在虛擬帳戶結算。切換行情會進入另一份存檔，切回原模式即可查看先前紀錄。網頁版存檔留在目前瀏覽器，尚無帳號和跨裝置同步。

## 如何展示既有區塊鏈成果

開啟 [歷史事件表](./docs/blockchain.md)，比較區塊 11102216 與 11102220。前者是編號 3 的 DOGE 寵物出生，後者是編號 2 的 SOL 寵物進化。兩筆都在 Ethereum Sepolia 上，SOL 和 DOGE 是角色標記。新版將這個例子做成查核任務，遊戲內觀測站尚待實作。

### V2 合約與本機測試

以下是另一版本的合約。上述七筆交易僅對應舊版，展示歷史紀錄不需要連接錢包或重新鑄造。

- Remix 版本 V2 合約：[CryptoPetNFT.sol](./CryptoPetNFT.sol)
- Hardhat 專案：[hardhat-project](./hardhat-project/)
- 專題紀錄為 8 項 Hardhat 本機測試通過。
- V2 的 Sepolia 部署及實際 Gas 費用尚未驗證，使用者測試仍待完成。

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
