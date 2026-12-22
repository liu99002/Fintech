# Performance Indices for Sequence Decoding（序列解碼效能指標）筆記

> 來源：`Performance indices for sequence decoding.pptx`（共 5 頁）＋ `Performance indices for sequence decoding.srt`（影片約 15:49）
> 講者：張智星教授（J.-S. Roger Jang）｜1014 週次課前預習影片

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 📝 | Claude 補充的推導、算例、DP 表格或考題提醒，不是投影片原文 |

> ⚠️ **錄影性質與考試範圍提醒**：本單元為 `1014` 週次張智星教授的課前預習影片（Performance Indices 系列之一，接續 Classification 與 Regression 之後）。投影片封面日期 `2025/10/18` 為自動更新日期欄位，影片中以過去式提及疫情期間陳時中每日記者會（`07:29–07:38`），屬於預錄並沿用的課前影片。影片內老師並未口頭提到考試或 Quiz，但 **p.4 標有「Quiz!」標籤**，且依張老師一貫出題原則「只要是數學都是容易考的東西」，p.3–p.5 的公式與計算（特別是中英混合 ASR 的 CER／WER／MER）皆建議熟練；實際考試範圍仍以本學期課堂公告為準。

---

## 🔴 考點總覽

★★ = 投影片有「Quiz!」標籤（本預習影片未口頭提及）；★ = 無標籤，但是回答 ★★ 題目必備的基礎公式／演算法或直接練習題。（本單元無 ★★★ 與 ⚪ 項目）

| 優先 | 投影片 | 要會什麼 | 老師原話／出處（影片時間） |
|---|---|---|---|
| ★★ | p.4 🔴 | 寫出 **WER、CER、MER** 的中英文切分單位定義，並對純中文與中英混合（Mix-code）ASR 句子正確計算三種錯誤率 | 投影片右上角標有 `Quiz!`；「算這些 error rate 因為使用的單位不一樣，算出的結果也不一樣」（07:14–07:20） |
| ★ | p.3 | 寫出 **WER 與 Accuracy 公式**（含 $D, I, S, N$ 意義）、說明為何 **Accuracy 可能為負**、理解以 **Edit Distance（DP）** 求解及其對稱性 $ed(x, y) = ed(y, x)$ | 「WER 的定義是 $D$ 叫 Deletion、 $I$ 叫 Insertion、 $S$ 叫 Substitution……除以 $N$ 就是標準答案的長度……Accuracy 就 $1 - \text{WER}$」（01:34–02:57）；「accuracy 會變成負數」（05:06）；「Edit distance 是 symmetric」（04:17） |
| ★ | p.5 | p.4 `Quiz!` 題型的直接練習：計算中英混合句的 CER、WER、MER，並留意嚴格字元比對下的異體字差異（`台` vs `臺`） | 「你可以算 CER、WER、算 MER，你可以自己去試看看，看算出來跟這邊的答案一不一樣」（15:36–15:41） |

---

## 1. 序列解碼簡介與常見應用（p.1–p.2）｜影片 00:01–00:56

> 老師：「前面講的 Performance Index 是譬如說分類 Classification 或是迴歸 Regression，但是 For Sequence Decoding 它的特性完全不一樣，所以有必要在這裡特別說明一下。」（00:05–00:18）

序列解碼（Sequence Decoding）的輸出是一個「不定長序列」，無法像分類或迴歸那樣逐點一對一比對，必須先做序列對齊才能衡量錯誤率。投影片列舉的常見範例（p.2）：

- **自動語音辨識（Automatic Speech Recognition, ASR）**（00:26–00:30）：最常見的應用，將語音轉為文字序列。
- **音訊事件偵測（Audio Event Detection）**（00:34–00:54）：在連續錄音中偵測各類聲音事件序列（例如鋸木頭、敲鐵鎚、鳥叫、音樂播放）。
- **摩斯密碼解碼（Decoding of Morse Code）**（00:56）：將長短訊號依序解碼為文字序列。

---

## 2. ASR 序列解碼準確率、WER 與編輯距離（p.3）｜影片 01:03–05:46

![p.3 Accuracy of Sequence Decoding in ASR](img/perf_seq/p03.png)

> 老師：「定義是 $D$ 叫 Deletion 就是刪除， $I$ 叫 Insertion 就是插入， $S$ 叫 Substitution 叫置換或者是代換；那這些個數除以 $N$， $N$ 就是你標準答案的長度……我們定義 Accuracy 就 $1 - \text{WER}$ 就是我們的準確度。」（01:38–02:57）

### 2.1 WER 與 Accuracy 公式

以英文 ASR 為例，通常以 **詞（word）** 為基本單位，定義 **詞錯誤率（Word Error Rate, WER）** 與 **準確率（Accuracy）**：

$$\mathrm{WER} = \frac{D + I + S}{N}, \qquad \mathrm{Accuracy} = 1 - \mathrm{WER}$$

| 符號 | 英文名稱 | 意義（以「標準答案 → 辨識結果」方向定義） |
|---|---|---|
| $D$ | Deletion（刪除） | 標準答案有、但 ASR 漏掉的單位數 |
| $I$ | Insertion（插入） | 標準答案沒有、但 ASR 多出來的單位數 |
| $S$ | Substitution（置換／代換） | 標準答案與 ASR 對應位置內容不同的單位數 |
| $N$ | Length of groundtruth | **標準答案（Groundtruth／Human-labeled Transcript）** 的總單位數 |

### 2.2 投影片算例（英文 ASR）

- **標準答案（Human-labeled Transcript）**：`How are you today John`（ $N = 5$ 個詞）
- **辨識結果（Speech Recognition Result）**：`How you a today Jones`（5 個詞）
- **對齊與錯誤統計（依投影片標示）**：
  - `are` 被漏掉 → $D = 1$
  - `a` 為多出 → $I = 1$
  - `John` 辨識成 `Jones` → $S = 1$
- **計算結果**（03:51–03:57）：

$$\mathrm{WER} = \frac{1 + 1 + 1}{5} = 60\% \implies \mathrm{Accuracy} = 1 - 60\% = 40\%$$

📝 **補充（最佳對齊不唯一，但最小編輯距離唯一）**：以上述兩句為例，除了投影片的 $(D=1, I=1, S=1)$（保留 `you`）外，將 `are → you`、`you → a`、`John → Jones` 全視為置換可得 $(D=0, I=0, S=3)$，總編輯次數同樣為 $3$，不影響 $\mathrm{WER} = 3/5 = 60\%$。若題目要求寫出個別的 $D, I, S$，建議優先保留相同詞（如投影片對齊 `you`）。

---

### 2.3 三大核心性質（Facts）

#### 性質一：Accuracy 可能為負（Counter intuitive!）

> 老師：「這個 WER 有時候會大於 1……就是你辨識出來它一直出現 hallucination，就錯了一堆字。比如說我的標準答案是『我到臺北』，那他辨識出來是『我到臺北北北北北北』一路北下去……這時候你的 WER 就會大於 1，這時候 Accuracy 1 減掉大於 1 的東西，Accuracy 會變成負數。」（04:34–05:06）

📝 **補充推導（為何 Accuracy 會變負？）**：
在標準答案（長度 $N$）與辨識結果的最佳對齊中，標準答案的每一個單位必屬於「正確比對（ $C$）」、「刪除（ $D$）」或「置換（ $S$）」三者之一，因此恆滿足：

$$C + D + S = N \implies D + S = N - C \le N$$

代入 Accuracy 公式可得：

$$\mathrm{Accuracy} = 1 - \frac{D + I + S}{N} = 1 - \frac{(N - C) + I}{N} = \frac{C - I}{N}$$

由上式可直接看出兩個重要結論：
1. 若沒有插入錯誤（ $I = 0$），則 $D + S \le N$，錯誤率必不超過 $100\%$，Accuracy 不會為負。
2. **$\mathrm{Accuracy} < 0 \iff I > C$**（插入錯誤數嚴格大於正確比對數），也就是 ASR 產生大量幻覺（hallucination）多輸出許多字詞時才會發生。

📝 **補充驗算算例（已用 Python 驗算）**：
- **例 A（老師口頭幻覺範例，以字元計，04:46–05:06）**：
  - Groundtruth：`我到臺北`（ $N = 4$）
  - ASR result：`我到臺北北北北北北`（多出 5 個「北」： $C = 4, D = 0, S = 0, I = 5$）
  - $\mathrm{CER} = \dfrac{0 + 5 + 0}{4} = 125.0\% \implies \mathrm{Accuracy} = 1 - 125.0\% = \mathbf{-25.0\%}$（亦符合 $\frac{C - I}{N} = \frac{4 - 5}{4} = -25.0\%$）
- **例 B（英文詞級幻覺範例）**：
  - Groundtruth：`Hello world`（ $N = 2$）
  - ASR result：`Hello uh um world yeah`（ $C = 2, D = 0, S = 0, I = 3$）
  - $\mathrm{WER} = \dfrac{3}{2} = 150.0\% \implies \mathrm{Accuracy} = 1 - 150.0\% = \mathbf{-50.0\%}$

---

#### 性質二：使用 Edit Distance（DP）求算 $D, I, S$（Computation intensive!）

> 老師：「你要算這個 deletion、insertion 跟 substitution，都要用這個 edit distance 這樣的一個方法來進行運算，基本上是 based on dynamic programming，所以它運算會比較花時間。」（05:18–05:34）

📝 **補充推導（Levenshtein Edit Distance DP 遞迴式與複雜度）**：
設標準答案序列為 $x = (x_1, x_2, \dots, x_N)$，辨識結果序列為 $y = (y_1, y_2, \dots, y_M)$，定義 $dp[i][j]$ 為將前綴 $x_{1..i}$ 轉換成 $y_{1..j}$ 所需的最小編輯距離（即最小 $D + I + S$）：

- **邊界條件**：
  $$dp[i][0] = i \quad (0 \le i \le N), \qquad dp[0][j] = j \quad (0 \le j \le M)$$
- **狀態轉移式**（對 $1 \le i \le N,\; 1 \le j \le M$）：
  $$dp[i][j] = \min\begin{cases} dp[i-1][j] + 1 & \text{（Deletion：刪除 } x_i\text{）} \\ dp[i][j-1] + 1 & \text{（Insertion：插入 } y_j\text{）} \\ dp[i-1][j-1] + \delta(x_i, y_j) & \text{（Match 或 Substitution）} \end{cases}$$
  其中 $\delta(x_i, y_j) = 0$（若 $x_i = y_j$）或 $1$（若 $x_i \neq y_j$）。
- **最終結果**：最小編輯距離 $ed(x, y) = dp[N][M]$，錯誤率 $= \dfrac{dp[N][M]}{N}$。
- **複雜度**：時間複雜度 $O(NM)$、空間複雜度 $O(NM)$（若僅需總距離、不需回溯個別 $D, I, S$，空間可降至 $O(\min(N, M))$）。面對長語音轉錄時呈平方級成長，故投影片指出「Computation intensive!」。

📝 **補充手算 DP 表格算例（以 p.3 英文題為例，已用 Python 驗算）**：
- 列（Row）＝ Groundtruth $x$：`How`, `are`, `you`, `today`, `John`（ $N = 5$）
- 欄（Col）＝ ASR result $y$：`How`, `you`, `a`, `today`, `Jones`（ $M = 5$）

| $dp[i][j]$ | $\varepsilon$ | `How` | `you` | `a` | `today` | `Jones` |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| $\varepsilon$ | **0** | 1 | 2 | 3 | 4 | 5 |
| `How` | 1 | **0** | 1 | 2 | 3 | 4 |
| `are` | 2 | **1** | 1 | 2 | 3 | 4 |
| `you` | 3 | 2 | **1** | **2** | 3 | 4 |
| `today` | 4 | 3 | 2 | 2 | **2** | 3 |
| `John` | 5 | 4 | 3 | 3 | 3 | **3** |

- **粗體回溯路徑**（從右下角 $dp[5][5] = 3$ 回到左上角 $dp[0][0] = 0$，對應投影片圖示）：
  1. $(0,0) \to (1,1)$：`How` = `How`（Match， $+0$）
  2. $(1,1) \to (2,1)$：往下，刪 `are`（**$D = 1$**， $+1$）
  3. $(2,1) \to (3,2)$：`you` = `you`（Match， $+0$）
  4. $(3,2) \to (3,3)$：往右，插 `a`（**$I = 1$**， $+1$）
  5. $(3,3) \to (4,4)$：`today` = `today`（Match， $+0$）
  6. $(4,4) \to (5,5)$：`John` → `Jones`（**$S = 1$**， $+1$）
- 得 $ed(x, y) = dp[5][5] = 3$， $\mathrm{WER} = 3 / 5 = 60\%$， $\mathrm{Accuracy} = 40\%$。
  （註：另一條最短路徑走主對角線 $(1,1)\to(2,2)\to(3,3)\to(4,4)\to(5,5)$，得 $S=3, D=0, I=0$，總和仍為 $3$。）

---

#### 性質三：Edit Distance 具對稱性（Symmetric）

> 老師：「這 Insertion、Deletion，你從這裡看過來這裡，或從這裡要把它變回這裡，兩個是對稱的，一邊是 Insertion 一邊就會 Deletion……Edit distance 是 symmetric，所以兩個字串 $x, y$ 中間 edit distance，會等於兩個字串把它調換，它算出來值會一模一樣。」（04:03–04:29）

$$ed(x, y) = ed(y, x)$$

- 老師講解算例時常以「將辨識結果改回標準答案（ASR → Groundtruth）」的方向敘述（例如 03:13–03:28、11:12–11:21），此時 $I$ 與 $D$ 的名稱會與「Groundtruth → ASR」方向互換，但分子 $D + I + S = ed(x, y)$ 完全不變。

📝 **考題易錯提醒（ $ed$ 對稱，但 WER／CER／MER 不對稱！）**：
雖然分子 $ed(x, y) = ed(y, x)$ 對稱，但錯誤率的分母固定為 **標準答案的長度 $N = \lvert x \rvert$**。只要標準答案與辨識結果長度不同（ $\lvert x \rvert \neq \lvert y \rvert$），將兩者對調會算出不同的錯誤率！
- 以 p.4 第二題 MER 為例：Groundtruth 有 6 個單位、ASR 有 7 個單位， $ed = 3$。
  - 正確（分母為 Groundtruth）： $\mathrm{MER} = 3 / 6 = 50.0\%$
  - 誤把分母代成 ASR 長度： $3 / 7 \approx 42.9\%$（**錯誤**）

---

## 3. 中英混合語音辨識錯誤率：WER、CER、MER（p.4）🔴｜影片 05:47–14:57

![p.4 Error Rate of Sequence Decoding in Mix-code ASR](img/perf_seq/p04.png)

> 老師：「各位記得 word 是詞不是字……因為使用的單位不一樣，算出的結果也不一樣。」（06:15、07:18–07:20）

### 3.1 三種錯誤率指標定義（必背）

英文天然以空白分隔「詞（word）」，但中文沒有詞界、常以「字（character）」為單位，中英夾雜（Mix-code）時則衍生出三種錯誤率指標（06:05–07:07）：

| 指標 | 英文全名 | 中文切分單位 | 英文切分單位 | 特色與適用情境 |
|---|---|---|---|---|
| **WER** | Word Error Rate | **詞（word）** | **詞（word）** | 中文須先斷詞（如「表格」「疫苗」為 1 詞）；斷詞結果會直接影響數值 |
| **CER** | Character Error Rate | **字元（character）** | **字元（character）** | 將英文單字拆成逐個字母（如 `iPhone` 拆成 6 字元）；對英文較不直覺 |
| **MER** | Mixed Error Rate | **字元（character）** | **詞（word）** | 專為中英混合（Mix-code）設計，兼顧中文以字計、英文以詞計的習慣（14:53–14:57） |

三者的共通計算公式皆為：

$$\text{Error Rate} = \frac{D + I + S}{N} = \frac{ed(\text{Groundtruth tokens},\; \text{ASR tokens})}{\text{Groundtruth token 總數 } N}$$

---

### 3.2 投影片算例 1：純中文（07:22–10:00）

老師說明這是疫情期間每日下午兩點陳時中記者會即時語音辨識實際發生的同音錯誤（07:27–07:44）：
- **Groundtruth**：`先` `填` `表格` `再` `打` `疫苗`（橘色底線標示分詞：共 6 詞、8 字）
- **ASR result**：`鮮甜` `表格` `再` `打` `疫苗`（橘色底線標示分詞：共 5 詞、8 字）

| 指標 | Groundtruth 切分（ $N$） | ASR 切分 | 編輯操作（GT → ASR） | 錯誤率（已 Python 驗算） |
|---|---|---|---|---|
| **CER** | `先,填,表,格,再,打,疫,苗`（ $N = 8$） | `鮮,甜,表,格,再,打,疫,苗` | `先`→`鮮`（S）、`填`→`甜`（S），共 $S = 2$ | $\dfrac{2}{8} = \mathbf{25.0\%}$ |
| **WER** | `先,填,表格,再,打,疫苗`（ $N = 6$） | `鮮甜,表格,再,打,疫苗` | `先`→`鮮甜`（S）、刪 `填`（D），共 $S = 1, D = 1$ | $\dfrac{1 + 1}{6} = \mathbf{33.3\%}$ |
| 📝 **MER** | 同 CER（純中文皆以字元計， $N = 8$） | 同 CER | 同 CER（ $S = 2$） | $\dfrac{2}{8} = \mathbf{25.0\%}$ |

---

### 3.3 投影片算例 2：中英混合 Mix-code（10:03–13:51）

- **Groundtruth**：`我` `有` `點` `喜歡` `iPhone`（投影片橘線斷詞：`我` / `有` / `點` / `喜歡` / `iPhone`）
- **ASR result**：`我` `優點` `喜歡` `哀` `鳳`（投影片橘線斷詞：`我` / `優點` / `喜歡` / `哀` / `鳳`）

| 指標 | Groundtruth 切分（ $N$） | ASR 切分 | 編輯操作（GT → ASR） | 錯誤率（已 Python 驗算） |
|---|---|---|---|---|
| **CER** | `我,有,點,喜,歡,i,P,h,o,n,e`（ $N = 11$） | `我,優,點,喜,歡,哀,鳳`（7 字元） | `有`→`優`（1S）；`i,P,h,o,n,e`→`哀,鳳`（2S + 4D = 6）；共 $S=3, D=4$ | $\dfrac{7}{11} \approx \mathbf{63.6\%}$ |
| **WER** | `我,有,點,喜歡,iPhone`（ $N = 5$） | `我,優點,喜歡,哀,鳳`（5 詞） | `有,點`→`優點`（1S + 1D = 2）；`iPhone`→`哀,鳳`（1S + 1I = 2）；共 4 次 | $\dfrac{4}{5} = \mathbf{80.0\%}$ |
| **MER** | `我,有,點,喜,歡,iPhone`（ $N = 6$） | `我,優,點,喜,歡,哀,鳳`（7 單位） | `有`→`優`（1S）；`iPhone`→`哀,鳳`（1S + 1I = 2）；共 $S=2, I=1$ | $\dfrac{3}{6} = \mathbf{50.0\%}$ |

> 📝 **細節註記**：
> 1. **口誤更正**：影片 `11:27` 處老師口頭把 $7/11$ 唸成「63.3%」，實為 $7/11 = 63.636\ldots\% \approx \mathbf{63.6\%}$（投影片 p.4 上印的是正確的 `63.6%`）。
> 2. **斷詞會大幅影響 WER**：投影片橘線將標準答案的「有點」切成 2 詞（`有`、`點`），把辨識結果的「哀鳳」切成 2 詞（`哀`、`鳳`），故得 $\mathrm{WER} = 4/5 = 80.0\%$；若改將「有點」與「哀鳳」各視為 1 詞，則會變成 $2/4 = 50.0\%$。**考試計算 WER 時，務必嚴格依照題目給定的斷詞（底線或空白）作答！**
> 3. **影片方向說明**：老師講 CER 時由 ASR 轉回 Groundtruth，故說「2 次 substitution 加上 4 次 insertion」（11:12–11:21），與表格中 GT → ASR 方向的「2 次 S + 4 次 D」總數皆為 $6$（加上 `有`↔`優` 的 $1$ 共 $7$）。

📝 **補充手算 DP 表格算例（p.4 例二 MER，已用 Python 驗算）**：
列（Row）＝ Groundtruth（ $N = 6$），欄（Col）＝ ASR result（ $M = 7$）：

| $dp[i][j]$ | $\varepsilon$ | `我` | `優` | `點` | `喜` | `歡` | `哀` | `鳳` |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $\varepsilon$ | **0** | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| `我` | 1 | **0** | 1 | 2 | 3 | 4 | 5 | 6 |
| `有` | 2 | 1 | **1** | 2 | 3 | 4 | 5 | 6 |
| `點` | 3 | 2 | 2 | **1** | 2 | 3 | 4 | 5 |
| `喜` | 4 | 3 | 3 | 2 | **1** | 2 | 3 | 4 |
| `歡` | 5 | 4 | 4 | 3 | 2 | **1** | 2 | 3 |
| `iPhone` | 6 | 5 | 5 | 4 | 3 | 2 | **2** | **3** |

- **回溯路徑**：`我`＝`我`（0）→ `有`→`優`（**S**, +1）→ `點`＝`點`（0）→ `喜`＝`喜`（0）→ `歡`＝`歡`（0）→ `iPhone`→`哀`（**S**, +1）→ 插 `鳳`（**I**, +1），共 $dp[6][7] = 3$，得 $\mathrm{MER} = 3/6 = 50.0\%$。

### 3.4 實務觀念（13:54–14:42）

> 老師：「當你有一個軟體廠商跟你講說我的語音辨識率到了 98%，你可以追著他們問你 98% 是什麼意思……真正的定義就是從這邊來。」（14:02–14:19）

同一個辨識結果（如「我優點喜歡哀鳳」），換不同指標就會從 $50.0\%$（MER）暴增到 $80.0\%$（WER）；即使只錯兩個同音字（「先填」→「鮮甜」），8 字句子的辨識率就掉到 $75\%$。因此評估 ASR 系統時，必須同時講明使用的是 WER、CER 還是 MER。

📝 **考試作答四步驟 SOP（可直接套用任何題目）**：
1. **切分單位（Tokenize）**：依題目要求（CER 全拆字元；WER 依題目底線或空白斷詞；MER 中文拆字、英文留整詞）寫出 Groundtruth 與 ASR 的 token 序列。
2. **數分母 $N$**：只數 **Groundtruth** 的 token 個數，切勿誤用 ASR 的長度。
3. **求最小編輯距離 $ed = D + I + S$**：短句可先對齊相同區段再逐段算編輯次數（長度 $a$ 與長度 $b$ 且完全不重疊的兩段，編輯距離必為 $\max(a, b)$，含 $\min(a, b)$ 次 Substitution 與 $\lvert a - b \rvert$ 次 Deletion/Insertion）；不確定時畫 DP 表確認。
4. **算比例並確認題意**：計算 $\text{Error Rate} = ed / N$；若題目問 **Accuracy**，記得再算 $1 - \text{Error Rate}$（可能為負）。

---

## 4. 課後練習：中英混合 ASR 錯誤率計算（p.5）｜影片 15:03–15:49

![p.5 Exercise: Error Rate of Sequence Decoding in ASR](img/perf_seq/p05.png)

> 老師：「這邊有 5 個詞，抱歉上面也是 5 個詞。那你可以算 CER、WER、算 MER，你可以自己去試看看，看算出來跟這邊的答案一不一樣。」（15:32–15:41）

### 題目

- **Groundtruth**：`Typhoon 不 要 來 台灣`
- **ASR result**：`颱風 不 要 來 臺灣`
- **投影片給定答案**： $\mathrm{CER} = \dfrac{2}{3}$（ $\dfrac{8}{12}$ originally）、 $\mathrm{WER} = \dfrac{2}{5}$、 $\mathrm{MER} = \dfrac{1}{2}$（ $\dfrac{3}{6}$ originally）

> 📝 **關鍵考場陷阱提醒（`台` vs `臺` 異體字）**：
> 請仔細觀察投影片最後兩個字——標準答案是「**台**灣」，而辨識結果是「**臺**灣」！在嚴格字元比對（未做異體字正規化）下，`台` $\neq$ `臺`，會在 CER、WER、MER 三個指標中**各多計 1 次 Substitution**！老師在影片結尾並未特別點破此處，若作答時漏看會直接少算 1 個錯誤。

### 📝 完整逐項驗算（已用 Python 驗算）

| 指標 | Groundtruth 切分（ $N$） | ASR 切分 | 編輯操作（GT → ASR） | 嚴格比對結果（符合投影片） | 若視為 `台`＝`臺`（比較用） |
|---|---|---|---|---|---|
| **CER** | `T,y,p,h,o,o,n,不,要,來,台,灣`（ $N = 12$） | `颱,風,不,要,來,臺,灣`（7 字元） | `Typhoon`(7)→`颱風`(2)：2S + 5D = **7**；`台`→`臺`：**1S**；合計 $S=3, D=5$（共 8） | $\dfrac{8}{12} = \mathbf{\dfrac{2}{3}} \approx 66.7\%$ | $\dfrac{7}{12} \approx 58.3\%$ |
| **WER** | `Typhoon,不,要,來,台灣`（ $N = 5$，依空白斷詞） | `颱風,不,要,來,臺灣`（5 詞） | `Typhoon`→`颱風`（**1S**）；`台灣`→`臺灣`（**1S**）；合計 $S = 2$ | $\mathbf{\dfrac{2}{5}} = 40.0\%$ | $\dfrac{1}{5} = 20.0\%$ |
| **MER** | `Typhoon,不,要,來,台,灣`（ $N = 6$） | `颱,風,不,要,來,臺,灣`（7 單位） | `Typhoon`(1)→`颱,風`(2)：1S + 1I = **2**；`台`→`臺`：**1S**；合計 $S=2, I=1$（共 3） | $\dfrac{3}{6} = \mathbf{\dfrac{1}{2}} = 50.0\%$ | $\dfrac{2}{6} = \dfrac{1}{3} \approx 33.3\%$ |
