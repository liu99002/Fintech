# Missing Data Imputation in ML（缺漏資料的補值方法）筆記

> 來源：`Missing data imputation in ML.pptx`（共 18 頁，投影片日期 `2024/3/27`）＋ `Missing data imputation in ML.srt`（影片約 31:11）
> 講者：張智星（J.-S. Roger Jang）｜1021 週課前預習影片（往年錄影）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🔇 | 投影片有，但影片中沒有講解 |
| 📝 | Claude 補充的推導、算例或更正，不是投影片原文 |

> ⚠️ **錄影範圍與考試範圍說明：**
> 1. 本影片為**往年課前預習錄影**，僅講解 **p.1–p.10（至 Summary，31:11 結束）**；**p.11–p.18 為後續增補投影片，影片完全未涵蓋（標 🔇）**，其中包含 **p.12（🔴 Quiz! 標籤）**、**p.13–p.14（連續分佈定義與計算習題）** 與 **p.18（歷屆考題截圖 `96. (20%)`）**。
> 2. 整支影片中老師**未口頭指明哪些頁必考或不考**，且 1021 資料夾內無今年課堂錄影，實際考題範圍請以今年上課公告為準。依張智星教授一貫出題原則（「只要是數學都是容易考的東西，如果是那些觀念題反而不容易考」），建議重點熟練 **p.5 🔴、p.12 🔴🔇** 以及數學計算題 **p.13–p.14 🔇、p.18 🔇**。

---

## 🔴 考點總覽

★★★ = 有 `Quiz!` 標記且老師親口說會考（本主題無）；★★ = 只有 `Quiz!` 標記；★ = 無 `Quiz!` 標記，但為考點基礎、公式推導或重要計算練習題（依老師「數學容易考」原則建議重點準備）。

| 優先 | 投影片 | 要會什麼 | 老師原話（影片時間） |
|---|---|---|---|
| ★★ | p.5 🔴 | 說明 Simple Imputing 對類別型（Mode）與數值型（Mean／Median）特徵的補值方式、為何 Mean 易受極端值（如 income）影響、優缺點，以及 Extended Simple Imputing（依 similar group 補值）的作法與限制 | 只有 `Quiz!` 標籤（指向 Mean 受極端值影響處），影片未口頭提及考試；老師講解：「mean 很容易受到這個極端值的影響……用 median 會得到一個比較穩定的結果」（08:20–13:58） |
| ★★ | p.12 🔴🔇 | 寫出 Mean、Median、Mode 的定義，並判斷左偏（負偏態）、對稱、右偏（正偏態）分佈下三者的大小關係（左偏 $\text{mean} < \text{median} < \text{mode}$；對稱三者相等；右偏 $\text{mean} > \text{median} > \text{mode}$） | 只有 `Quiz!` 標籤，影片未涵蓋 🔇 |
| ★ | p.13–p.14 🔇 | 寫出連續機率密度函數 $f(x)$ 的 Mode、Median、Mean 積分公式（並理解為何 $x_{\text{mean}}$ 永遠是單一數值），以及計算分段線性 PDF-like histogram 的 Mean、Median、Mode（📝 延續 p.12 🔴 且為數學計算題） | 無 `Quiz!` 標籤，影片未涵蓋 🔇 |
| ★ | p.17–p.18 🔇 | 掌握補值兩步驟（決定鄰域 → 推導數值），並能手算歷屆考題 Problem 96（20%）：同性別平均、同性別同類別平均、1D 線性內插、2-NN 平均（📝 直接測驗 p.5 🔴 與 p.17 方法） | 無 `Quiz!` 標籤（但 p.18 本身為歷屆 20% 考題截圖），影片未涵蓋 🔇 |
| ★ | p.4 | 列出異常值偵測方法（domain know-how、box plot、多模型 LOO-CV），並解釋為何單一類別中某特徵全為定值會導致 Naïve Bayes 錯誤（ $\sigma = 0$ 造成除以零） | 無 `Quiz!` 標籤；老師針對投影片 `Why?` 提示：「算它的 standard deviation 就發覺等於 0……就會發生除以零的問題，這個 Why 同學們可以自己去算一遍試看看」（07:29–07:53） |
| ★ | p.6–p.8 | 說明 MICE 迭代流程與為何僅能用於訓練集、測試集缺漏值處理流程（複製 $c$ 份 → 補值 → 分類取 $\arg\max_i P_i$），以及 Cross Validation 時先補值（Approximate）為何有資料洩漏而須改用 Exact method | 無 `Quiz!` 標籤；老師強調：「這個做法有點 tricky……這就是各位要小心的地方」（18:05–21:28）、「進行 cross validation 的時候也要特別小心……這樣做是錯的」（21:35–25:07） |
| ★ | p.9 | 說明高缺漏率且大型資料集可直接刪除特徵（列）或資料筆（行），且挑選刪除 $n$ 個特徵／資料筆使整體缺漏率最小化對應 **Maximum Coverage Problem**（常用 greedy search） | 無 `Quiz!` 標籤；老師：「跟這個 maximum coverage problem 很接近……通常就用一個 greedy 的 search」（25:13–29:35） |

---

## 1. 簡介與大綱（p.1–p.2）｜影片 00:00–00:53

> 老師：「在一個 dataset 裡面，如果有一些值原來就 missing 不見了，你怎麼樣把它補回來，才能用正常 machine learning 方法來進行建模以及測試……missing data 中文翻成缺漏資料，有時候寫成 missing value（缺漏值），意思都是一樣。」（00:09–00:35）

本單元大綱（p.2）：
- **Introduction**：結構化資料格式（p.3）與資料異常／清理（p.4）
- **Imputing methods**：
  - **Simple method**（簡單補值與延伸簡單補值，p.5）
  - **MICE method**（鏈式方程式多重補值，p.6；以及測試集補值 p.7、交叉驗證注意事項 p.8、直接刪除策略 p.9）
- **Summary**（p.10）
- **後續補充投影片（p.11–p.18 🔇）**：Histogram 與 PDF、Mean／Median／Mode 偏態關係與積分定義、計算習題、測試輸入補值視覺化、補值系統框架與歷屆計算考題。

---

## 2. 分類用結構化資料集格式（p.3）｜影片 00:53–04:19

![p.3 Format of Structured Dataset for Classification](img/missing_data/p03.png)

> 老師：「後面你會一而再、再而三看到我這樣的一個矩陣，你就要知道說每一個橫列是一個 feature，每一個直行代表一個 I/O pair。」（03:48–03:54）

### 資料矩陣定義
- **Feature matrix（特徵矩陣）**：維度 $d \times n$
  - $d$：特徵維度（feature dimension，橫列數）
  - $n$：資料筆數（data count，即 $n$ 個 I/O pairs，直行數）
- **Class label（類別標籤）**：維度 $1 \times n$，數值範圍為 $1 \sim c$（ $c$ 為類別總數）
- **I/O pair**：每一行（column）代表一筆完整資料，上方為輸入特徵向量（Input），最下方為真實類別標籤（Output / ground truth）。

### Column-major vs. Row-major

| 表示方式 | 排列方向 | 特點與優缺點 |
|---|---|---|
| **Column-major（本課程採用）** | 每**直行**＝一筆 I/O pair；每**橫列**＝一個 feature | 符合數學家慣例（向量預設為行向量 column vector），一筆資料位於連續記憶體空間；但對人類閱讀較不直覺（02:35–03:39） |
| **Row-major** | 每**橫列**＝一筆 I/O pair；每**直行**＝一個 feature | 較符合人類逐筆檢視表格的直覺（如一般 CSV／DataFrame）（03:12–03:25） |

- **圖示驗算**：投影片中 $d = 6$、 $n = 10$、 $c = 3$，類別標籤序列為 $[3, 3, 2, 1, 1, 2, 2, 2, 1, 2]$。
  - Class 1 共 $3$ 筆、Class 2 共 $5$ 筆、Class 3 共 $2$ 筆 → **Class size ratio = $3 : 5 : 2$**（驗算正確）。

---

## 3. 資料集中的異常狀況（p.4）★｜影片 04:19–08:20

拿到原始資料集後，先偵測並處理異常的步驟統稱為 **data cleansing（資料清理）**（08:00–08:13）。

### 離群值偵測（Outlier Detection）
1. **透過領域知識（Via domain know-how）**：
   - 例：醫院紀錄病人體溫為 `364` 度，明顯是漏掉小數點（應為 `36.4` 度）（04:55–05:12）。
2. **透過盒鬚圖（Via box plot）**：
   - 觀察第一四分位數 $Q_1$、第三四分位數 $Q_3$ 等統計量，找出明顯偏離的離群值（05:15–05:27）。
   - 📝 **名詞更正**：老師於 05:18 口誤說「把它的 histogram 把它畫出來」；**box plot（盒鬚圖／箱型圖）** 並非直方圖（histogram），其標準離群值判別界線為小於 $Q_1 - 1.5\times\text{IQR}$ 或大於 $Q_3 + 1.5\times\text{IQR}$（其中 $\text{IQR} = Q_3 - Q_1$）。
3. **透過多模型留一交叉驗證（Via multiple ML models for leave-one-out CV）**：
   - 若某筆資料在多個（例如 5 個）不同 ML 模型做 LOO-CV 時**全部都被分類錯誤**，可合理懷疑該筆資料為 outlier（05:30–05:52）。
   - **注意事項**：刪資料務必結合 domain know-how，不可粗暴移除，否則會損失有效資訊（05:54–06:03）。

### 其他異常類型（Other Types of Anomaly）
1. **相同特徵向量卻有不同類別標籤（Two different-class I/O pairs with the same feature vectors）**：
   - 模型無法區分（inconclusive），代表資料標註有誤或特徵不夠多（06:16–06:43）。
   - 老師口頭補充：若特徵向量與輸出標籤**完全一樣**（重複資料），也須檢視是否為重複收錄並決定是否刪除一筆（06:45–06:54）。
2. **某個特徵全部都是相同數值（A feature with the same value...）**：
   - **橫跨整個資料集（Across a dataset）**：此特徵毫無鑑別力（no discriminant power），可直接刪除（07:01–07:15）。
   - **僅在單一類別內全為定值（Across a class）**：會導致 **Naïve Bayes 分類器發生錯誤**（投影片標註 `Why?`）。

> 老師：「如果你用 naïve Bayes classifier，在算它的 $\sigma$ 的時候，算它的 standard deviation，就發覺 standard deviation 等於 0，它沒有 deviation；那這時候你在計算 naïve Bayes classifier，就會發生除以零的問題。這個 Why 同學們可以自己去算一遍試看看。」（07:29–07:53）

📝 **補充推導（為何單一類別內特徵為定值會讓 Naïve Bayes 出錯？）：**
在 Gaussian Naïve Bayes 分類器中，對類別 $C_k$ 的第 $j$ 個特徵 $x_j$，需估計該類別內的平均數 $\mu_{jk}$ 與標準差 $\sigma_{jk}$，再計算條件機率密度函數：
$$p(x_j \mid C_k) = \frac{1}{\sqrt{2\pi}\,\sigma_{jk}} \exp\!\left(-\frac{(x_j - \mu_{jk})^2}{2\sigma_{jk}^2}\right)$$
若類別 $C_k$ 中所有樣本在第 $j$ 維特徵皆為相同常數 $a$（例如 $[5, 5, 5]$），則：
- 樣本平均 $\mu_{jk} = a$，樣本標準差 $\sigma_{jk} = 0$。
- 代入上式後，前方係數 $\frac{1}{\sqrt{2\pi}\cdot 0}$ 與指數項 $-\frac{(x_j - a)^2}{2\cdot 0^2}$ 皆出現**除以零（division by zero）**，造成數值溢位（`Inf`）或未定義（`NaN`）。
- 實務解法：對變異數加上極小平滑常數 $\sigma_{jk}^2 \leftarrow \sigma_{jk}^2 + \epsilon$（variance smoothing）。

---

## 4. 簡單補值法與延伸簡單補值法（p.5）🔴★★｜影片 08:20–13:58

![p.5 Simple Imputing Method for Missing Data](img/missing_data/p05.png)

> 註：投影片上的 `Quiz!` 圓角紅框箭頭直接指向 **`Mean: Easily affected by extreme values ("income" for example)`**。

> 老師：「通常我們會取用 median 比較多，因為 mean 有一個缺點，mean 很容易受到這個極端值的影響……比如說中間有一個 Bill Gates 在裡面，你就發覺整個值都被拉很高，所以算平均數是不合理的，這時候用 median 會得到一個比較穩定的結果。」（10:15–11:03）

### Simple Imputing Method（簡單補值法）
針對含有缺漏值的特徵，直接利用**同一特徵（同一橫列）其餘已知樣本**的統計量填補：
- **類別型特徵（Categorical feature）**：無大小順序關係（如男／女、晴天／陰天／雨天）→ 使用 **Mode（眾數，出現次數最多的標籤）**（08:46–09:29）。
  - 老師口頭補充：若類別本身帶有順序關係（ordinal），則可考慮改用 **Median（中位數）**（09:33–09:38）。
- **數值型特徵（Numerical feature）**：使用 **Mean（平均數）** 或 **Median（中位數）**（09:42–10:06）。
  - **Mean 的致命缺點**：極易受極端值（extreme values / outliers）影響，例如「收入（income）」分佈若混入少數極高收入者（Bill Gates），平均值會被嚴重拉高；此時應改用 **Median** 較穩健（10:15–11:03）。

📝 **補充算例（Mean vs. Median 受極端值影響）：**
假設 6 位受訪者的月收入（千元）為 $[40, 45, 50, 50, 55, 1000]$（含一位極端高薪者 $1000$），第 7 筆收入缺漏：
- **Mean**： $\frac{40 + 45 + 50 + 50 + 55 + 1000}{6} = \frac{1240}{6} = \frac{620}{3} \approx 206.67$（千元）→ 嚴重高估一般人收入。
- **Median**：排序後取中間兩數平均 $\frac{50 + 50}{2} = 50$（千元）→ 完全不受極端值 $1000$ 影響。
- **Mode**： $50$（千元）。

### Simple Imputing 的優缺點（Pros and Cons）
- **優點（Pros）**：快速、容易實作（Quick and easy）；不會增加新資料也不會刪除原始資料（11:13–11:22）。
- **缺點（Cons）**：**沒有考慮特徵與特徵之間的相關性（correlation between features）**（11:25–11:31）。
  - 例子：要補一位「20 歲男性」的收入（income），若把全體受訪者（含 50～70 歲企業主）一起取 median，結果依然不合理（11:33–12:11）。

### Extended Simple Imputing Method（延伸簡單補值法）
- **核心概念**：依據**相似群組（similar group）**進行補值，利用其他相關特徵先篩選出性質相近的樣本，再取平均數或中位數（12:24–12:45）。
  - 補「收入（income）」→ 找**年齡相近群組（similar-age group）**，例如目標為 20 歲，就取 18～22 歲樣本算 mean 或 median（12:45–13:01）。
  - 補「身高（height）」→ 找**同性別且年齡相近群組（same-gender and similar-age group）**（13:08–13:34）。
- **使用限制（老師口頭強調）**：資料集必須**夠大**！篩選條件切得越細，similar group 的樣本數就會越少，若群組太小則估計不穩定，因此界定 similar group 時須取得平衡（13:37–13:54）。

📝 **考試作答範本（若問「為何數值補值常用 median 而非 mean？Simple imputing 有何缺點及如何改進？」）：**
1. **為何常用 median**：平均數（mean）容易被極端值（outliers）大幅拉偏（例如收入資料中若有極高收入者，會使 mean 遠高於多數人水準）；中位數（median）對極端值具穩健性，更能代表一般樣本水準。
2. **Simple imputing 缺點**：僅看單一特徵本身，未考慮特徵之間的相關性（例如對 20 歲青年直接以全體年齡層的中位數補收入會高估）。
3. **改進方式（Extended simple imputing）**：利用其他高度相關的特徵界定「相似群組（similar group）」，例如依相近年齡層補收入、依同性別且相近年齡層補身高（前提是資料量足夠，避免群組樣本過少）。

---

## 5. MICE 多重補值法（p.6）★｜影片 13:58–18:05

![p.6 MICE Imputation for Missing Data](img/missing_data/p06.png)

> 老師：「一開始我們用 simple imputation 把每一個缺漏值全部補起來……接著對於每一個 missing value 逐一進行分類或迴歸，做完一輪再繞回來從頭開始，一路補下去直到 convergence。」（14:21–17:01）

### 演算法名稱與步驟
**MICE** = **Multiple Imputation by Chained Equations**（鏈式方程式多重補值）：
1. **初始化（Initialization）**：先用 **simple imputing**（如 mean／median／mode）填滿所有缺漏值，讓整個矩陣暫時都有數值（14:27–14:35）。
2. **逐一模型補值（Iterative one-by-one imputation）**：依序針對每一個原本缺漏的位置，將該位置所屬特徵視為目標輸出（output），其餘所有特徵（包含類別標籤）與其他已填補的樣本作為訓練資料，建立機器學習模型重新預測並更新該缺漏值（14:39–16:38）：
   - **類別型特徵（Categorical feature）** → 使用**分類（classification）**模型
   - **數值型特徵（Numerical feature）** → 使用**迴歸（regression）**模型（老師建議最常用簡單的 **linear regression** 以節省時間，16:32、17:35）
3. **反覆迭代至收斂（Repeat until convergence）**：所有缺漏值全部更新完一輪後，因先前參考的數值已改變，再從第一個缺漏值重新開始下一輪，反覆執行直到所有補值結果趨於收斂（不再明顯變化）（16:38–17:01）。

### MICE 的三大特性
1. **本質上是迭代演算法 → 速度慢（Iterative in nature → Slow!）**（17:04–17:12）
2. **模型選擇彈性大（Wide selection of classifiers / regressors）**：只是一個框架概念，可任選分類器或迴歸器；但因迭代耗時，實務上常選計算快的簡單模型（如線性迴歸）（17:14–17:38）。
3. **僅能用於訓練集（For training set only）**，原因有二（17:40–17:57）：
   - 需要使用**整個資料集（use the whole dataset）**的其他樣本；
   - 需要把**類別標籤當作特徵（use the labels as a feature）**參與建模——測試集未知真實標籤，故無法直接套用！

📝 **補充數值算例（MICE 迭代收斂過程，Python 驗算）：**
假設訓練集有 5 筆樣本、兩個數值特徵 $(x_1, x_2)$（實務分類問題會再把 class label 也納入自變數），其中 $s_4$ 缺 $x_2$、 $s_5$ 缺 $x_1$：
- 原始資料： $s_1(10, 22)$、 $s_2(20, 38)$、 $s_3(30, 62)$、 $s_4(40, \text{?})$、 $s_5(\text{?}, 50)$（真實趨勢約為 $x_2 \approx 2x_1$）。

| 迭代階段 | $s_4$ 的 $x_2$ 補值 | $s_5$ 的 $x_1$ 補值 | 說明 |
|---|---|---|---|
| **初始（Simple Mean）** | $43.0000$ | $25.0000$ | $x_2$ 已知平均 $\frac{22+38+62+50}{4}=43$； $x_1$ 已知平均 $\frac{10+20+30+40}{4}=25$ |
| **第 1 輪（Linear Reg.）** | $80.2857$ | $24.7142$ | 先用 $\{s_1,s_2,s_3,s_5\}$ 擬合 $\hat{x}_2 = 1.9886 x_1 + 0.7429$ 預測 $s_4$；再更新 $s_4$ 後用 $\{s_1,s_2,s_3,s_4\}$ 擬合 $\hat{x}_1 = 0.5002 x_2 - 0.2940$ 預測 $s_5$ |
| **第 2 輪** | $80.6137$ | $24.6748$ | 因 $s_5$ 已更新，重新迴歸預測 $s_4$ 與 $s_5$ |
| **第 3 輪** | $80.6577$ | $24.6695$ | 變動量大幅縮小（ $< 0.05$） |
| **第 4 輪** | $80.6635$ | $24.6688$ | 趨近收斂 |
| **第 5 輪** | $80.6643$ | $24.6687$ | 收斂（變化 $< 0.001$）；可見初始簡單平均 $43$ 嚴重偏低，MICE 透過特徵相關性修正至合理值 $\approx 80.66$ |

---

## 6. 測試集／驗證集的缺漏值處理（p.7）★｜影片 18:05–21:28

![p.7 Missing Data Handling on Test/Validation Sets](img/missing_data/p07.png)

> 老師：「這做法有點 tricky，你要先假設它是屬於哪一類，然後再去驗證它屬於這一類的機率有多高……這個方法是我自己想出來比較合理的方式，印象中教科書很少說明這個細節，這就是各位要小心的地方。」（21:04–21:26）

### 情境與難題
進行測試或驗證時，一筆測試輸入（test input）含有缺漏特徵，且**不知道它的真實類別標籤（`?`）**。若補值模型依賴類別標籤（如 MICE 或 class-conditional 補值），就無法直接補值。

### 處理流程（假設共有 $c$ 個類別，如圖中 $c = 3$）
1. **Duplicate（複製 $c$ 份並代入假設標籤）**：
   - 將該筆測試輸入複製為 $c$ 份，分別填入類別標籤 $1, 2, \dots, c$，產生 $c$ 筆假設測試輸入（18:50–19:05）。
2. **Impute（依各假設類別分別補值）**：
   - 利用已補值完成並建好模型的訓練集，對這 $c$ 筆測試輸入各自補齊缺漏特徵，得到 $c$ 個完整向量 $\mathbf{v}_1, \mathbf{v}_2, \dots, \mathbf{v}_c$（19:12–19:35）。
3. **Classify（分別評估對應類別的機率／概似度）**：
   - 將每個 $\mathbf{v}_i$ 輸入已訓練好的分類器，計算「 $\mathbf{v}_i$ 屬於其假設類別 $i$ 的機率或概似度（probability / likelihood）」 $P_i$（19:37–20:13）：
     - $P_1 = P(\text{class } 1 \mid \mathbf{v}_1)$（或概似度 $p(\mathbf{v}_1 \mid \text{class } 1)$）
     - $P_2 = P(\text{class } 2 \mid \mathbf{v}_2)$
     - $P_3 = P(\text{class } 3 \mid \mathbf{v}_3)$
4. **Assign Class（取最大機率／概似度者為最終類別）**：
   $$\text{Class} = \arg\max_{i \in \{1,\dots,c\}} \{P_i\}$$
   （20:14–21:04）

📝 **補充理解（與 p.15 連結）：**
例如在性別—身高—體重（GHW）分類問題（ $c = 2$：男、女）中，收到測試資料 `(height = 180, weight = NaN)`：
1. **Duplicate**：複製為 `(180, NaN, male)` 與 `(180, NaN, female)`。
2. **Impute**：利用訓練集分別補值，得到 $\mathbf{v}_{\text{male}} = (180, 86)$ 與 $\mathbf{v}_{\text{female}} = (180, 74)$。
3. **Classify**：用分類器評估 $P_{\text{male}} = P(\text{male} \mid 180, 86)$ 與 $P_{\text{female}} = P(\text{female} \mid 180, 74)$；因身高 180 cm 在男性分佈機率密度遠高於女性， $P_{\text{male}} > P_{\text{female}}$，故判定為 **male**。

---

## 7. 交叉驗證（Cross Validation）時的補值陷阱（p.8）★｜影片 21:28–25:13

![p.8 Caveat in Handling Missing Data during Cross Validation](img/missing_data/p08.png)

> 老師：「在進行 cross validation 的時候也要特別小心，不要把 missing data 攪在裡面……會讓你的 cross validation 過於樂觀，算出來的 accuracy 都會變比較高……這樣做（Approximate method）是錯的！」（21:35–22:57）

以留一交叉驗證（Leave-One-Out CV）或 $K$-fold CV 為例，比較兩種作法：

| 方法 | 執行步驟 | 優缺點與正確性 |
|---|---|---|
| **Approximate method（近似法）** | 1. 先對**整個資料集**做缺漏值補值（Mean／Median／MICE）<br>2. 再執行 Cross Validation | **速度快，但是錯誤的！**<br>補值階段已經「偷看到」測試 fold 的資料（**資料洩漏 Data Leakage**），違反 CV 隔離原則，導致評估出的準確率**過於樂觀（偏高）**（22:13–23:23） |
| **Exact method（精確法）** | 1. **蓋牌**：先將一個 fold 藏起來當測試集（完全不可被補值或模型看到）<br>2. 只用剩餘的訓練集進行補值與建模<br>3. 取出藏起來的測試 fold 評估（若測試 fold 自身也有缺漏值，則套用 **p.7 方法**補值再分類）<br>4. 回到步驟 1，換下一個 fold 重複直到完成 | **速度慢、流程繁瑣，但才是完全正確的做法**（23:27–25:05） |

---

## 8. 直接刪除特徵或資料筆（p.9）★｜影片 25:13–29:35

![p.9 Delete Features or I/O Pairs](img/missing_data/p09.png)

> 老師：「假設這個 missing data ratio 非常高，而且 data 也非常大，我們能不能把包含 missing data 比較多的 feature 或 data pair 直接砍掉……這跟演算法裡面的 maximum coverage problem 很接近，通常就用一個 greedy 的 search 來找。」（25:17–29:17）

### 適用前提
- **缺漏率（missing data ratio）很高**，**且資料集夠大**（維度高或筆數多）。若原始資料集本來就不大，直接刪除會損失太多珍貴資料（25:17–25:45、29:27–29:33）。

### 兩種執行方式
1. **直覺視覺化法（Heuristic）**：
   - 畫出「各特徵的 missing data ratio」或「各 I/O pair 的 missing data ratio」長條／折線圖，直接刪除缺漏率異常高（接近 1）的列或行（26:23–27:19）。
2. **最佳化問題建模（Maximum Coverage Problem）**：
   - 給定刪除數量上限 $n$（📝 注意：此處 $n$ 指要刪除的特徵數或資料筆數，與 p.3 代表資料總筆數的 $n$ 意義不同），挑選刪除 $n$ 個特徵（列）或 $n$ 個 I/O pairs（行），使剩下的**整體缺漏率（overall missing data ratio）最小化**（等價於**整體有效資料率 overall regular data ratio 最大化**）（27:21–28:17）。
   - 此問題對應演算法領域的 **Maximum Coverage Problem**（NP-hard，不易求精確最佳解），實務上通常採用 **Greedy search（貪婪搜尋）** 啟發式求解（28:19–29:17）。

### 投影片兩張矩陣圖數字驗算（ $d = 6, n_{\text{data}} = 10$，共 $60$ 格）
- **左圖（適合刪特徵／列）**：
  - 缺漏格數（由第 1 列至第 6 列）： $8 + 8 + 1 + 2 + 1 + 1 = 21$ 格 → **Missing data ratio $= 21/60 = 35.0\%$**（與投影片相符）。
  - 📝 **刪除效果驗算**：若直接刪除缺漏最嚴重的前 2 個特徵（各缺 8/10），剩下 $4 \times 10 = 40$ 格中僅剩 $5$ 格缺漏，整體缺漏率大幅降至 **$5/40 = 12.5\%$**。
- **右圖（適合刪資料筆／行）**：
  - 缺漏格數（由第 1 行至第 10 行）： $1 + 0 + 1 + 0 + 0 + 1 + 0 + 1 + 5 + 5 = 14$ 格 → **Missing data ratio $= 14/60 \approx 23.33\%$**（與投影片相符）。
  - 📝 **刪除效果驗算**：若直接刪除最後 2 筆資料（各缺 5/6），剩下 $6 \times 8 = 48$ 格中僅剩 $4$ 格缺漏，整體缺漏率大幅降至 **$4/48 \approx 8.33\%$**。

---

## 9. 影片總結（p.10）｜影片 29:35–31:11

> 老師：「在測試方面也要特別小心，evaluation of test input with missing data 它不是非常 straightforward，你要假設它分別屬於每一類，然後再去評估屬於每一類的機率有多高。」（30:41–30:53）

本段影片三大重點回顧：
1. **真實世界資料的前置關鍵**：缺漏值補值是處理真實資料（real-world data）不可或缺的第一步（important first task）。
2. **用機器學習幫機器學習補資料**：可利用分類或迴歸模型（如 MICE）進行缺漏值補值，再進入最終的機器學習任務（final ML task）。
3. **測試輸入補值並不直覺**：含缺漏值的測試資料評估須謹慎處理（如 p.7 的假設各類別再比較機率／概似度）。

> （影片至此結束；以下 **p.11–p.18** 皆為影片未講解之投影片，標註 `🔇`，所有講解、推導與計算驗算皆由筆記補充 📝）

---

## 10. 從直方圖到機率密度函數（p.11）🔇

![p.11 From Histogram to PDF](img/missing_data/p11.png)

- **流程**：`Data → Histogram → PDF`
- 📝 **補充講解**：
  - 投影片左圖（`Data histogram`）呈現原始資料的次數直方圖（縱軸為 `Counts`）與平滑擬合曲線（多峰分佈，如核密度估計 KDE 或高斯混合模型 GMM）。
  - 右圖（`1D Gaussian PDF identified by MLE`）則是將直方圖面積正規化（使總面積為 $1$）後，以最大概似估計（MLE）配適一維高斯機率密度函數（PDF） $f(x)$。
  - **為何放這頁？** 作為 p.12–p.14 的橋梁：將離散樣本的統計量（Mean、Median、Mode）推廣到**連續機率密度函數 $f(x)$** 上的數學定義。

---

## 11. Mean、Median、Mode 與偏態分佈（p.12）🔴🔇★★

![p.12 About Mean, Median, Mode](img/missing_data/p12.png)

> ⚠️ 本頁有 **`Quiz!`** 標籤，但影片未涵蓋（🔇），務必熟記三者定義與三大偏態分佈的大小順序！

### 分佈的代表數值（Representative Numbers of Distributions）
- **Mean（平均數）**：所有樣本的算術平均（Average of samples）， $\bar{x} = \frac{1}{n}\sum_{i=1}^n x_i$。
- **Median（中位數）**：將樣本排序後位於正中央的數值（Middle number of sample after sorting；偶數筆則取中間兩數平均）。
- **Mode（眾數）**：樣本中出現次數最多的數值（Most-appearing number of samples；在連續分佈中即 PDF 最高峰的位置）。

### 三大偏態分佈下的大小關係（必背考點 🔴）

| 分佈類型 | 尾巴方向 | Mean / Median / Mode 大小關係 | 常見實例 📝 |
|---|---|---|---|
| **Negatively Skewed（負偏態／左偏，Left Skewed）** | 左尾拉長（存在極端**小**值） | $\text{mean} < \text{median} < \text{mode}$ | 簡單考試的成績分佈（多數人高分，少數人極低分）；p.14 梯形分佈 |
| **Symmetrical Distribution（對稱分佈）** | 左右對稱 | $\text{mean} = \text{median} = \text{mode}$ | 常態分佈（高斯分佈）、成人同性別身高分佈 |
| **Positively Skewed（正偏態／右偏，Right Skewed）** | 右尾拉長（存在極端**大**值） | $\text{mean} > \text{median} > \text{mode}$ | **個人收入（income）**、房價分佈（呼應 p.5 🔴） |

📝 **記憶口訣與直覺（不要背反！）：**
1. **左偏／右偏看「長尾巴（tail）」的方向**，不是看山峰的位置（左尾長＝左偏＝負偏態；右尾長＝右偏＝正偏態）。
2. **三個代表數的排序規律**：
   - **Mode** 永遠固定在**最高峰**；
   - **Mean** 最容易被長尾巴的極端值「拉向尾巴方向」；
   - **Median** 夾在兩者之間（對單峰偏態分佈通常成立）。
   - 因此看尾巴指向哪邊，**Mean 就在最靠近尾巴的那一側**！

📝 **離散樣本數值驗算例（Python 驗算）：**
- **左偏樣本** $[1, 9, 10, 11, 11, 12]$： $\text{mean} = 9 < \text{median} = 10.5 < \text{mode} = 11$。
- **對稱樣本** $[1, 2, 3, 3, 4, 5]$： $\text{mean} = 3 = \text{median} = 3 = \text{mode} = 3$。
- **右偏樣本** $[1, 2, 2, 3, 4, 12]$： $\text{mean} = 4 > \text{median} = 2.5 > \text{mode} = 2$。

---

## 12. 連續分佈上的 Mean、Median、Mode 定義（p.13）🔇★

![p.13 Definitions of Mean, Median, and Mode over Distributions](img/missing_data/p13.png)

給定隨機變數 $x$ 的機率密度函數（或未正規化的 PDF-like 函數） $f(x) \ge 0$：

1. **眾數（Mode）**：使密度函數 $f(x)$ 達到最大值的 $x$
   $$x_{\text{mode}} = \arg\max_{x} f(x)$$
2. **中位數（Median）**：使左側面積與右側面積差距最小（即左右面積相等）的切點 $u$
   $$x_{\text{median}} = \arg\min_{u} \left\lvert \int_{-\infty}^{u} f(x)\,dx - \int_{u}^{\infty} f(x)\,dx \right\rvert$$
3. **平均數（Mean）**：以 $f(x)$ 為權重的加權平均（幾何上即圖形面積的**重心／質心 $x$ 座標**）
   $$x_{\text{mean}} = \frac{\int_{-\infty}^{\infty} x f(x)\,dx}{\int_{-\infty}^{\infty} f(x)\,dx}$$
   > 投影片特別以橘色框指向 $x_{\text{mean}}$ 標註：**`Always a single number!`**

📝 **補充關鍵細節（為何要寫分母 $\int_{-\infty}^{\infty} f(x)\,dx$？為何只有 Mean 保證是單一數值？）：**
- **為何保留分母 $\int_{-\infty}^{\infty} f(x)\,dx$？**
  - 對標準 PDF 而言，分母恆等於 $1$，式子退化為期望值 $E[X] = \int_{-\infty}^{\infty} x f(x)\,dx$。
  - 若題目給的是**未正規化的 PDF-like histogram**（總面積 $\neq 1$，例如 p.14 總面積為 $15$），加上分母就能**直接套用而不必先將 $f(x)$ 除以總面積**！同樣地， $x_{\text{median}}$ 寫成「左右積分差最小」對未正規化函數也直接成立（等價於 $\int_{-\infty}^{u} f(x)\,dx = \frac{1}{2}\int_{-\infty}^{\infty} f(x)\,dx$）。
- **為何標註 `Always a single number!`？**
  - **$x_{\text{mean}}$**：只要積分存在（收斂），計算出來**永遠是唯一的單一數值**。
  - **$x_{\text{mode}}$**：未必唯一！雙峰分佈會有兩個 mode；平頂分佈（如 p.14 在 $[4,7]$ 為水平線）甚至會有一整個**區間**都是 mode。
  - **$x_{\text{median}}$**：若分佈中間有 $f(x) = 0$ 的斷開區間（例如兩塊分離的區塊各自面積占一半），則該空白區間內的每一點都使左右面積相等，故 median 亦未必唯一。

---

## 13. 連續分佈計算習題（p.14）🔇★

![p.14 Exercise](img/missing_data/p14.png)

> **題目**：Compute the mean, median, and mode of the following PDF-like histogram.

📝 **完整手算詳解（已用 Python 分數精確驗算）：**

### 步驟 1：寫出分段函數 $f(x)$ 與總面積
由圖中標示頂點 $(0, 0) \to (4, 3) \to (7, 3) \to (7, 0)$，此圖形由左側直角三角形 $[0, 4]$ 與右側長方形 $[4, 7]$ 組成：
$$f(x) = \begin{cases} \dfrac{3}{4} x, & 0 \le x \le 4 \\ 3, & 4 \le x \le 7 \\ 0, & \text{otherwise} \end{cases}$$

計算總面積（即 $x_{\text{mean}}$ 的分母）：
- 左側三角形面積： $A_1 = \dfrac{1}{2} \times 4 \times 3 = 6$
- 右側長方形面積： $A_2 = (7 - 4) \times 3 = 9$
- 總面積： $\displaystyle \int_{-\infty}^{\infty} f(x)\,dx = A_1 + A_2 = 6 + 9 = 15$

### 步驟 2：求 Mode（眾數）
$f(x)$ 的最大值為 $3$，在整個閉區間 $x \in [4, 7]$ 上都達到最大值：
$$x_{\text{mode}} \in [4, 7] \quad \text{（為一區間，非單一數值！）}$$

### 步驟 3：求 Median（中位數）
總面積的一半為 $\dfrac{15}{2} = 7.5$。
- 因左側三角形面積 $A_1 = 6 < 7.5$，故 $x_{\text{median}} = u$ 必落在右側長方形區間 $[4, 7]$ 內。
- 令 $x \le u$ 的累積面積等於 $7.5$：
  $$6 + 3(u - 4) = 7.5 \implies 3(u - 4) = 1.5 \implies u - 4 = 0.5 \implies x_{\text{median}} = 4.5$$

### 步驟 4：求 Mean（平均數）
**方法 A：直接積分**
$$\int_{0}^{4} x \cdot \frac{3}{4}x\,dx = \frac{3}{4}\left[\frac{x^3}{3}\right]_{0}^{4} = \frac{64}{4} = 16$$
$$\int_{4}^{7} x \cdot 3\,dx = 3\left[\frac{x^2}{2}\right]_{4}^{7} = \frac{3}{2}(49 - 16) = \frac{99}{2} = 49.5$$
$$x_{\text{mean}} = \frac{16 + 49.5}{15} = \frac{65.5}{15} = \frac{131}{30} \approx 4.3667$$

**方法 B：面積重心速算（考試驗算超快！）**
- 直角三角形 $[0, 4]$（高在右側 $x=4$）之重心在 $x_1 = \dfrac{2}{3} \times 4 = \dfrac{8}{3}$，面積 $A_1 = 6$。
- 長方形 $[4, 7]$ 之重心在 $x_2 = \dfrac{4 + 7}{2} = 5.5$，面積 $A_2 = 9$。
- 整體加權重心：
  $$x_{\text{mean}} = \frac{A_1 x_1 + A_2 x_2}{A_1 + A_2} = \frac{6 \times \frac{8}{3} + 9 \times 5.5}{6 + 9} = \frac{16 + 49.5}{15} = \frac{131}{30} \approx 4.3667$$

### 結果整理與偏態驗證
- **Mean**： $\dfrac{131}{30} \approx 4.3667$（單一數值）
- **Median**： $4.5$
- **Mode**： $[4, 7]$
- **偏態檢查**：圖形左側斜坡形成長左尾，屬於**左偏（負偏態）分佈**，結果滿足 $x_{\text{mean}} (4.367) < x_{\text{median}} (4.5)$，且高峰區間在右側 $[4, 7]$，完全呼應 p.12 🔴！

---

## 14. 測試輸入補值的幾何視覺化（p.15–p.16）🔇

![p.15 Visualization on Test Input Imputing](img/missing_data/p15.png)

![p.16 Visualization on Test Input Imputing](img/missing_data/p16.png)

📝 **補充講解（GHW 資料集與二維特徵空間直覺）：**
- **p.15（GHW：Gender-Height-Weight 資料集）**：橫軸為身高 `height`（cm）、縱軸為體重 `weight`（kg），藍點為 `female`、紅點為 `male`，兩變數高度正相關。
  1. **正常輸入 `(180, 85)` → Gender?**
     - 對應圖上唯一座標點 $(180, 85)$，直接落在紅色（male）資料團核心 → 判為 **male**。
  2. **缺少體重 `(180, NaN)` → Gender?**
     - 幾何上代表未知點落在**鉛直線 `height = 180`** 上。
     - 套用 p.7 邏輯：分別以 male 與 female 類別條件在 `height = 180` 附近補值（男性約 $85\text{–}90\text{ kg}$；女性資料點在 180 cm 處極少、密度趨近於 0），比較兩類別的機率／概似度（或沿體重積分取邊際密度 $p(\text{height}=180 \mid C_k)$）→ 判為 **male**。
  3. **缺少身高 `(NaN, 85)` → Gender?**
     - 幾何上代表未知點落在**水平線 `weight = 85`** 上。
     - 觀察水平線 `weight = 85` 穿過的分佈：幾乎全為紅點（male，對應身高約 175–185 cm），藍點（female）極少超過 80 kg → 判為 **male**。
- **p.16（抽象二維分類示意圖）**：
  - 橫軸 $X$、縱軸 $Y$，兩類別（藍色 `×` 與粉紅色 `○`）呈正相關斜向分佈。
  - 此頁供課堂示範：當測試點缺少 $Y$（僅知 $X = x_0$）時，沿鉛直線 $X = x_0$ 針對各類別找鄰近點補值並比較分類機率／概似度；缺少 $X$（僅知 $Y = y_0$）時則沿水平線 $Y = y_0$ 處理。

---

## 15. 缺漏值補值的系統化架構（p.17）🔇★

本頁將各種補值法（含 p.5、p.6 與 p.18 考題）歸納為標準的**兩大步驟**：

1. **步驟一：決定鄰域（Determine neighborhood）**——找出要用哪些已知樣本來推估缺漏值
   - **1D input**：依單一相關特徵決定鄰居（例如只依「身高」或「年齡」排序找左右相鄰兩點，見 p.18 c、d、f 題）。
   - **2D input**：依兩個特徵共同決定鄰域（例如同時考慮身高與年齡）。
   - **K-nearest neighbor（KNN）**：計算特徵距離，取最近的 $K$ 個樣本（見 p.18 e 題的 2-NN）。
   - **All**：納入群組內所有已知樣本（例如 p.18 a、b 題的同性別全部平均、同性別同類別全部平均，或使用全域資料做迴歸）。
2. **步驟二：推導數值（Derive the value）**——由選出的鄰域樣本算出補值
   - **Nearest**：取最近鄰的值（1-NN）或 $K$ 個最近鄰的平均／眾數。
   - **Linear interpolation（線性內插）**：利用目標值左右兩側最接近的相鄰樣本 $(x_1, y_1)$ 與 $(x_2, y_2)$ 做線性內插：
     $$\hat{y} = y_1 + \frac{x - x_1}{x_2 - x_1}(y_2 - y_1)$$
   - **Model-based（模型導向）**（投影片標註 `Give examples...`）：
     - 📝 **常見範例**：線性迴歸（Linear Regression）、多項式迴歸（Polynomial Regression）、決策樹（Decision Tree）、羅吉斯迴歸（Logistic Regression）、MICE（p.6）等。

---

## 16. 缺漏值補值計算範例：歷屆考題 Problem 96（p.18）🔇★

![p.18 Missing Value Imputation: Example](img/missing_data/p18.png)

> ⚠️ 本頁為**歷屆考題截圖（`96. (20%) Missing value imputation`）**，雖無 `Quiz!` 標籤且影片未涵蓋（🔇），但直接測驗 p.5 🔴（群組補值）與 p.17（鄰域與內插）的所有核心計算，強烈建議親手算過每一小題！

### 題目資料整理（Column-major：共 9 筆資料）

| Feature name \ Data index | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| **Gender** | ♂ | ♀ | ♂ | ♂ | ♀ | ♀ | ♀ | ♂ | ♂ |
| **Age** | 15 | 30 | 40 | 65 | 45 | 11 | 55 | 20 | 50 |
| **Height (cm)** | 165 | 130 | 158 | 175 | 164 | 148 | 168 | 185 | 172 |
| **Weight (kg)** | 50 | 50 | 60 | 65 | 50 | 35 | 55 | 85 | **$X_1$** |
| **Monthly income (k)** | 2 | 80 | 60 | 120 | **$X_2$** | 2 | 100 | 30 | 90 |
| **BloodType** | A | B | O | AB | A | B | O | AB | B |
| **Class** | 1 | 3 | 1 | 2 | 3 | 1 | 3 | 2 | 1 |

**兩個待求缺漏值的屬性摘要：**
- **$X_1$**：第 **9** 筆資料的 **Weight (kg)**，已知 `Gender = ♂`、`Age = 50`、`Height = 172`、`Income = 90`、`BloodType = B`、`Class = 1`。
- **$X_2$**：第 **5** 筆資料的 **Monthly income (k)**，已知 `Gender = ♀`、`Age = 45`、`Height = 164`、`Weight = 50`、`BloodType = A`、`Class = 3`。

---

### 📝 逐題完整手算詳解（全部經 Python 精確驗算）

#### (a) Find $X_1$ based on same-gender average
- 篩選 `Gender = ♂` 且 Weight 已知的資料：Index **1, 3, 4, 8**（對應體重 $50, 60, 65, 85$）。
- 取平均：
  $$X_1 = \frac{50 + 60 + 65 + 85}{4} = \frac{260}{4} = \mathbf{65}\text{ (kg)}$$

#### (b) Find $X_1$ based on same-gender/class average
- 篩選 `Gender = ♂` **且** `Class = 1` 且 Weight 已知的資料：Index **1, 3**（對應體重 $50, 60$）。
- 取平均：
  $$X_1 = \frac{50 + 60}{2} = \frac{110}{2} = \mathbf{55}\text{ (kg)}$$

#### (c) Find $X_1$ based on same-gender height-dependent linear interpolation
- 篩選 `Gender = ♂` 且 Weight 已知的資料，依 **Height** 由小到大排序：
  - Index 3： $(158, 60)$
  - **Index 1： $(165, 50)$**
  - **Index 4： $(175, 65)$**
  - Index 8： $(185, 85)$
- 目標身高為 $h = 172$，落在 $165$ 與 $175$ 之間，取左右最相鄰兩點 $(165, 50)$ 與 $(175, 65)$ 做線性內插：
  $$X_1 = 50 + \frac{172 - 165}{175 - 165} \times (65 - 50) = 50 + \frac{7}{10} \times 15 = 50 + 10.5 = \mathbf{60.5}\text{ (kg)}$$

#### (d) Find $X_2$ based on age-dependent linear interpolation
- 注意本題**未限制性別**，納入所有 Monthly income 已知的 8 筆資料，依 **Age** 由小到大排序：
  - Index 6 (♀)： $(11, 2)$
  - Index 1 (♂)： $(15, 2)$
  - Index 8 (♂)： $(20, 30)$
  - Index 2 (♀)： $(30, 80)$
  - **Index 3 (♂)： $(40, 60)$**
  - **Index 9 (♂)： $(50, 90)$**
  - Index 7 (♀)： $(55, 100)$
  - Index 4 (♂)： $(65, 120)$
- 目標年齡為 $a = 45$，落在 $40$ 與 $50$ 之間，取左右相鄰兩點 $(40, 60)$ 與 $(50, 90)$ 做線性內插：
  $$X_2 = 60 + \frac{45 - 40}{50 - 40} \times (90 - 60) = 60 + \frac{5}{10} \times 30 = 60 + 15 = \mathbf{75}\text{ (k)}$$

#### (e) Find $X_2$ based on same-gender age-dependent 2-nearest-neighbor average
- 篩選 `Gender = ♀` 且 Monthly income 已知的資料（共 3 筆），計算與目標年齡 $a = 45$ 的距離 $\lvert \text{Age} - 45 \rvert$：
  - **Index 7**：Age $= 55$，Income $= 100$，距離 $= \lvert 55 - 45 \rvert = 10$（第 1 近）
  - **Index 2**：Age $= 30$，Income $= 80$，距離 $= \lvert 30 - 45 \rvert = 15$（第 2 近）
  - Index 6：Age $= 11$，Income $= 2$，距離 $= \lvert 11 - 45 \rvert = 34$（第 3 近）
- 取 2 個最近鄰（Index 7 與 Index 2）的平均：
  $$X_2 = \frac{100 + 80}{2} = \mathbf{90}\text{ (k)}$$

#### (f) Find $X_2$ based on same-gender age-dependent linear interpolation
- 同樣篩選 `Gender = ♀` 且 Monthly income 已知的資料，依 **Age** 排序：
  - Index 6： $(11, 2)$
  - **Index 2： $(30, 80)$**
  - **Index 7： $(55, 100)$**
- 目標年齡為 $a = 45$，落在 $30$ 與 $55$ 之間，取左右相鄰兩點 $(30, 80)$ 與 $(55, 100)$ 做線性內插：
  $$X_2 = 80 + \frac{45 - 30}{55 - 30} \times (100 - 80) = 80 + \frac{15}{25} \times 20 = 80 + 12 = \mathbf{92}\text{ (k)}$$

### 📝 小題對照與觀念提醒

| 小題 | 目標 | 篩選條件（Neighborhood） | 推導方式（Value） | 答案 |
|---|---|---|---|---|
| a | $X_1$ | 同性別（♂，All） | 平均 | **$65$** |
| b | $X_1$ | 同性別＋同類別（♂, Class 1，All） | 平均 | **$55$** |
| c | $X_1$ | 同性別（♂），1D 身高左右鄰點 | 線性內插 | **$60.5$** |
| d | $X_2$ | 不分性別，1D 年齡左右鄰點 | 線性內插 | **$75$** |
| e | $X_2$ | 同性別（♀），年齡 2-NN | 2-NN 簡單平均 | **$90$** |
| f | $X_2$ | 同性別（♀），1D 年齡左右鄰點 | 線性內插 | **$92$** |

- **必懂對比（e vs. f）**：兩題參考到的完全是同一組女性鄰居——Index 2（30 歲，80k）與 Index 7（55 歲，100k）。
  - **(e) 2-NN 平均**給予兩點相同權重（各 $0.5$），得 $90$；
  - **(f) 線性內插**等同於依距離反比加權（45 歲距 55 歲僅 10 歲、距 30 歲有 15 歲，故給 100k 權重 $\frac{15}{25} = 0.6$、給 80k 權重 $\frac{10}{25} = 0.4$），因此結果 $92$ 更偏向較近的 Index 7（100k）！
