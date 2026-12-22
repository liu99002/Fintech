# Feature Selection（特徵選取）筆記

> 來源：`Feature selection.pptx`（共 16 頁）＋ `Feature selection.srt`（影片約 23:39）
> 講者：張智星教授（Jyh-Shing Roger Jang）｜10/21 課前預習影片（Pre-class reading）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🎤 | 老師在影片中親口說會考 |
| 🔇 | 投影片有，但影片中沒有講解 |
| 📝 | Claude 補充的推導、算例、更正或整理，不是投影片原文 |

> ⚠️ **錄影年份、版本差異與考試範圍說明**
> - 本份 `Feature selection.srt` 為**往年的課前預習錄影**，影片中老師提到「我們 quiz 會考到」（07:20）指的是當年上課情況；`1021` 資料夾中沒有 10/21 當天的實體課堂錄影，無法從本資料夾確認本學期是否納入期中／期末考範圍，請以本學期課堂公告為準。
> - **投影片版本差異**：目前 `Feature selection.pptx` 封面日期為 `2025/10/26`，已比影片當時使用的舊版投影片更新：
>   1. 順序調整：影片中先講 Exhaustive Search（06:15–09:21）再講 Heuristic Search（09:24–15:10）；新版投影片改為先講 Heuristic Search（p.5–p.9）再講 Exhaustive Search（p.10–p.11）。本筆記**依新版投影片頁碼順序**編排，每節標題皆標註對應的影片時間。
>   2. 內容增補：新版 p.6–p.7 的 One-pass Ranking 加上了「對排序後 top-$k$（ $k=1 \sim d$）逐一驗證、共 $2d-1$ 次 CV」的步驟；p.12（Summary of Computational Complexity，有 Quiz! 標籤）與 p.16（References）在影片中完全沒有講解（🔇）。
> - 依張老師一貫出題原則「只要是數學都是容易考的東西」，本單元的**各方法 CV 評估次數公式與數值計算**（p.6、p.8、p.10、p.12）為最核心必備考點。

---

## 🔴 考點總覽

★★★ = 有 Quiz! 標記且老師親口說會考；★★ = 只有 Quiz! 標記；★ = 無標記，但是其他考點的基礎或老師在影片中以考題語氣重點提問。

| 優先 | 投影片 | 要會什麼 | 老師原話（影片時間） |
|---|---|---|---|
| ★★★ | p.10 🔴🎤 | **Exhaustive Search（ES）複雜度與特性**：寫出 $d$ 個特徵需做 $2^d - 1$ 次 CV（並解釋為何減 1）、算出 $d=10 \Rightarrow 1023$ 等數值，以及 ES 保證找到最佳子集的 3 個前提 | 「所以這就是我們 quiz 會考到，如果 $d$ 等於 10，有 10 個 feature，你會必須做 1023 次的 cross-validation」（07:20–07:29） |
| ★★ | p.3 🔴 | **特徵選取前必先指定的 3 個項目**：寫出 Model、Performance index、Performance evaluation method 並各舉一例 | 「所以你要進行 feature selection 之前，你要指定三件事情……這三個都要先定下來後，它才能夠幫你選 feature」（01:38–02:06）；「假設這三件事情」（07:57–08:11） |
| ★★ | p.6 🔴（部分🔇） | **One-pass Ranking 複雜度與優缺點**：寫出 $2d - 1$ 次 CV（第 1 個 Quiz!）與優缺點（第 2 個 Quiz!：極快；不考慮特徵相關性、不一定最佳） | 影片僅講單趟排序與優缺點：「advantage 是 extremely fast……最好的 subset 不會包含最好的 individual feature」（10:23–11:07）； $2d-1$ 步驟影片未講 🔇 |
| ★★ | p.8 🔴 | **Sequential Forward Selection（SFS）複雜度與優缺點**：寫出並推導 $d(d+1)/2$ 次 CV（第 1 個 Quiz!，如 $d=10 \Rightarrow 55$、 $d=100 \Rightarrow 5050$）與優缺點（第 2 個 Quiz!：快、不一定最佳） | 「結果就是 $d$ 乘以 $d$ 加 1 除以 2……變成 $1+2+3$ 一直加到 $d$」（11:58–12:27）；「not always optimal，因為你抽一個 feature 進來，它就永遠不會被踢掉」（13:58–14:12） |
| ★★ | p.12 🔴🔇 | **計算複雜度總表**：寫出並計算完整特徵選取（ $d$ 個特徵）與選取最多／恰好 $m$ 個特徵時，One-pass、SFS、SBS、ES 的 CV 次數公式（注意 SBS 與 ES 的語意差異） | 影片未講解 🔇（新版新增頁，標題旁有 Quiz! 標籤） |
| ★ | p.4 | **Feature Selection vs. Feature Extraction**：比較兩者異同（同屬 Dimensionality reduction、是否保留原始特徵與物理意義）、區分 PCA（非監督）與 LDA（監督） | 「這兩個途徑都可以叫做 dimensionality reduction……（特徵萃取）抽出來的 feature 有時候就比較沒有 physical meaning」（04:39–05:43） |
| ★ | p.14（含口頭補充） | **SFS vs. SBS 選擇策略與特徵正規化**：說出何時優先選 SFS 或 SBS，並理解特徵正規化對 1-NN 分類準確率的幫助 | 「那如果我問你 sequential forward selection 跟 sequential backward selection 哪個比較好，你要怎麼回答……」（20:17–21:03） |
| ★ | p.15 | **避免過度配適（Overfitting）**：畫出並判讀 Error rate vs. Model complexity（選取特徵數）曲線，以最低 validation error 決定 optimal structure | 「我們通常要選擇一個 model 是有最小的 validation error……最好的 optimal structure 就發生在這個地方……不會 overfitting」（21:25–22:48） |

---

## 1. 課程大綱與特徵選取簡介（p.1–p.3）🔴｜影片 00:00–04:18

![p.3 Intro. to Feature Selection](img/feature_selection/p03.png)

> **Quiz! 標籤位置確認（p.3）**：圓角紅框 `Quiz!` 標在 **「Items to be specified before feature selection」** 三項紅字（Model、Performance index、Performance evaluation method）右側。

> 老師：「所以你要進行 feature selection 之前，你要指定三件事情：第一個你必須指定它的分類器……你必須指定它的 performance index……然後你必須指定 performance evaluation method……這三個都要先定下來後，它才能夠幫你選 feature。」（01:38–02:06）

### 1.1 基本定義與目標（p.1–p.3）

- **別名**：Feature selection 又稱 **input selection**（輸入選取）、**variable selection**（變數選取），因為特徵就是送進模型中的輸入數值（00:57–01:02）。
- **目標（Goal）**：從原始特徵集合中挑選出一個子集合（subset），以獲得更高的準確率（better accuracy）。例如原本有 100 個特徵，計算太慢且可能含雜訊導致效果不佳，目標是只挑出最關鍵的 5 個特徵（01:06–01:24）。

### 1.2 進行特徵選取前必先指定的 3 個項目 🔴（可直接作答）

| 必先指定項目 | 說明 | 常見例子（投影片與老師口述） |
|---|---|---|
| **1. Model（模型）** | 要搭配使用的學習模型 | 分類器（classifier，如 $k$-NN / KNC、Naïve Bayes、Quadratic classifier）或迴歸器（regressor） |
| **2. Performance index（效能指標）** | 衡量模型好壞的量化標準 | 準確率（Accuracy）、AUROC 等 |
| **3. Performance evaluation method（效能評估方法）** | 如何估計模型在未見資料上的表現 | $k$-fold cross-validation（ $k$-fold CV）、Leave-one-out CV（LOO CV） |

### 1.3 特徵選取的三大好處（Benefits）

1. **Better accuracy（更高準確率）**：剔除無用或含雜訊的特徵，讓模型辨識效果更好（02:18）。
2. **Less computation（更少計算量）**：特徵個數變少，訓練與推論速度自然變快（02:21–02:23）。
3. **Explainability between features and the output（可解釋性）**：呼應 Explainable AI，能明確指出哪些關鍵特徵影響了預測結果（02:25–02:30）。
   - **老師口述案例（02:34–04:18）**：與美兆健檢合作，以過去 10 年累積的 10 萬筆病人資料、約 100 個健康指標（身高、體重、年齡、性別、抽菸、喝酒、BMI、腰圍、體脂率等）預測**脂肪肝**。單看身高或體重都無法單獨決定是否得脂肪肝，透過特徵選取找出真正關鍵的因子（如腰圍、BMI、每日飲酒克數），甚至發掘醫師原本未注意到的致病因子，便能提供具體的預防與醫療建議。

---

## 2. 特徵選取 vs. 特徵萃取（p.4）｜影片 04:21–06:12

> 老師：「這兩個途徑都可以叫做 dimensionality reduction，就把 input 的維度壓低下來……但是（特徵萃取）抽出來的 feature 有時候就比較沒有 physical meaning。」（04:39–05:43）

### 2.1 共同點（Common part）

- 兩者合稱為**降維（Dimensionality reduction）**。
- **共同目標**：降低模型複雜度（reduced model complexity），同時提升準確率（improved accuracy）。

### 2.2 差異比較

| 比較項目 | Feature Selection（特徵選取） | Feature Extraction（特徵萃取） |
|---|---|---|
| **作法** | 直接從原始特徵中挑選最佳子集（subset） | 對所有原始特徵做**線性**（如乘上矩陣）或**非線性**（如經過神經網路）組合，產生全新特徵 |
| **物理意義與可解釋性** | **保留**原始物理意義，易於解釋（例如「腰圍」讓準確率提高 10%） | **缺乏**原始物理意義（lack of physical meanings），不易看出單一原始變數的重要性 |
| **代表方法** | One-pass ranking、SFS、SBS、Exhaustive search | 線性特徵萃取：**PCA**（Principal Component Analysis，**非監督式 Unsupervised**）、**LDA**（Linear Discriminant Analysis，**監督式 Supervised**） |

📝 **補充（PCA 與 LDA 考試常見對比）：**
- **PCA（主成分分析）**：不使用類別標籤（Unsupervised），尋找資料變異數最大的正交投影方向。
- **LDA（線性判別分析）**：使用類別標籤（Supervised），尋找能使「類別間距離最大、類別內距離最小」的投影方向。
- 兩者產生的新特徵皆為所有原始特徵的加權線性組合 $z_j = \sum_{i=1}^{d} w_{ji} x_i$，因此每個新軸不再對應到單一可直覺詮釋的原始量測值。

---

## 3. 啟發式搜尋法總覽（p.5）｜影片 09:24–09:58

> 老師：「Heuristic Search 就是它的複雜度沒有那麼高，但是至少會算出一些結果給你……我們會講的是（One-pass ranking、SFS、SBS），後面有各式各樣的方法，這個我們就不仔細往下講。」（09:28–09:58）

當特徵維度 $d$ 很大時，窮舉法（Exhaustive Search）因指數爆炸無法執行，因此實務上改用**啟發式搜尋（Heuristic Search）**：以大幅降低的計算複雜度快速找到「不錯的」特徵子集，但**不保證**找到全域最佳解。

投影片 p.5 列出的 9 種啟發式特徵選取方法：

| 方法名稱 | 核心概念（含 📝 補充說明） | 影片涵蓋程度 |
|---|---|---|
| **One-pass ranking** | 依單一特徵準確率排序後依序取 top-$k$ | 詳講（p.6–p.7） |
| **Sequential forward selection (SFS)** | 從空集合出發，每輪加入 1 個使表現最佳的特徵 | 詳講（p.8–p.9） |
| **Sequential backward selection (SBS)** | 從全集合出發，每輪移除 1 個使剩餘表現最佳的特徵 | 影片 19:47–21:03 口頭補充、p.12 列公式 |
| **Generalized SFS** | 每輪一次選入最佳的 $k$ 個特徵（ $k=1$ 即退化為 SFS） | 僅列投影片 |
| **Generalized SBS** | 每輪一次刪除 $k$ 個特徵使剩餘最佳（ $k=1$ 即退化為 SBS） | 僅列投影片 |
| **Sequential forward floating selection (SFFS)** | 📝 前向選入特徵後，動態回頭檢查能否剔除已選特徵以進一步提升準確率，修正 SFS「一旦選入就無法反悔」的巢狀限制 | 僅列名稱 |
| **Sequential backward floating selection (SBFS)** | 📝 後向刪除特徵後，動態檢查能否重新補回已刪特徵以提升準確率 | 僅列名稱 |
| **‘Add $m$, remove $n$’ selection（Plus-$m$-take-away-$n$ / LRS）** | 📝 交替執行「逐一加入 $m$ 個特徵、再逐一移除 $n$ 個特徵」（ $m > n$ 時逐步增加特徵數， $m < n$ 時逐步減少），減少單向貪婪的次佳陷阱 | 僅列名稱 |
| **Generalized ‘add $m$, remove $n$’ selection** | 📝 同上，但改以一次聯合選入 $m$ 個或聯合移除 $n$ 個的方式執行 | 僅列名稱 |

---

## 4. 單趟排序法 One-pass Ranking（p.6–p.7）🔴｜影片 10:01–11:16（ $2d-1$ 步驟 🔇）

![p.6 One-pass Ranking](img/feature_selection/p06.png)
![p.7 Example of One-Pass Ranking](img/feature_selection/p07.png)

> **Quiz! 標籤位置確認（p.6 共有 2 個標籤）**：
> 1. **第 1 個 `Quiz!`**：箭頭指向 Complexity 底下的 **`If the dataset has d features, we need to perform 2d-1 CV.`**
> 2. **第 2 個 `Quiz!`**：箭頭指向 **`Properties`**（包含 Advantages 與 Disadvantages）。

> 老師：「把每一個 feature 丟進來跑一遍，然後把每一個 feature 的 performance 直接攤在陽光下，由高排到低……advantage 是 extremely fast……最好的 subset 不會包含最好的 individual feature，譬如說我五個 feature 全部跑一遍得到 $x_2$ 最好，但是用 exhaustive search 最後得到的結果可能是 $x_4$ 加上 $x_5$ 會得到最好的結果，反而跟 $x_2$ 一點關係都沒有。」（10:05–11:05）

### 4.1 演算法步驟（p.6）

1. **單一特徵排序**：僅使用單一特徵建立模型並以 CV 評估準確率，將全部 $d$ 個特徵依準確率**由高到低（descending order）**排序。
2. **選取最佳 top-$k$ 組合**：從排序後的清單中，依序取前 $k$ 個特徵（ $k = 1, 2, \dots, d$）建模型做 CV，選出表現最好的那個 top-$k$ 組合。

📝 **版本差異註記：** 影片（10:05–10:15）錄製時使用舊版投影片，老師口述只講到步驟 1（算完 $d$ 個單一特徵、排完序後，若要選 2 個就直接抓前 2 個，未提及測試所有 $k=1 \sim d$ 的步驟 2 與 $2d-1$ 公式），且口頭範例假設 $x_2$ 單獨最好；新版 p.7 範例則是排序後為 `x3, x1, x5, x2, x4`，下方括號明示需測試 $k=1$ 到 $5$ 的模型。**作答時以新版投影片的 $2d-1$ 為準。**

### 4.2 計算複雜度推導 🔴（ $2d - 1$ 次 CV）🔇

📝 **補充推導（為何是 $2d - 1$ 而不是 $2d$？）：**
- **步驟 1（單一特徵評估與排序）**：對 $x_1, x_2, \dots, x_d$ 各做 1 次 CV $\Rightarrow$ 需 **$d$ 次 CV**。
- **步驟 2（評估 top-$k$ 模型， $k = 1, 2, \dots, d$）**：
  - 當 $k = 1$ 時（只用排名第 1 的特徵），該單一特徵模型**在步驟 1 已經評估過了**，不需重算！
  - 只需額外評估 $k = 2, 3, \dots, d$ 共 **$d - 1$ 次 CV**。
- **合計**：
  $$\text{CV 次數} = d + (d - 1) = 2d - 1$$

📝 **算例驗算（對應 p.7， $d = 5$）：**
1. 步驟 1（5 次 CV）：分別評估 $\{x_1\}, \{x_2\}, \{x_3\}, \{x_4\}, \{x_5\}$。假設準確率由高到低排為 $x_3 > x_1 > x_5 > x_2 > x_4$。
2. 步驟 2（4 次新 CV）：
   - $k=1$: $\{x_3\}$（步驟 1 已算過，跳過）
   - $k=2$: $\{x_3, x_1\}$（第 6 次）
   - $k=3$: $\{x_3, x_1, x_5\}$（第 7 次）
   - $k=4$: $\{x_3, x_1, x_5, x_2\}$（第 8 次）
   - $k=5$: $\{x_3, x_1, x_5, x_2, x_4\}$（第 9 次）
3. 總計 $5 + 4 = 9 = 2(5) - 1$ 次 CV，從上述 5 個 top-$k$ 模型中挑準確率最高者。

### 4.3 優缺點（Properties）🔴（可直接作答）

- **優點（Advantages）**：**Extremely fast（極快）**，僅需線性次數 $O(d)$ 的 CV，特徵數非常龐大時仍能迅速得到結果。
- **缺點（Disadvantages）**：
  1. **Feature correlation is not considered（未考慮特徵間的相關性）**：若排名第 1、第 2 的特徵高度相關（提供幾乎相同的資訊，例如「體重（公斤）」與「體重（磅）」），同時選入並不會帶來額外資訊。
  2. **Selected features are not always optimal（選出的特徵不一定最佳）**：最佳特徵子集未必包含單獨表現最好的特徵（例如 $x_2$ 單獨最強，但 $x_4$ 與 $x_5$ 互補合作時分類效果遠勝任何含 $x_2$ 的組合，如 XOR 型分布）。

---

## 5. 循序前向選取 Sequential Forward Selection, SFS（p.8–p.9）🔴｜影片 11:18–15:10

![p.8 Sequential Forward Selection (SFS)](img/feature_selection/p08.png)
![p.9 Example of SFS](img/feature_selection/p09.png)

> **Quiz! 標籤位置確認（p.8 共有 2 個標籤）**：
> 1. **第 1 個 `Quiz!`**：箭頭指向 Complexity 底下的 **`If the dataset has d features, we need to perform d(d+1)/2 CV.`**
> 2. **第 2 個 `Quiz!`**：標在 **`Properties`**（Advantage: Fast / Disadvantage: Selected features are not always optimal.）旁。

> 老師：「為什麼得到這個數值？因為你第一次有 100 個 feature，你要做 100 遍；第二次只剩下 99 個 feature，你要做 99 遍……所以變成 $1+2+3$ 一直加到 $d$，所以出現的個數是 $d(d+1)/2$ 這麼多的 cross-validation……在資工系裡面這個叫 polynomial 的 complexity。」（12:03–13:34）

### 5.1 演算法步驟（p.8）

1. **選第 1 個特徵**：個別測試全部 $d$ 個特徵，選出準確率最高的第 1 個特徵並固定納入已選集合。
2. **逐步加入下 1 個特徵**：從所有**尚未選取**的特徵中，逐一嘗試與「目前所有已選特徵」合併建模型做 CV，挑出使整體準確率最高的那 1 個特徵加入。
3. **重複步驟 2**：直到所有 $d$ 個特徵都被選完（或達到預定特徵數上限 $m$），最後從歷次選出的最佳組合中挑整體準確率最高者。

### 5.2 搜尋樹範例（p.9，14:19–15:10）

📝 **投影片筆誤註記（p.9）：** 副標寫著「SFS with **4** features」，但下方示意圖實際上有 **5 個特徵**（`x1, x2, x3, x4, x5`），老師在影片 14:22 也口述「這邊有五個 feature」；圖中只展開前 4 層（`1 input` 到 `4 inputs`，最底下以 `...` 省略第 5 層）。

以 p.9 的 5 個特徵追蹤每層評估（紅框為該層勝出者）：
- **第 1 層（1 input，5 次 CV）**：測 `{x1}, {x2}, {x3}, {x4}, {x5}` $\rightarrow$ **`{x2}` 勝出**並保留。
- **第 2 層（2 inputs，4 次 CV）**：固定 `x2`，測 `{x2, x1}, {x2, x3}, {x2, x4}, {x2, x5}` $\rightarrow$ **`{x2, x4}` 勝出**。
- **第 3 層（3 inputs，3 次 CV）**：固定 `x2, x4`，測 `{x2, x4, x1}, {x2, x4, x3}, {x2, x4, x5}` $\rightarrow$ **`{x2, x4, x3}` 勝出**。
- **第 4 層（4 inputs，2 次 CV）**：固定 `x2, x4, x3`，測 `{x2, x4, x3, x1}, {x2, x4, x3, x5}` $\rightarrow$ **`{x2, x4, x3, x5}` 勝出**。
- **第 5 層（5 inputs，1 次 CV）**：加入最後剩下的 `x1`，測 `{x2, x4, x3, x5, x1}`。
- **總評估次數**： $5 + 4 + 3 + 2 + 1 = 15 = \frac{5 \times 6}{2}$ 次 CV。

### 5.3 計算複雜度與推導 🔴

第 1 輪測 $d$ 次、第 2 輪測 $d-1$ 次、……、第 $d$ 輪測 1 次，由等差級數求和公式：

$$\text{CV 次數} = d + (d - 1) + \dots + 2 + 1 = \sum_{i=1}^{d} i = \frac{d(d + 1)}{2} = O(d^2)$$

屬於**多項式時間複雜度（polynomial complexity）**（13:32–13:34）。

| 特徵數 $d$ | SFS 的 CV 次數 $\frac{d(d+1)}{2}$ | 影片中老師舉例比較 ES（ $2^d - 1$） |
|---|---|---|
| $d = 4$（Iris） | $\frac{4 \times 5}{2} = 10$ | 15 |
| $d = 5$（p.9） | $\frac{5 \times 6}{2} = 15$ | 31 |
| $d = 10$ | $\frac{10 \times 11}{2} = 55$ | 1,023（12:32–12:50） |
| $d = 13$（Wine） | $\frac{13 \times 14}{2} = 91$ | 8,191（18:37–19:16） |
| $d = 100$ | $\frac{100 \times 101}{2} = 5,050$ | $2^{100}-1 \approx 1.27 \times 10^{30}$（12:52–13:26） |

### 5.4 優缺點（Properties）🔴（可直接作答）

- **優點（Advantage）**：**Fast（速度快）**，相較於窮舉法的指數成長，SFS 僅為二次多項式 $O(d^2)$，且每輪有考慮候選特徵與已選特徵之間的搭配效果（優於 One-pass ranking）。
- **缺點（Disadvantage）**：**Selected features are not always optimal（選出的特徵不一定最佳）**。因為屬於貪婪（greedy）演算法，特徵一旦被選入就**永遠不會被踢掉**（14:06–14:12），可能導致後續加入其他特徵後原本先選的特徵其實是冗餘或次佳的（即「巢狀效應 nesting effect」）。

---

## 6. 窮舉搜尋 Exhaustive Search, ES（p.10–p.11）🔴🎤｜影片 06:15–09:21

![p.10 Exhaustive Search](img/feature_selection/p10.png)
![p.11 Exhaustive Search Example](img/feature_selection/p11.png)

> **Quiz! 標籤位置確認（p.10）**：圓角紅框 `Quiz!` 箭頭指向 Drawback 底下的 **`d features → 2^d - 1 CV for performance evaluation`**。

> 老師：「每一個 feature 你是選或不選嘛，選或不選就兩種可能，那 $d$ 種 feature 就 $2$ 的 $d$ 次方有這麼多種可能，但其中有一種要排除掉，就是全部都不選……所以你要做 $2$ 的 $d$ 次方減 1 的 cross-validation procedure 來做 performance evaluation。**所以這就是我們 quiz 會考到**，如果 $d$ 等於 10，有 10 個 feature，你會必須做 1023 次的 cross-validation。」（06:57–07:29）

### 6.1 演算法步驟（p.10）

1. 產生所有可能的非空特徵組合，逐一進行 CV 效能評估。
2. 選出準確率最高的特徵組合。

### 6.2 計算複雜度推導與數值驗算 🔴🎤（★★★ 必考）

- 每個特徵都有「選（1）」或「不選（0）」2 種狀態， $d$ 個特徵共有 $2^d$ 種組合。
- 扣除「全部都不選」（空集合，沒有任何輸入特徵無法訓練模型）這 1 種情況：
  $$\text{CV 次數} = 2^d - 1 = \sum_{k=1}^{d} \binom{d}{k} = O(2^d)$$
- 屬於**指數時間複雜度（exponential complexity）**（13:36–13:42），只要特徵維度稍微變大就會爆炸無法算完。
- **p.11 範例驗算（ $d = 5$）**：
  - 1 input： $\binom{5}{1} = 5$ 組（`x2` 紅框）
  - 2 inputs： $\binom{5}{2} = 10$ 組（`x1, x4` 紅框——注意它**不含** 1 input 最強的 `x2`！這正是 SFS 搜不到的組合）
  - 3 inputs： $\binom{5}{3} = 10$ 組（`x1, x2, x4` 紅框）
  - 4 inputs： $\binom{5}{4} = 5$ 組（`x1, x2, x4, x5` 紅框）
  - 5 inputs： $\binom{5}{5} = 1$ 組（全選）
  - 合計： $5 + 10 + 10 + 5 + 1 = 31 = 2^5 - 1$ 次 CV。
- **常見考試數值**：
  - $d = 10 \Rightarrow 2^{10} - 1 = 1024 - 1 = \mathbf{1023}$ 次 CV（老師點名必會）。
  - $d = 13 \Rightarrow 2^{13} - 1 = 8192 - 1 = \mathbf{8191}$ 次 CV。
  - $d = 20 \Rightarrow 2^{20} - 1 = \mathbf{1,048,575}$ 次 CV。
  - $d = 100 \Rightarrow 2^{100} - 1 \approx 1.27 \times 10^{30}$（31 位數，實際不可能跑完，09:15–09:21）。

### 6.3 優缺點與「最佳性」前提（p.10，07:32–08:11）

- **優點（Advantage）**：**Optimal feature set can be identified（保證能找到最佳特徵集合）**。
  - **老師特別強調的前提（07:46–08:11）**：此「最佳（optimal）」是在前面 p.3 的**三項條件已固定**的前提下才成立——即①分類器（模型）已固定、②效能指標（performance index）已固定、③效能評估方法（evaluation method）已固定。換了模型或評估方法，最佳特徵子集就可能改變。
- **缺點（Disadvantage）**：**Extremely slow if no. of features is slightly large（只要特徵數稍微多一點就極慢）**。

---

## 7. 計算複雜度總整理（p.12）🔴🔇｜影片未講解

![p.12 Summary of Computational Complexity](img/feature_selection/p12.png)

> **Quiz! 標籤位置確認（p.12）**：圓角紅框 `Quiz!` 標在頁面標題 **`Summary of Computational Complexity`** 右側。本頁在影片中**完全未講解（🔇）**，但包含 8 條關鍵複雜度公式，極適合出計算題，務必全數掌握！

### 7.1 情境一：完整特徵選取（Full feature selection， $d$ 個特徵）

| 方法 | 所需 CV 次數 | 📝 推導要點 |
|---|---|---|
| **One-pass ranking** | $2d - 1$ | 先測 $d$ 個單一特徵並排序（ $d$ 次），再測 top-$2$ 至 top-$d$（ $d-1$ 次，top-$1$ 不重算），共 $d + (d-1) = 2d - 1$ |
| **Sequential forward selection (SFS)** | $\dfrac{d(d+1)}{2}$ | 由 1 個加到 $d$ 個： $d + (d-1) + \dots + 1 = \dfrac{d(d+1)}{2}$ |
| **Sequential backward selection (SBS)** | $\dfrac{d(d+1)}{2}$ | 先測全部 $d$ 個（1 次），刪 1 個剩 $d-1$ 個有 $d$ 種（ $d$ 次），再刪 1 個剩 $d-2$ 個有 $d-1$ 種（ $d-1$ 次），……，刪到剩 1 個（2 次）： $1 + d + (d-1) + \dots + 2 = \dfrac{d(d+1)}{2}$ |
| **Exhaustive search (ES)** | $2^d - 1$ | 每個特徵選或不選共 $2^d$ 種，扣除全不選（空集合）的 1 種 |

### 7.2 情境二：選取至多／恰好 $m$ 個特徵（ $1 \le m \le d$）

以下先列出**投影片 p.12 原文公式**，並以 📝 補充完整推導與重要語意勘誤：

| 方法 | 投影片原公式（標註 "up to $m$"） | 📝 推導步驟 | 📝 實際對應的題意（「至多 $m$」vs.「恰好 $m$」） |
|---|---|---|---|
| **One-pass ranking** | $d + m - 1$ | 步驟 1 測全部 $d$ 個單一特徵並排序（ $d$ 次）；步驟 2 測 top-$2, \dots,$ top-$m$（ $m-1$ 次），合計 $d + m - 1$ | **完全吻合「至多 $m$ 個」**（ $k = 1 \dots m$ 全部比過）。（若只求「恰好 $m$ 個」且 $m \ge 2$，只需 $d+1$ 次） |
| **SFS** | $\dfrac{m(2d - m + 1)}{2}$ | 選第 1 個測 $d$ 次、第 2 個測 $d-1$ 次、……、第 $m$ 個測 $d - m + 1$ 次；等差級數和 $= \dfrac{m \cdot [d + (d - m + 1)]}{2} = \dfrac{m(2d - m + 1)}{2}$ | **同時適用「至多 $m$ 個」與「恰好 $m$ 個」**（因為從 1 一路加到 $m$，大小 $1 \sim m$ 的候選皆已測過） |
| **SBS** | $\dfrac{d(d+1)}{2} - \dfrac{m(m+1)}{2} + 1$ | 從全集 $d$ 個（1 次）往回刪到剛好剩 $m$ 個：依次測 $d, d-1, \dots, m+1$ 次。合計 $1 + \sum_{k=m+1}^{d} k = 1 + \left[\dfrac{d(d+1)}{2} - \dfrac{m(m+1)}{2}\right]$ | ⚠️ **實為「從 $d$ 刪到停在恰好剩 $m$ 個」**（評估大小為 $d, d-1, \dots, m$）。若真要找「至多 $m$ 個（比較 $1 \sim m$ 個）」的最佳子集，SBS 必須一路刪到剩 1 個，仍需 $\dfrac{d(d+1)}{2}$ 次 |
| **Exhaustive search** | $C_m^d$（即 $\binom{d}{m}$） | 從 $d$ 個特徵中任選 $m$ 個的組合數 $\binom{d}{m} = \dfrac{d!}{m!(d-m)!}$ | ⚠️ **投影片語意不一致！** $C_m^d$ 只計算「**恰好選 $m$ 個（exactly $m$）**」的子集；若是「**至多選 $m$ 個（up to $m$，即 $1 \sim m$ 個皆要窮舉）**」，正確公式應為 $\displaystyle\sum_{k=1}^{m} C_k^d = \sum_{k=1}^{m} \binom{d}{k}$ |

📝 **用極端值 $m = d$ 一眼驗證上述語意陷阱（並附考場作答策略）：**
- 代入 $m = d$ 時，各方法「至多選 $d$ 個」理應退化回情境一的「完整特徵選取」：
  - One-pass： $d + d - 1 = 2d - 1$（吻合！）
  - SFS： $\dfrac{d(2d - d + 1)}{2} = \dfrac{d(d+1)}{2}$（吻合！）
  - SBS： $\dfrac{d(d+1)}{2} - \dfrac{d(d+1)}{2} + 1 = 1$（代表停在 $m=d$ 不刪，只測全集 1 次；要測到 1 個特徵須代 $m=1$ 才會得到 $\dfrac{d(d+1)}{2}$！）
  - Exhaustive search：投影片的 $C_d^d = 1$（只測全選那 1 組，不等於 $2^d - 1$！）；改用 $\sum_{k=1}^{d} \binom{d}{k} = 2^d - 1$ 才與情境一吻合。
- **考場應對建議**：審題時先確認題目問的是「**剛好選 $m$ 個（exactly $m$）**」還是「**最多選 $m$ 個（up to $m$）**」。若遇簡答／計算題提到「up to $m$ features」且考到 ES 或 SBS，建議列出正確推導（如 ES 的 $\sum_{k=1}^{m} \binom{d}{k}$）並加註「若題意為恰好選 $m$ 個特徵則為 $\binom{d}{m}$」，確保萬無一失。

### 7.3 📝 驗算算例（供考前實戰練習）

**例題 1（ $d = 5$， $m = 2$）：**
- **完整特徵選取（ $d = 5$）**：
  - One-pass： $2(5) - 1 = \mathbf{9}$
  - SFS： $\dfrac{5 \times 6}{2} = \mathbf{15}$
  - SBS： $\dfrac{5 \times 6}{2} = \mathbf{15}$
  - ES： $2^5 - 1 = \mathbf{31}$
- **選取 $m = 2$ 個特徵**：
  - One-pass（up to 2）： $5 + 2 - 1 = \mathbf{6}$（5 個單一特徵＋top-2 的 1 次）
  - SFS（加到 2 個）： $\dfrac{2(10 - 2 + 1)}{2} = \mathbf{9}$（第 1 輪 5 次＋第 2 輪 4 次 $= 9$）
  - SBS（從 5 刪到停在 2 個）： $\dfrac{5 \times 6}{2} - \dfrac{2 \times 3}{2} + 1 = 15 - 3 + 1 = \mathbf{13}$（全集 1 次＋剩 4 個 5 次＋剩 3 個 4 次＋剩 2 個 3 次 $= 1+5+4+3=13$）
  - ES：若「**恰好選 2 個**」為 $\binom{5}{2} = \mathbf{10}$；若「**最多選 2 個**」為 $\binom{5}{1} + \binom{5}{2} = 5 + 10 = \mathbf{15}$。

**例題 2（ $d = 10$， $m = 3$）：**
- **完整特徵選取（ $d = 10$）**：One-pass = **19**、SFS = **55**、SBS = **55**、ES = **1,023**。
- **選取 $m = 3$ 個特徵**：
  - One-pass（up to 3）： $10 + 3 - 1 = \mathbf{12}$
  - SFS（加到 3 個）： $\dfrac{3(20 - 3 + 1)}{2} = \dfrac{3 \times 18}{2} = \mathbf{27}$（驗證： $10 + 9 + 8 = 27$）
  - SBS（從 10 刪到停在 3 個）： $55 - \dfrac{3 \times 4}{2} + 1 = 55 - 6 + 1 = \mathbf{50}$（驗證： $1 + 10 + 9 + 8 + 7 + 6 + 5 + 4 = 50$）
  - ES：恰好選 3 個為 $\binom{10}{3} = \mathbf{120}$；最多選 3 個為 $\binom{10}{1} + \binom{10}{2} + \binom{10}{3} = 10 + 45 + 120 = \mathbf{175}$。

---

## 8. 實例比較：Iris 與 Wine 資料集（p.13–p.14）｜影片 15:11–21:05

### 8.1 Iris 資料集（p.13，影片 15:11–16:25）

![p.13 Feature Selection for Iris Dataset](img/feature_selection/p13.png)

- **資料集維度**： $d = 4$ 個特徵（編號 1, 2, 3, 4）。
- **SFS（左圖，10 Models）**：
  - 第 1 層（4 個）：測 `1, 2, 3, 4` $\rightarrow$ `3` 最高。
  - 第 2 層（3 個）：測 `3,1`, `3,2`, `3,4` $\rightarrow$ `3,4` 最高。
  - 第 3 層（2 個）：測 `3,4,1`, `3,4,2` $\rightarrow$ `3,4,1` 最高。
  - 第 4 層（1 個）：測 `3,4,1,2`（紅星標示最高點）。
  - 總計 $4+3+2+1 = 10$ 個模型。
- **Exhaustive Search（右圖，15 Models）**：
  - 窮舉全部 $2^4 - 1 = 15$ 種組合，最高點紅星同樣落在全選 `1, 2, 3, 4`。
- **結論**：本例維度極小，SFS 與 ES 剛好得到相同結果（全選最好）；但並非所有資料集都是全選最好，見下頁 Wine 範例（15:57–16:03）。

### 8.2 Wine 資料集（p.14，影片 16:28–19:44）

![p.14 Feature Selection for Wine Dataset](img/feature_selection/p14.png)

> 老師：「（Wine dataset）在義大利三個不同的產地……總共抓出了 13 個 feature， $d$ 等於 13……這邊的分類器是 $k$-nearest neighbor（實際上是 1-NN / 1NC），然後用 leave-one-out……計算得越多會得到更精準的數值。」（16:40–18:34）

- **實驗設定**：UCI Wine 資料集（義大利 3 個產地葡萄酒，共 178 筆樣本、 $d = 13$ 個理化特徵，如顏色、透光度、酸鹼度等）；分類器為 **1-NN（1NC）**，效能評估採用 **LOO CV（Leave-one-out cross-validation）**。

| 實驗方法 | 選出最佳特徵數 | LOO 準確率 | 📝 對應圖表／計算量說明 |
|---|---|---|---|
| **SFS（未正規化）** | 3 個特徵（圖示 `7, 10, 1`） | **93.8%**（📝 $167/178 = 93.82\%$） | 僅用 3 個特徵就已達最高準確率，全選反而較差 |
| **SFS ＋ 特徵正規化** | 6 個特徵（圖示 `7, 10, 13, 11, 1, 5`） | **97.8%**（📝 $174/178 = 97.75\%$） | 正規化消除各特徵尺度差異後，1-NN 距離計算更準確，準確率大幅躍升 |
| **ES ＋ 特徵正規化** | 8 個特徵 | **99.4%**（📝 $177/178 = 99.44\%$） | 窮舉搜尋找到更高準確率的子集，但代價是龐大計算量 |

📝 **就地更正（老師口誤，18:01–18:05）：** 老師在影片中口述 feature normalization 時一時說成「減掉 mean 除以平均值」，正確的 Z-score 正規化應為**減掉平均值（mean）再除以標準差（standard deviation）**：
$$x' = \frac{x - \mu}{\sigma}$$
（因 1-NN 以歐氏距離分類，若不正規化，數值尺度大的特徵會主導距離計算。）

📝 **補充說明（圖表 `63 Models` vs. 影片口述 `91 次`）：**
- 老師在影片 18:37–19:23 比較的是**完整 $d=13$ 特徵選取**的計算量：SFS 需 $\dfrac{13 \times 14}{2} = 91$ 次 CV，而 ES 需 $2^{13} - 1 = 8,191$ 次 CV，ES 精確為 SFS 的 $8191 / 91 \approx \mathbf{90.01}$ **倍**（老師口頭概稱為約 100 倍）。
- 投影片 p.14 兩張圖標題顯示 `63 Models`，是因為程式執行 SFS 時設定了上限最多選 **$m = 6$** 個特徵，正好印證 p.12 的公式：
  $$\frac{m(2d - m + 1)}{2} = \frac{6(2 \times 13 - 6 + 1)}{2} = \frac{6 \times 21}{2} = 63 \quad (= 13 + 12 + 11 + 10 + 9 + 8)$$

### 8.3 老師口頭補充：SBS 與「SFS vs. SBS 哪個比較好？」（影片 19:47–21:05）

> 老師：「那如果我問你 sequential forward selection 跟 sequential backward selection 哪個比較好，你要怎麼回答？……如果你猜最好的 feature 大概是 5 個左右，那你就用 SFS，因為馬上就 hit 到 5 個；如果說你最好的 feature 個數大概是 10 個左右，那你就用 SBS，從 13 掉到 12 掉到 11 掉到 10 就很快就到達……那通常是 SFS 比較保險一點。」（20:17–20:50）

- **SBS 運作方式**：從全部 $d$ 個特徵出發先算一次，接著每輪嘗試各移除 1 個特徵，選出移除後剩餘準確率最高者並將該特徵永久剔除，一路刪減到剩 1 個特徵（19:55–20:13）。
- **SFS vs. SBS 選擇準則（可直接作答）**：
  1. **預期最佳特徵數偏少**（例如 $d=13$ 中預期只需約 5 個）：選 **SFS**，從 1 往上加能很快抵達目標個數，所需 CV 次數少。
  2. **預期最佳特徵數偏多、接近 $d$**（例如 $d=13$ 中預期需要約 10 個）：選 **SBS**，從 13 往下刪幾步（13 → 12 → 11 → 10）就很快抵達。
  3. **實務上較保險的選擇**：當特徵維度高、資料量大、擔心跑不完時，通常選 **SFS 比較保險**——因為可以事先指定「只要挑出最重要的前 10 個特徵就停止」，計算量可控且模型始終維持低維度（20:46–21:03）。

📝 **用 p.12 公式量化驗證老師的直覺（ $d = 13$）：**
- 若目標停在 $m = 5$ 個特徵：SFS 需 $\dfrac{5(26-5+1)}{2} = 55$ 次 CV；SBS 需 $91 - \dfrac{5 \times 6}{2} + 1 = 77$ 次 CV $\Rightarrow$ **SFS 較快**。
- 若目標停在 $m = 10$ 個特徵：SFS 需 $\dfrac{10(26-10+1)}{2} = 85$ 次 CV；SBS 需 $91 - \dfrac{10 \times 11}{2} + 1 = 37$ 次 CV $\Rightarrow$ **SBS 較快**。

---

## 9. 正確使用特徵選取與延伸閱讀（p.15–p.16）｜影片 21:10–23:39

![p.15 Proper Use of Feature Selection](img/feature_selection/p15.png)

> 老師：「feature 越多代表 model 的 complexity 越高……對於 training error 來講就一路往下掉，甚至掉到 0；但是對 validation 來講，它掉到某個地方就開始反轉往上爬，所以你就知道最好的 optimal structure 就發生在這個地方……讓你找到一些 feature 能夠做最好的 prediction，而且不會 overfitting，這是最重要的事情。」（21:13–22:48）

### 9.1 特徵數、模型複雜度與過度配適（p.15）

- **橫軸**：Model complexity（模型複雜度，即選取的輸入特徵數 `# of selected inputs`）。特徵越多，模型越複雜。
- **縱軸**：Error rate（錯誤率 $= 1 - \text{accuracy}$，與前面用準確率／辨識率呈互補關係，21:48–21:55）。
- **兩條曲線趨勢**：
  - **Training error（訓練誤差，藍線）**：隨著選入特徵增加，一路**單調往下掉**，甚至可降至 0。
  - **Validation error（驗證誤差，紫線）**：先隨特徵增加而下降，到達最低點後**反轉往上爬**（開始發生過度配適 overfitting）。
- **Optimal structure（最佳模型結構）**：取 **Validation error 最低點**所對應的特徵數與特徵組合，作為最終模型，避免 overfitting。

### 9.2 老師口頭補充：依模型準確率（Wrapper）vs. 依特徵相關性（Filter）（影片 23:04–23:39）

> 老師：「注意在這裡講的方式，都是要最後去算 classification accuracy 才能夠決定要選哪些 feature；還有另外一些 feature selection 它是不看 accuracy 的，你就把 feature 抓過來做 correlation……假設這三個 feature 的 correlation 很高，我就選其中一個就可以，另外兩個就可以把它剔掉……但是如果說時間夠的話，我們用 model accuracy 來選 feature 才能得到一個最穩定的結果。」（23:07–23:37）

| 類型 | 核心依據 | 速度與效果 | 本單元對應內容 |
|---|---|---|---|
| **Wrapper methods（包裝器法）** | 實際訓練分類／迴歸模型並以 CV 計算準確率（accuracy）挑特徵 | 較慢，但考量了與指定模型的配合，結果**最穩定** | 本投影片所有方法（One-pass ranking、SFS、SBS、ES）皆屬此類（對應 p.16 參考資料 2） |
| **Filter methods（過濾法）** 📝 | 不訓練模型、不看 accuracy，直接計算特徵與特徵間的相關性（correlation）等統計量，剔除高度相關的冗餘特徵 | **更快**，但未考量特定模型的決策邊界 | 影片結尾（23:15–23:29）口頭提及 |

### 9.3 參考資料（p.16）🔇

- *Feature Selection Techniques in Machine Learning* – GeeksforGeeks：`https://www.geeksforgeeks.org/machine-learning/feature-selection-techniques-in-machine-learning/`
- *Day29 - Feature Selection -- 2. Wrapper Methods（包裝器法）* – iT 邦幫忙：`https://ithelp.ithome.com.tw/articles/10246251`
