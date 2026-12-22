# CryptoTrade（基於反思型大型語言模型代理人的加密貨幣零樣本交易）筆記

> 來源：`CryptoTrade.pptx`（共 25 頁）＋ `CryptoTrade.srt`（影片約 38:47）
> 講者：張智星教授（J.-S. Roger Jang）｜論文導讀影片（EMNLP 2024 論文解析）

## 標註說明

| 標記 | 意義 |
|---|---|
| 📝 | 補充的數學公式、驗算算例、推測考點、原論文／口誤就地更正與延伸說明（非投影片原文） |

> ⚠️ **錄影年份與課程定位說明：** 投影片的日期欄位（stored date text）為 `2026/9/14`，位於 `1007` 週次資料夾；但由影片內容可確認本支導讀影片錄製於 **2025 年底（約 2025 年 11–12 月）**：
> - 老師提及此篇發表於 2024 年 11 月的論文「離現在大概一年」（`01:13`）。
> - 老師舉例「最新出來的 Gemini 3.0 之類，也有思考模式」（`16:39`）。
> - 老師舉例「就像去年的台積電……今年我猜大概是台達電吧，台達電你買在那裡今年應該就直接變三倍了」（`22:02–22:14`）。
>
> 影片中並未交代任何考試範圍，僅在 `27:36` 提及**作業四（HW4）**的回測實作建議（本學期為 2026 年秋季，所以這裡的 HW4 是**錄影當年**的作業）；今年實際考試範圍請以當學期課堂公告為準。

---

## 考試相關

1. **投影片考試標記：** 檢查 `CryptoTrade.pptx` 全份 25 頁（包含所有文字框與 7 張投影片縮圖頁），**完全沒有**任何「Quiz!」標籤或考試關鍵字標註。
2. **影片口頭提及：** 完整檢視 38 分 47 秒的逐字稿，張老師全程**未提及** Quiz、期中考或期末考；唯一與課程評量相關的提醒是在 `27:36` 談到**作業四**：
   > 老師：「你們要做作業四的時候，你不要一直想說用什麼很複雜的方法，也是不見得它會好，還是你要能夠好好的回測，然後測試說可能是什麼方法會比較好。不見得要複雜，可能是簡單的方法就可以得到不錯的結果。」（`27:36–27:52`）
3. **📝 推測可能考點：** 依張老師在其他單元多次強調的出題原則——「只要是數學都是容易考的東西，如果是那些觀念題反而不容易考」——若本單元納入考題，最可能考的項目整理如下（以下皆為推測，實際範圍仍以課堂公告為準）：

| 推測機率 | 投影片 | 要會什麼（作答重點） | 對應影片時間 |
|---|---|---|---|
| 📝 高（計算題） | p.10, p.14 | 根據初始 50% 現金＋50% 加密貨幣、動作值 $a \in [-1, 1]$ 與比例手續費率，計算交易後的現金、持倉與投資組合價值 | `14:04–15:11`、`19:28–19:38` |
| 📝 高（計算題） | p.15, p.18–20 | 寫出並計算 Total Return、Daily Return（均值 $\pm$ 標準差）與無風險利率 $R_f = 0$ 的日 Sharpe Ratio $\text{SR}_{\text{daily}} = \bar{r}_d / \sigma_d$ | `19:44–20:35`、`24:13–24:37` |
| 📝 高（計算題） | p.6, p.17 | 寫出並計算技術指標 SMA、SLMA（黃金交叉／死亡交叉）、MACD、Bollinger Bands（布林通道上下軌）與交易訊號 | `09:29–09:43`、`22:18–23:12` |
| 📝 中（簡答／判讀） | p.3, p.22 | 說明 CryptoTrade 四個 Agent 的資料流與雙向反思迴路；能讀懂 Ablation Study（消融實驗）表格並指出移除哪個模組影響最大 | `02:00–05:30`、`30:57–31:52` |
| 📝 中（觀念題） | p.14, p.24 | 解釋為何 Zero-shot LLM 回測須避開知識截止日（防止 Data Leakage）；解釋「Buy the rumor, sell the news」的市場機制與風險 | `18:45–19:10`、`33:34–36:22` |

---

## 1. 論文背景與核心概念（p.1–p.2）｜影片 00:01–01:55

> 老師：「Zero-shot 的意思就是說它不再做任何 training，就直接請它根據現有的資料進行一些預測。」（`00:36–00:40`）
> 老師：「公開資料而且公開程式碼的 paper 是比較容易被採信，而且比較容易被接受。」（`01:44–01:50`）

- **論文資訊（p.2）：**
  - **標題：** *CryptoTrade: A Reflective LLM-based Agent to Guide Zero-shot Cryptocurrency Trading*
  - **作者與出處：** Li, Y., Luo, B., Wang, Q., Chen, N., Liu, X., & He, B. (2024, November). *Proceedings of EMNLP 2024*, pp. 1094–1106.
  - **發表單位：** 新加坡國立大學（National University of Singapore, NUS）
  - **引用次數：** 投影片製作當時為 16 次
  - **開源資源：** 論文 DOI（`https://doi.org/10.18653/v1/2024.emnlp-main.63`）、程式碼與資料集（`https://github.com/Xtra-Computing/CryptoTrade`）皆公開。
- **標題關鍵詞解析（p.1）：**
  - **Code name（CryptoTrade）：** 系統取一個響亮易記的代稱方便學術引用。
  - **Reflective（反思型）：** 系統具備自我回顧過去交易績效與決策並修正策略的能力。
  - **Zero-shot（零樣本）：** 不重新訓練或微調模型權重，直接透過提示詞（prompt）請大型語言模型（LLM）依現有資訊做預測；相較於 Few-shot learning（需先給數個範例引導模型），Zero-shot 是最直接簡便的用法（`00:48–01:01`）。

---

## 2. CryptoTrade 系統架構（p.3）｜影片 02:00–05:40

![p.3 CryptoTrade Framework](img/cryptotrade/p03.png)

> 老師：「如果說你直接問 LLM 現在該買或該賣、叫他自己去網頁上抓，資訊太多他會抓得亂七八糟，加上資訊太多有時候他會 hallucination 亂講一通。」（`04:54–05:03`）

CryptoTrade 以**每日（day-to-day）**為週期做交易決策，透過**多代理人分工（Multi-Agent）**將龐雜資訊結構化處理，降低單一 LLM 產生幻覺（hallucination）的風險：

| 模組／代理人 | 輸入資料 | 核心任務（對應圖中泡泡） | 輸出形式 |
|---|---|---|---|
| **Market Analyst Agent** | On-chain Data → 統計量與技術指標 | *What's the market trend from statistics?*（解讀市場方向與動能） | 自然語言分析報告 |
| **News Analyst Agent** | Off-chain Data → News Summary | *What's the market trend from news?*（萃取關鍵新聞與大眾情緒） | 自然語言分析報告 |
| **Trading Agent** | Market 報告 ＋ News 報告 ＋ Reflection 報告 | *Today, we buy/sell/hold BTC because...*（做每日交易決策並說明理由） | 買賣動作值 $a \in [-1, 1]$ 與理由 |
| **Reflection Agent** | 過去交易歷史（Prompts、決策、實際報酬） | *Did we make profits? Why?*（反思賺賠原因，提供未來決策建議） | 自然語言反思報告（雙向回饋給 Trading Agent） |

- **關鍵架構設計：**
  1. **分析與決策分離：** 前兩支分析代理人各自消化鏈上與鏈下資料並輸出文字文章（article），再彙整給 Trading Agent。
  2. **雙向反思迴路（雙向箭頭）：** 隨著交易天數推進，Reflection Agent 持續累積歷史成敗經驗並回饋給 Trading Agent，形成閉環學習（不改模型權重，僅透過文字上下文改進決策）。

---

## 3. 資料來源：鏈上與鏈下資料（p.4–p.5）｜影片 05:45–08:57

### 3.1 鏈上資料 On-chain Data（p.4）｜影片 05:45–07:29

> 老師：「所有的股票交易各位可以想像都是一種大眾心理學……你如果能抓到大眾心理學，你事實上就可以抓到股價的趨勢。」（`06:34–06:54`）

鏈上資料直接來自區塊鏈公開紀錄，分為兩大來源：

| 資料來源 | 收集欄位 | 分析目標 |
|---|---|---|
| **CoinMarketCap**（歷史市場資料） | 每日價格（Daily prices）、交易量（Trading volumes）、市值（Market capitalization） | 掌握加密貨幣估值的長期趨勢、景氣循環（cycles）與投資人行為 |
| **Dune Database**（細緻鏈上交易統計） | 每日交易筆數（Daily no. of transactions）、活躍錢包數（No. of active wallets）、總轉帳價值（Total value transferred）、平均燃料費單價（Average gas price）、總消耗燃料費（Total gas consumed） | 進行細緻的市場動態（market dynamics）與流動性（liquidity）分析 |

### 3.2 鏈下資料 Off-chain Data（p.5）｜影片 07:33–08:57

> 老師：「你丟的文章越大，token 越大，你速度越慢，然後要花的錢越高；如果不相干的新聞當然就沒什麼用，所以最好做一些 pre-processing，把相關的新聞留下來再丟進去。」（`08:44–08:57`）

- **新聞抓取工具：** 透過 **Gnews API** 從 Google News 抓取各加密貨幣相關新聞。
- **鎖定來源媒體：** Bloomberg、Yahoo Finance、`crypto.news`。
- **三種實驗加密貨幣的每日平均抓取篇數：**
  - **BTC（Bitcoin）：** 47.1 則／日
  - **ETH（Ethereum）：** 42.6 則／日
  - **SOL（Solana）：** 15.7 則／日
- **前處理精簡策略：** 經過濾篩選後，**每種加密貨幣每天僅保留 5 則新聞**（*Further reduced to 5 per crypto per day*），以控制 token 數量、加快推論速度、降低 API 費用並剔除無關雜訊。

---

## 4. 市場分析代理人與範例（p.6–p.7）｜影片 08:59–12:00

### 4.1 功能定位（p.6）｜影片 08:59–10:11

- **輸入：** 鏈上資料的統計分析結果，包含關鍵交易訊號（Key Trading Signals，即傳統技術指標如 Moving Average、Bollinger Bands、MACD 等）。
- **目標：** 解讀市場動態（decipher market dynamics）。
- **輸出：** 描述市場方向（牛市或熊市）與動能強弱（momentum）的自然語言報告。

### 4.2 Prompt 與輸出範例（p.7）｜影片 10:14–12:00

![p.7 Market Analyst: A Sample](img/cryptotrade/p07.png)

> 老師：「這個 LLM 進行這樣的分析也是不容易，但是我真的不知道他到底是真的有看到什麼東西，不過至少他可以吐出一些東西出來，看起來還是蠻合理的。」（`11:47–11:56`）

- **Prompt 結構：**
  1. 角色設定：*You are an ETH cryptocurrency trading analyst.*
  2. 按時間順序提供近期每日資料：`Open price`、`num_transactions`、`unique_addresses`、`value_transferred`、`average_gas_price`、`total_gas_used`、`successful_txns`，以及已算好的三個技術指標訊號（`short_long_ma_signal`、`macd_signal`、`bollinger_bands_signal`）。
  3. 任務指令：*Analyze the recent information and estimate the market trend accordingly.*
- **LLM 輸出重點：** 綜合開盤價穩定、交易量與活躍地址上升、技術指標偏多與高交易成功率，推論 ETH 目前處於多頭動能（bullish momentum）。

📝 **細讀原圖的觀察（LLM 幻覺實例）：**
對照 p.7 灰框輸入與綠框輸出，可發現 LLM 確實出現了細微幻覺，正好印證張老師的懷疑：
1. 輸入兩天的 `bollinger_bands_signal` 皆為 `hold`（第二天原圖甚至有拼字筆誤 `holdx`），但 LLM 輸出卻寫 *"...short-long moving average signal, MACD signal, and Bollinger Bands signal **all suggest a 'buy' sentiment**"*。
2. 輸入顯示的兩天中 `value_transferred` 從 $1.12746 \times 10^{24}$ 降至 $8.91311 \times 10^{23}$，輸出卻稱其持續上升（雖輸入中間以 `...` 省略其餘天數，但可見數字本身已出現不一致）。

---

## 5. 新聞分析代理人與範例（p.8–p.9）｜影片 12:04–14:00

### 5.1 功能定位（p.8）｜影片 12:04–12:43

- **輸入：** 鏈下新聞資料（每日篩選後的 5 則新聞）。
- **目標：** 從新聞中萃取關鍵資訊，評估鏈下社群熱度（off-chain social hype）對市場的潛在影響。
- **輸出：** 大眾情緒（public sentiment）分析報告。

### 5.2 Prompt 與輸出範例（p.9）｜影片 12:48–14:00

![p.9 News Analyst: A Sample](img/cryptotrade/p09.png)

> 老師：「這些 LLM output 一定都是 natural language，所以勢必後面要接受這些東西也是另外一支 LLM，除非你跟 LLM 講說我必須要知道明確的 action，現在要買或賣、買賣的 percentage 各是多少，這就是後面 Trading Agent 在做的事情。」（`13:37–14:00`）

- **Prompt 結構：** 設定角色為加密貨幣交易分析師，直接附上新聞標題與內容摘要（例如 ETH 銷毀量趨向通縮但價格停滯、Lido 質押人數單月新增破萬人），要求評估市場趨勢。
- **LLM 輸出：** 針對每則新聞條列重點摘要與市場意涵，供下一階段的 Trading Agent 讀取。

---

## 6. 交易代理人與動作空間（p.10–p.11）｜影片 14:04–16:09

### 6.1 目標與動作空間（p.10）｜影片 14:04–15:11

- **目標：**
  1. 每日根據 **Market Analyst**、**News Analyst** 與 **Reflection Analyst**（首日尚無反思報告，隨時間累積加入）三份報告提出投資建議。
  2. 分析報告後給出簡潔的決策理由（concise rationale）。
- **輸出動作空間（Action Space） $a \in [-1, 1]$：**
  - **買進（Buy crypto）：** $a \in (0, 1]$，投入現有現金的比例（例如 $a = 1$ 代表將 100% 現金全部買入加密貨幣）。
  - **賣出（Sell crypto）：** $a \in [-1, 0)$，賣出現有加密貨幣持倉的比例（例如 $a = -1$ 代表將 100% 加密貨幣全數賣出）。
  - **持有（Hold）：** $a = 0$，不進行買賣。
- **交易手續費（Transaction fees）：** 與成交金額成正比（in proportional to the traded value），納入回測以貼近真實市場。

📝 **口誤更正與數學公式補充（高機率考點）：**
1. **區間括號更正：** 影片 `14:58–15:02` 老師口誤說「到 0 當然是全部賣，所以我們左括號是表示不會到 0」。正確定義為：賣出區間 $[-1, 0)$ 中，**左方括號 `[`** 表示包含 $-1$（賣出 100% 持倉），**右圓括號 `)`**（開區間）表示不包含 $0$（ $a = 0$ 屬於 Hold，即不交易）。
2. **投資組合更新公式：** 設第 $t$ 天交易前持有現金 $C_t$、加密貨幣數量 $Q_t$、當日幣價 $P_t$、手續費率 $f$（例如 $f = 0.001 = 0.1\%$），則交易前總資產價值為 $V_t = C_t + Q_t P_t$：
   - **若買進 $a_t \in (0, 1]$：** 動用現金 $M = a_t C_t$，手續費 $\text{Fee} = f \cdot M$，淨買入幣數 $\Delta Q = \frac{M - \text{Fee}}{P_t} = \frac{a_t C_t (1 - f)}{P_t}$：
     $$C_t' = (1 - a_t) C_t, \qquad Q_t' = Q_t + \frac{a_t C_t (1 - f)}{P_t}$$
   - **若賣出 $a_t \in [-1, 0)$：** 賣出幣數 $\Delta Q = \lvert a_t \rvert Q_t$，成交總額 $M = \Delta Q \cdot P_t$，手續費 $\text{Fee} = f \cdot M$，淨得現金 $M (1 - f)$：
     $$Q_t' = (1 - \lvert a_t \rvert) Q_t, \qquad C_t' = C_t + \lvert a_t \rvert Q_t P_t (1 - f)$$
   - **若持有 $a_t = 0$：** $C_t' = C_t,\; Q_t' = Q_t$，無手續費。
   - **隔日資產價值與日報酬率：** $V_{t+1} = C_t' + Q_t' P_{t+1}$，日報酬率 $r_{t+1} = \frac{V_{t+1} - V_t}{V_t}$。

### 6.2 Prompt 與輸出範例（p.11）｜影片 15:19–16:09

![p.11 Trading Analyst: A Sample](img/cryptotrade/p11.png)

- **Prompt 規定：**
  - 告知初始條件（100 萬美元，現金與 ETH 各半）並注入 News、Market、Reflection 三份報告。
  - 要求先簡要推理，重視長期趨勢、避免過於保守或頻繁切換策略。
  - 最後輸出一位小數的浮點數 $a \in [-1, 1]$：看多買進給**正值**、看空賣出給**負值**，絕對值 $\lvert a \rvert$ 越大代表信心越強。

📝 **原圖範例中的 LLM 矛盾（極具教學價值的錯誤）：**
- 影片 `15:44–15:56` 老師因螢幕遮住未讀完整段文字，只看到結尾數值 `-0.8` 便解讀為「賣掉 80%」。
- 但細看 p.11 原圖綠框最後一句，原文寫著：*"Considering the fluctuating but overall **bullish** market trend, I would recommend **buying ETH** with a confidence level of **-0.8**."*
- 也就是說，LLM 全篇分析看多、口頭建議「買進 ETH」，卻輸出帶有負號的 `-0.8`（依規則負值會觸發程式**賣出 80% 持倉**！在 p.13 歷史紀錄中確實記為 `ACTION: -0.8` 且造成虧損）。這顯示 Zero-shot LLM 在自然語言推理與數值格式對齊上仍可能發生嚴重失誤，實務部署時必須加上格式校驗或結構化輸出約束。

---

## 7. 反思代理人與範例（p.12–p.13）｜影片 16:14–17:58

### 7.1 功能定位（p.12）｜影片 16:14–16:47

> 老師：「這個 Reflection Agent 都會比較慢，各位現在在試這個比如說最新出來的 Gemini 3.0 之類也有思考模式，你一旦讓他思考，就要花不少時間去裡面慢慢攪，當然得到的效果通常也會比較好。」（`16:34–16:47`）

- **目標：** 檢視 Trading Agent 近期行為，以改進未來交易策略。
- **輸入與輸出：** 分析**過去一週（previous week）**的 prompts、決策（actions）與實際報酬（returns），辨識出最具影響力的資訊及其原因，並將檢討建議回饋給 Trading Agent。

### 7.2 Prompt 與輸出範例（p.13）｜影片 16:53–17:58

![p.13 Reflection Analyst: A Sample](img/cryptotrade/p13.png)

- **Prompt 內容：** 依時間順序串接過去交易日的 Prompt、On-chain 報告、News 報告、先前的 Reflection 報告、`ACTION`（如 `-0.8`）與 `DAILY RETURN`（如 `-0.016945891751062203`，約 $-1.69\%$），要求檢討：
  1. 哪些有效策略與資訊帶來獲利？
  2. 哪些無效策略導致虧損？
  3. 當前市場關鍵趨勢與指標為何？未來應採取更積極或更保守的作法？
- **LLM 反思結果：** 肯定「綜合分析師報告做決策」有助獲利；檢討「市場由多轉空時反應太慢、未及時轉趨保守」導致虧損（老師於 `17:41–17:48` 特別點出此反思內容）。

---

## 8. 實驗設定與資料切分（p.14–p.16）｜影片 18:03–21:42

### 8.1 實驗環境與防資料洩漏設計（p.14）｜影片 18:03–19:38

> 老師：「注意說你用的資料絕對不能在他的 knowledge cutoff 的時間之前，不然的話 GPT 可能就已經學到這些知識了。」（`19:02–19:10`）

- **軟硬體環境：** PyTorch 執行於 NVIDIA GeForce RTX 3090 GPU（非頂級算力即可重現）。
- **資料集切分：**
  - **Validation set（驗證集）：** 用於超參數調整（CryptoTrade 為 Zero-shot 不需訓練，驗證集主要用於替比較基準 baseline 調整最佳視窗週期等超參數，`18:24–18:35`）。
  - **Test set（測試集）：** 用於最終績效評估；測試期間設於 **2021 年 9 月之後**，因為 **2021 年 9 月為 GPT-3.5 的知識截止日（Knowledge Cutoff Date）**，藉此防止資料洩漏（Data Leakage）。
- **三種市場情境（Market Conditions）：**
  - **Bull（牛市）：** 整體價格上漲。
  - **Sideways（盤整／平盤）：** 價格上下震盪、高低互現。
  - **Bear（熊市）：** 整體價格下跌。
- **初始資金配置（Initialization）：** **100 萬美元**，均分為 **50 萬美元現金 ＋ 50 萬美元等值加密貨幣**（BTC、ETH、SOL 三種幣各自獨立測試）。

📝 **關於知識截止日的批判補充：**
投影片標註 2021 年 9 月為 GPT-3.5 的知識截止日，且老師在 `18:58` 也提醒「若用 GPT-4.0 這個時間點又不再一樣」。後續實驗（p.18–p.20）使用了 **GPT-4** 與 **GPT-4o** 測試 **2023 年 4 月至 12 月**的市場資料——由於 GPT-4o 的知識截止日為 **2023 年 10 月**（GPT-4 Turbo 亦包含 2023 年資料），因此在 2023 年的測試區間中，較新模型仍存在潛在的資料洩漏風險，解讀實驗結果時需特別留意。

### 8.2 資料集切分表（p.15）｜影片 19:44–20:35

![p.15 Dataset Splits](img/cryptotrade/p15.png)

- 各幣別驗證集皆落在 **2023 年 1 月至 3 月中旬**，測試集依作者定義切分為熊市（2023/04–06）、盤整（2023/06–08）、牛市（2023/10–12）。
- 特別注意三幣走勢幅度差異極大：牛市期間 BTC 漲 `39.66%`、ETH 漲 `22.59%`，而 SOL 暴漲 `176.72%`；熊市期間 SOL 亦大跌 `-36.08%`。

📝 **Python 驗算 `Trend` 欄位與 `Buy and Hold` 的關係：**
以公式 $\text{Raw Trend} = \frac{\text{Close} - \text{Open}}{\text{Open}} \times 100\%$ 驗算 p.15 全部 12 列數值：
- **Validation（三幣皆完全吻合，誤差 $0.00\%$）：**
  - BTC： $\frac{20628.03 - 20977.48}{20977.48} = -1.6658\% \approx -1.67\%$
  - ETH： $\frac{1429.60 - 1417.13}{1417.13} = +0.8799\% \approx 0.88\%$
  - SOL： $\frac{18.24 - 18.29}{18.29} = -0.2734\% \approx -0.27\%$
- **Test（全部 9 列皆與 p.18–p.20 的 `Buy and Hold` Total Return 完全相同）：**
  - 除 BTC Test Bearish（純價差 $-16.04\%$ vs 表列 $-15.61\%$）外，其餘 8 個 Test 區間的表列 `Trend` 皆較純價差 $\frac{\text{Close}-\text{Open}}{\text{Open}}$ 低約 **0.16–0.28 個百分點**（多數恰低 $0.20\%$，例如 ETH Test Bullish 純價差為 $\frac{2051.76 - 1671.00}{1671.00} = 22.79\%$，表列為 `22.59%`；SOL Test Bullish 純價差為 $\frac{59.25 - 21.39}{21.39} = 177.00\%$，表列為 `176.72%`）。
  - 推估原因：原論文 Test 區的 Trend 直接填入 Buy and Hold 回測報酬率（已扣除模擬買賣手續費或起訖日結算價微差），且 Buy and Hold 係將全部資金 100% 投入持倉而非維持 50% 現金。

### 8.3 市場階段視覺化（p.16）｜影片 20:42–21:42

![p.16 Bearish, Sideways, and Bullish](img/cryptotrade/p16.png)

- 本頁由課程助教 Morris 繪製，將 Bitcoin 與 Solana 的收盤價走勢依論文切分區間著色：
  - **最左白區：** Validation Set（驗證集）。
  - **藍區（Bearish）：** 緩跌段。
  - **綠區（Sideways）：** 上下震盪平盤段（老師提到 Bitcoin 綠區視覺上略帶偏跌，`21:09`）。
  - **紅區（Bullish）：** 一路看多上漲段。
- 📝 **口誤更正：** 影片 `21:13` 老師講到 Bitcoin 最後一個紅色上漲區間時，一時口誤說成「Bearish 不用講就一路看多一路上漲」，正確應為 **Bullish**（同圖紅區標籤，講 Solana 時於 `21:32` 已正確稱為 Bullish）。

---

## 9. 比較基準與技術指標數學公式（p.17）｜影片 21:46–23:48

> 老師：「這些都是很簡單的策略，但是各位不要忘記，簡單的策略有時候也會有很好的效果。」（`22:57–23:01`）
> 老師：「Machine learning 的方法結果其實並沒有太理想……可能是資料量太小，或是模型太複雜。」（`23:39–23:47`）

論文將比較基準（Baselines）分為兩大陣營，共 10 種方法：

| 類別 | 方法名稱 | 說明與超參數設定 |
|---|---|---|
| **技術指標法**（Technical indicator approaches） | **Buy and hold** | 期初買入並持有至期末（多頭市場極強基準） |
| | **SMA**（簡單移動平均） | 候選週期 $[5, 10, 15, 20, 30]$ 天，透過 Validation set 選出最佳週期 |
| | **SLMA**（短長雙均線） | 兩條不同週期 SMA，於交叉點（黃金交叉買進／死亡交叉賣出）交易；兩週期透過 Validation set 最佳化 |
| | **MACD** | 指數平滑異同移動平均線 |
| | **Bollinger Bands** | 布林通道（移動平均線加減標準差倍數形成上下軌） |
| **機器學習法**（Machine learning approaches） | **LSTM** | 使用歷史週期 $[1, 3, 5, 10, 20, 30]$ 與預測明日價格來決定買賣 |
| | **Informer / AutoFormer / TimesNet / PatchTST** | 四種深度學習時間序列預測模型（Time-series forecasting） |

### 📝 推測考點補充：四大技術指標公式與驗算算例

由於老師上課僅口頭帶過 MACD 與 Bollinger Bands 並請同學自行查閱（`23:04–23:08`），且數學公式為本課高機率考點，此處補齊完整定義：

1. **SMA（Simple Moving Average，簡單移動平均）：** 視窗長度 $n$ 天，第 $t$ 日收盤價為 $P_t$：
   $$\text{SMA}_t(n) = \frac{1}{n} \sum_{i=0}^{n-1} P_{t-i}$$
   - 常見訊號：當 $P_t > \text{SMA}_t(n)$ 視為多頭買進，當 $P_t < \text{SMA}_t(n)$ 視為空頭賣出。
2. **SLMA（Short-Long Moving Average，雙均線交叉）：** 選取短期週期 $n_S$ 與長期週期 $n_L$（ $n_S < n_L$）：
   - **黃金交叉（Golden Cross，買進訊號）：** 短期均線由下往上穿越長期均線（昨日 $\text{SMA}_{t-1}(n_S) \le \text{SMA}_{t-1}(n_L)$ 且今日 $\text{SMA}_t(n_S) > \text{SMA}_t(n_L)$）。
   - **死亡交叉（Death Cross，賣出訊號）：** 短期均線由上往下跌破長期均線。
3. **MACD（Moving Average Convergence Divergence）：** 先定義指數移動平均（EMA，平滑係數 $\alpha = \frac{2}{n+1}$）：
   $$\text{EMA}_t(n) = \alpha P_t + (1 - \alpha)\text{EMA}_{t-1}(n)$$
   - 標準參數 $(12, 26, 9)$：
     $$\text{DIF}_t = \text{EMA}_t(12) - \text{EMA}_t(26), \qquad \text{Signal}_t = \text{EMA}_t(\text{DIF},\, 9), \qquad \text{Histogram}_t = \text{DIF}_t - \text{Signal}_t$$
   - 訊號： $\text{DIF}$ 向上突破 $\text{Signal}$（柱狀圖由負轉正）為買進；向下跌破（由正轉負）為賣出。
4. **Bollinger Bands（布林通道）：** 以 $n$ 日均線為中軌，加減 $k$ 倍標準差（通常取 $n=20,\; k=2$）：
   $$\text{Middle}_t = \text{SMA}_t(n), \qquad \sigma_t = \sqrt{\frac{1}{n}\sum_{i=0}^{n-1}(P_{t-i} - \text{Middle}_t)^2}$$
   $$\text{Upper}_t = \text{Middle}_t + k\sigma_t, \qquad \text{Lower}_t = \text{Middle}_t - k\sigma_t$$
   - 常見均值回歸訊號：價格跌破下軌（超賣）買進、突破上軌（超買）賣出，位於通道內則 Hold。

📝 **驗算算例（SMA 與布林通道，取 $n=5,\; k=2$）：**
假設連續 5 日價格為 $[100, 102, 104, 106, 108]$：
- 中軌 $\text{SMA}_5 = \frac{100+102+104+106+108}{5} = 104.00$。
- 離均差為 $[-4, -2, 0, +2, +4]$，平方和為 $16+4+0+4+16 = 40$。
- 若採母體標準差（金融技術指標慣例，分母 $n=5$）： $\sigma = \sqrt{40/5} = \sqrt{8} \approx 2.8284$，故
  $$\text{Upper} = 104 + 2(2.8284) = \mathbf{109.66}, \qquad \text{Lower} = 104 - 2(2.8284) = \mathbf{98.34}$$
  （若題目指定採樣本標準差，分母 $n-1=4$，則 $s = \sqrt{40/4} = \sqrt{10} \approx 3.1623$，上下軌為 $110.32$ 與 $97.68$。）

---

## 10. 實驗績效評估：BTC、ETH、SOL（p.18–p.21）｜影片 23:53–30:52

### 10.1 評估指標定義與驗算算例（p.18）｜影片 24:13–24:37

> 老師：「Sharpe Ratio 當然是越大越好，表示它的收益也高、它的 fluctuation（波動）也小，這有時候是沒辦法得兼。」（`24:25–24:35`）

論文以三大指標衡量策略表現（表格中**粗體＝該欄第 1 名**、**底線＝該欄第 2 名**）：

📝 **三大績效指標公式（高機率考點）：**
設回測共 $T$ 天，初始總資產 $V_0$、期末總資產 $V_T$，第 $t$ 天日報酬率 $r_t = \frac{V_t - V_{t-1}}{V_{t-1}}$（ $t = 1, \dots, T$）：
1. **Total Return（總報酬率）：**
   $$\text{Total Return} = \frac{V_T - V_0}{V_0} \times 100\%$$
2. **Daily Return（日報酬率，以「均值 $\pm$ 標準差」呈現）：**
   $$\bar{r}_d = \frac{1}{T}\sum_{t=1}^{T} r_t, \qquad \sigma_d = \sqrt{\frac{1}{T-1}\sum_{t=1}^{T}(r_t - \bar{r}_d)^2}$$
3. **Sharpe Ratio（夏普比率，衡量每單位風險帶來的超額報酬）：**
   $$\text{Sharpe Ratio} = \frac{\bar{r} - R_f}{\sigma}$$
   - **本文實作驗證：** 經以 Python 全面驗算 p.18–p.20 共 117 組數值，論文使用的是**無風險利率 $R_f = 0$、未年化的日夏普比率** $\text{SR}_{\text{daily}} = \frac{\bar{r}_d}{\sigma_d}$（例如 p.18 BTC Buy and hold 牛市： $\bar{r}_d = 0.56\%$、 $\sigma_d = 2.23\%$，計算 $0.56 / 2.23 = 0.251 \approx 0.25$，與表列 `0.25` 吻合）。
   - 若考試要求**年化夏普比率**，加密貨幣市場全年 365 天交易，需乘上 $\sqrt{365}$（股市則慣用 $\sqrt{252}$）： $\text{SR}_{\text{annual}} = \text{SR}_{\text{daily}} \times \sqrt{365}$。

📝 **綜合驗算算例（動作執行 ＋ 手續費 ＋ 三大指標一次算完）：**
依 p.10 與 p.14 規則，設初始資金 100 萬美元（50 萬美元現金 ＋ 50 萬美元 ETH），Day 0 價格 $P_0 = 2000$（故初始持有 $Q_0 = 250$ 顆 ETH），手續費率 $f = 0.1\% = 0.001$。假設後續 3 天價格為 $P_1 = 2100,\; P_2 = 2200,\; P_3 = 2090$，每日交易動作依序為 $a_0 = +0.6$（買）、 $a_1 = 0$（持有）、 $a_2 = -0.5$（賣）：

1. **Day 0 執行買進（ $a_0 = +0.6$， $P_0 = 2000$）：**
   - 動用現金 $M_0 = 0.6 \times 500{,}000 = 300{,}000$，手續費 $\text{Fee}_0 = 300{,}000 \times 0.001 = 300$。
   - 買入 ETH 數量 $\Delta Q_0 = \frac{300{,}000 - 300}{2000} = 149.85$ 顆。
   - 交易後： $C_0' = 200{,}000$， $Q_0' = 250 + 149.85 = 399.85$ 顆。
2. **Day 1（ $P_1 = 2100$，動作 $a_1 = 0$ Hold）：**
   - 資產 $V_1 = 200{,}000 + 399.85 \times 2100 = 1{,}039{,}685.00$。
   - 日報酬率 $r_1 = \frac{1{,}039{,}685 - 1{,}000{,}000}{1{,}000{,}000} = \mathbf{+3.9685\%}$。
3. **Day 2（ $P_2 = 2200$，估值後執行賣出 $a_2 = -0.5$）：**
   - 交易前資產 $V_2 = 200{,}000 + 399.85 \times 2200 = 1{,}079{,}670.00$。
   - 日報酬率 $r_2 = \frac{1{,}079{,}670 - 1{,}039{,}685}{1{,}039{,}685} = \mathbf{+3.8459\%}$。
   - 賣出一半持倉 $\Delta Q_2 = 0.5 \times 399.85 = 199.925$ 顆，成交額 $M_2 = 199.925 \times 2200 = 439{,}835.00$，手續費 $\text{Fee}_2 = 439.835$，淨收入 $439{,}395.165$。
   - 交易後： $C_2' = 639{,}395.165$， $Q_2' = 199.925$ 顆。
4. **Day 3（ $P_3 = 2090$，期末結算）：**
   - 期末資產 $V_3 = 639{,}395.165 + 199.925 \times 2090 = 1{,}057{,}238.42$。
   - 日報酬率 $r_3 = \frac{1{,}057{,}238.42 - 1{,}079{,}670.00}{1{,}079{,}670.00} = \mathbf{-2.0776\%}$。
5. **彙總指標：**
   - **Total Return：** $\frac{1{,}057{,}238.42 - 1{,}000{,}000}{1{,}000{,}000} = \mathbf{+5.72\%}$。
   - **Daily Return：** $\bar{r}_d = \frac{3.9685 + 3.8459 - 2.0776}{3} = \mathbf{+1.91\%}$，樣本標準差 $s_d = \mathbf{3.46\%}$（母體標準差 $\sigma_d = 2.82\%$）。
   - **Daily Sharpe Ratio（ $R_f = 0$）：** $\frac{1.9122\%}{3.4559\%} = \mathbf{0.55}$（若以母體標準差計為 $0.68$）。

### 10.2 Performance on BTC（p.18）｜影片 23:53–27:54

![p.18 Performance on BTC](img/cryptotrade/p18.png)

> 老師：「好在哪裡？好在它穩定……它為什麼會這麼穩定呢？主要是 LLM 吐出來的話通常會比較 robust。」（`26:58–27:14`）
> 老師：「你們要做作業四的時候，不要一直想說用什麼很複雜的方法，也是不見得它會好，還是你要能夠好好的回測。」（`27:36–27:43`）

- **關鍵觀察：**
  - **傳統技術指標拿下最多第一名：** Buy and hold（牛市 `39.66%`）、SMA（盤整 `3.65%`）、Bollinger Bands（熊市 `-1.17%`）各霸一方。
  - **機器學習法全軍覆沒：** 五種時間序列模型在 9 個子欄位中**零個**前二名（跨三市場平均 Total Return 為 `-3.27%`）。
  - **CryptoTrade 表現：** `GPT-3.5-turbo` 在盤整（Total Return `0.33%`、Daily `0.01%`、SR `0.01`）與熊市 SR（`-0.09`）拿到第二；`GPT-4o` 與 `GPT-4` 在牛市 SR 同為 `0.23` 並列第二。三款 LLM 表現彼此接近、跨市場波動相對穩健。
- 📝 **原表標記細查：** `Sharpe Ratio (Bull)` 欄中，`Ours(GPT-4)` 與 `Ours(GPT-4o)` 同為 `0.23`（並列第二，僅次於 Buy and hold 與 SLMA 的 `0.25`），原論文表格僅在 `Ours(GPT-4o)` 畫了底線，漏標 `Ours(GPT-4)`。

### 10.3 Performance on ETH（p.19）｜影片 27:57–29:02

![p.19 Performance on ETH](img/cryptotrade/p19.png)

> 老師：「對 ETH 來講，我們的方法又變得比較好一點了……其實如果算平均值來看的話，這個 CryptoTrade 的平均值會比前面的這兩種方法都要來得好。」（`28:22–28:48`）

- **關鍵觀察：**
  - 牛市由 CryptoTrade 包辦冠亞軍：`Ours(GPT-4)` 總報酬 **`25.72%`** 第一、`Ours(GPT-4o)` **`25.47%`** 第二（勝過 Buy and Hold 的 `22.59%`），`Ours(GPT-4o)` 並拿下牛市 Sharpe Ratio 第一（`0.18`）。
  - 盤整與熊市仍以 Bollinger Bands 表現最抗跌（盤整 `+4.47%`、熊市 `-0.41%`）。
- 📝 **Python 驗算驗證老師說法與原論文數值異常：**
  1. **跨三市場群組平均驗證（完全符合老師說法）：** 計算三類策略在 Bull / Sideways / Bear 的整體平均 Total Return：技術指標組 `-0.49%`、機器學習組 `-2.21%`、CryptoTrade 組 **`+1.75%`**（且 `Ours(GPT-4)` 單一策略跨三市場平均 **`+4.24%`** 為全表最高）。
  2. **原表排版異常 1（SMA）：** `SMA` 的 Daily Return 在 Sideways 與 Bear 兩欄完全相同（皆為 `-0.15 ± 1.64`），但 Sideways 的 Total Return 為 `-5.45%`、SR 為 `-0.07`，以 $-0.07 \times 1.64$ 反推日均報酬應約 $-0.11\%$，顯然為原論文將 Bear 數值誤複製至 Sideways。
  3. **原表排版異常 2（LSTM）：** `LSTM` 在 Sideways 的 Daily Return 為 `0.02 ± 1.11`，推算 $\bar{r}_d / \sigma_d = 0.02 / 1.11 \approx 0.018$，但表格的 Sharpe Ratio 卻印成粗體 **`0.15`**（放大近 8 倍而躍居該欄第一），高度疑似 `0.015` 漏印小數點後的 `0`。

### 10.4 Performance on SOL（p.20）｜影片 29:05–29:56

![p.20 Performance on SOL](img/cryptotrade/p20.png)

- **關鍵觀察：**
  - SOL 波動極大，牛市 Buy and Hold 狂飆 **`176.72%`**、SLMA 亦達 **`169.98%`**；盤整由 SLMA（`6.22%`）居冠，熊市由 SMA（`+1.04%`，唯一正報酬）居冠。
  - CryptoTrade 的 `Ours(GPT-4o)` 在盤整期拿下三項第二（Total Return `3.09%`、Daily `0.11%`、SR `0.03`），整體表現仍顯著優於多數 ML 模型（除 LSTM 牛市 `144.69%` 外，其餘四種深度模型牛市僅 `18%–45%`），但不敵最強的傳統技術指標（SLMA、Buy and Hold）。
- 📝 **原表排版異常（左右欄對調）：** 驗算 `Ours(GPT-3.5-turbo)` 的 Sharpe Ratio：
  - Sideways：Daily Return `-0.23 ± 2.42`， $\frac{-0.23}{2.42} = -0.095 \approx \mathbf{-0.10}$，原表卻印 `-0.15`。
  - Bear：Daily Return `-0.39 ± 2.60`， $\frac{-0.39}{2.60} = -0.150 = \mathbf{-0.15}$，原表卻印 `-0.10`。
  - 顯見原論文將該列 Sideways 與 Bear 兩格的 Sharpe Ratio 左右誤植對調。

### 10.5 績效總結（p.21）｜影片 30:02–30:52

- **總體定位：**
  - **優於時間序列機器學習基準**（LSTM、Informer、AutoFormer、TimesNet、PatchTST）。
  - **遜於部分傳統技術指標訊號**（Buy and hold、SLMA 等在特定行情表現極佳）。
- **論文強調的兩大優勢：**
  1. **跨市場條件的穩健表現（Robustness of LLMs）：** 不會在特定市場環境下全面崩潰。
  2. **動態趨勢預測能力（Dynamic approach to predict trend）：** 能結合鏈上與新聞資訊動態調整部位。

---

## 11. 消融實驗：Ablation Study（p.22）｜影片 30:57–31:52

![p.22 Ablation Study](img/cryptotrade/p22.png)

> 老師：「基本上如果全部都用，return 可以 28.47%，你抽掉任何一個效果都會變比較差，這叫 ablation study，表示說它提出的元件每一個都有它的必要性。」（`31:30–31:41`）

### 📝 釐清表內各 Prompt 元件意義與影響幅度（補齊老師未細解之處）

影片 `31:15–31:25` 老師提到「他這裡反而沒有用類似之前的名詞，抱歉我看不懂這個在寫什麼」。事實上 Table 5 拆解的是輸入給模型的 **Prompt 資訊模組**（而非直接對應四支 Agent 的名稱），各列定義與相對 `Full` 的降幅（Python 驗算）如下：

| 實驗設定 | 意義（移除的資訊模組） | Return (%) | 較 Full 降幅 | Sharpe Ratio | 重要度排序 |
|---|---|---:|---:|---:|---|
| **Full** | 完整 CryptoTrade（保留所有資訊模組） | **28.47** | 基準 | **0.23** | — |
| **w/o News** | 移除鏈下新聞分析（News Analyst 報告） | 19.69 | -8.78 pp（-30.8%） | 0.06 | 第 4 |
| **w/o Technical** | 移除技術指標訊號（SLMA、MACD、Bollinger Bands） | 17.27 | -11.20 pp（-39.3%） | 0.05 | 第 3 |
| **w/o Reflection** | 移除反思報告（Reflection Agent 回饋） | 17.14 | -11.33 pp（-39.8%） | 0.06 | 第 2 |
| **w/o TxnStats** | 移除鏈上交易統計（Dune Database：交易量、活躍錢包、gas 等） | 12.70 | **-15.77 pp（-55.4%）** | 0.05 | **第 1（影響最大）** |
| **Base** | 僅留基礎上下文（交易規則、動作空間、現金、持倉與近期價格） | 8.40 | -20.07 pp（-70.5%） | 0.03 | — |

- **核心結論：** 移除任何一個元件都會讓總報酬至少下滑 30% 以上、Sharpe Ratio 由 `0.23` 驟降至 `0.05–0.06`，證明所有模組（特別是**鏈上交易統計 TxnStats** 與**反思模組 Reflection**）均具不可替代性。
- 📝 **原論文圖表說明誤植（BTC vs ETH）：** 仔細核對 p.18 與 p.22 可發現，Table 5 中 `Full` 的數值 **`28.47%`／`0.23`** 正是 **p.18 BTC 牛市下 `Ours(GPT-4o)` 的成績**（ETH 牛市下 `Ours(GPT-4o)` 為 `25.47%`／`0.18`）；但 Table 5 下方英文說明卻寫著 *"current cash and **ETH** holdings, and recent **ETH** prices"*，應為原論文複製 prompt 描述文字時未將 ETH 改為 BTC 的筆誤。

---

## 12. 實例分析與新聞事件反應（p.23–p.24）｜影片 31:55–36:22

### 12.1 ETH 低買高賣實例（p.23）｜影片 31:55–33:31

![p.23 CryptoTrade Agent on ETH: An Example](img/cryptotrade/p23.png)

> 老師：「看這個 paper 千萬要小心……有時候 paper 會報喜不報憂，把好的呈現給你看，壞的就是把它遮掉。所以如果你要了解全貌，可能是要按照它的資料來做一個完整的實驗。」（`33:05–33:31`）

- **圖表解讀：**
  - **橘線（左軸 Price）：** ETH 每日價格（1,600–2,600 美元）；上方**紅點**標記關鍵交易時點（老師於 `32:01` 口語簡稱橘線為「紅線」）。
  - **深藍線（右軸 Position）：** 持有 ETH 數量（0–600 顆）；上方**藍點**標記大幅加減倉位置。
  - **灰底區間：** 呈現多個成功的「低買高賣」波段（例如 10 月中約 1,570 美元大買累積至近 570 顆、10 月底約 1,820 美元大賣；11 月中約 1,960 美元買進、12 月中約 2,260 美元賣出；12 月中約 2,220 美元買進、2024 年 1 月近 2,590 美元賣出）。
- **論文閱讀批判心態：** 單一精選區間容易有 cherry-picking（挑好結果展示）的疑慮，評估策略時仍應以完整跨市場回測結果為主。

### 12.2 新聞事件反應：Buy the rumor, sell the news（p.24）｜影片 33:34–36:22

![p.24 CryptoTrade's Actions in Response to News Report](img/cryptotrade/p24.png)

> 老師：「聞到一絲蛛絲馬跡，你就看要買或要賣就趕快進行；最後等新聞落地之後，你才發覺人家該上車或是該下車的人早就做了，等你聽到新聞都已經來不及了。」（`35:52–36:04`）

- **事件背景：** 美國證券交易委員會（SEC）於 **2024 年 1 月 11 日**正式核准比特幣現貨 ETF（Bitcoin ETF approval）；圖中價格區間為 1,800–2,650 美元，顯示 ETH 隨比特幣 ETF 消息連動的交易行為。
- **CryptoTrade 的操作軌跡：**
  1. **Buy the rumor（聽到傳聞就買進，2023/12/15 左右）：** CNN News 報導 JPMorgan 分析師預期 Bitcoin ETF 核准將帶動資金流入相關產品。CryptoTrade 捕捉到此市場預期，於約 2,220 美元將持倉從約 130 顆一路拉高至 500 顆以上（約 12/20 起維持在 530 顆左右）。
  2. **Sell the news（消息落地就賣出，2024/01/10–11）：** Benzinga News 報導 SEC 核准 Bitcoin ETF 成為上漲催化劑、消息正式公布當下（**利多出盡**），CryptoTrade 於高點附近（近 2,590 美元）開始減倉，隔天持倉約砍半（約 530 → 270 顆）。
  - 📝 **圖上的細節：** 減倉後並不是一路出清。持倉在 1/13–1/16 又買回到約 500 顆，1/17 起才降到 150 顆以下；同一段期間 ETH 價格在約 2,470–2,620 美元之間震盪，不是單純下跌。作答時寫投影片的結論「buy the rumor, sell the news」即可。
  - 📝 **口誤更正：** 影片 `34:05` 老師口誤把「利多出盡」說成「利空租金」（Whisper 逐字稿記錄），正確金融術語即投影片右側說明框所寫之「**利多出盡**」。
- **潛在風險（`36:11–36:22`）：** 此策略的前提是傳聞最終成真；若傳聞落空未實現，提前進場反而會承擔虧損風險。

---

## 13. 論文總結與未來方向（p.25）｜影片 36:24–38:47

> 老師：「同學們如果有興趣進行量化交易，不管是用在股票或是用在任何其他方面，抓新聞——新聞面的確是最重要的部分；也別忘了還有基本面怎麼拉進來。」（`38:23–38:35`）

| 面向 | 重點整理 |
|---|---|
| **論文優點（Strengths）** | 1. **方法敘述清楚（Well described approaches）：** 非常適合作為 LLM 量化交易的入門論文。<br>2. **開源程式碼與資料集（Available code and dataset）：** 公開於 GitHub，便於重現與二次改進。<br>3. **實驗設計完整（Complete settings for experiments）：** 涵蓋 3 種市場狀態（牛／盤／熊）× 3 種加密貨幣（BTC／ETH／SOL）× 技術指標與機器學習兩類基準 × Ablation Study。 |
| **未來改進方向（Future Work）** | 1. **豐富鏈下資料（Enriched off-chain data）：** 納入總體經濟指標（macro economy，如利率走勢）、股市資訊（stock info）與基本面等連動資訊。<br>2. **提高交易頻率（Frequency of trading）：** 從目前的每日交易（day-to-day）縮短為每小時（hour-to-hour）甚至每分鐘（minute-to-minute），即時捕捉市場微觀動態。<br>3. **微調語言模型（LLM fine-tuning）：** 目前全程採用 Zero-shot，未來若針對金融交易任務進行微調（fine-tune），可望進一步提升決策品質。 |
