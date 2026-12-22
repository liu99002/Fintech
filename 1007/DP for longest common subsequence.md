# Longest Common Subsequence（最長共同子序列，LCS）筆記

> 來源：`DP for longest common subsequence.ppt`（共 8 頁）＋ `DP for longest common subsequence.srt`（影片約 32:11）
> 講者：張智星（Roger Jang），台灣大學資訊工程系｜1007 週次（課前預習影片，往年課堂錄影）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🎤 | 老師在影片中親口說會考 |
| 📝 | 補充的推導、算例或說明，不是投影片原文 |

> ⚠️ **錄影年份與考試範圍說明**：本影片為張智星教授的**往年實體課堂錄影**（作為本週課前預習教材，影片中未提及確切錄影年份，投影片亦無日期欄位）。老師在影片中說的「今天會考的題目」（04:04）、「待會小考的時候，請助教到前面去監考」（11:05–11:07）、「待會考試就會考這一題」（17:21）皆屬**當年課堂小考**情境；本學期實際期中／期末考試範圍仍請以今年課堂公告為準。不過依張老師一貫的出題原則（「只要是數學都是容易考的東西」），DP 三部曲公式與手算填表回溯仍是本單元最核心的必熟考點。

---

## 🔴 考點總覽

★★★ = 有 `Quiz!` 標記且老師親口說會考；★★ = 只有 `Quiz!` 標記，或老師說「可能會考」；★ = 沒有標記，但為其他考點的基礎（不懂就答不出 ★★★ 題目）。

| 優先 | 投影片 | 要會什麼 | 老師原話（影片時間） |
|---|---|---|---|
| ★★★ | p.4 🔴🎤 | 完整寫出計算 $\text{lcs}(\vec{A}, \vec{B})$ 的 **DP 三部曲（3-step formula）**：1. Optimum-value function 定義、2. Recurrent formula（ $x=y$ 與 $x\neq y$）與 Boundary condition、3. Answer | 「Quiz，今天會考的題目，各位特別注意，Quiz right here。」（04:04–04:06）、「那因為我們 quiz 要考這一題，請你們花十秒鐘把它記下來」（10:44–10:47） |
| ★★★ | p.7 🔴🎤（解答見 p.8） | 給定兩個新字串（考試會換題目），建立 $(m+1)\times(n+1)$ 表格、先將第 0 列與第 0 行填 0、逐格填寫 DP 值與回溯箭頭（平手時可雙向標記），並回溯找出 LCS 長度與所有對應的 LCS 子序列（找 45° 對角線配對點） | 「然後因為待會考試就會考這一題」（17:21）、「好 Quiz 在這裡，但是 Quiz 的字串跟這一題是不一樣的，所以這一題是讓各位練習，到時候我會換不同的字串進去，各位要真的做一遍」（17:40–17:51） |
| ★ | p.5–p.6 | 理解遞迴式如何對應到二維格點的路徑方向（字元相等走 45° 對角線加 1；不相等比較水平 0° 與垂直 90° 取最大值），以及保留多條回溯路徑以找出多重 LCS | 「在走那個路徑的時候，就一旦碰到兩個相等，加 1 你就直接走主對角線；如果兩個不等，你就是要一個走水平、一個走垂直，那找出一個最大值把它放進去」（15:21–15:30）、「只要走 45 度角就是一個 match」（16:59） |
| ★ | p.2–p.3 | 掌握 Subsequence（不需連續）與 LCS 定義，並能說明暴力法為何有 $2^n$ 個子序列（指數時間）而需要改用 DP | 「假設這個 $X$ 是長度是 $n$，那每一個字元你可以選或不選，就會出現 $2^n$ 的 subsequence……暴力法是一個 exponential-time 的 algorithm，這個不好，太慢了」（03:30–03:55） |

---

## 1. LCS 定義與應用（p.1–p.2）｜影片 00:00–02:57

- **子序列（Subsequence）**：給定一個字串，從中**刪除任意個字元**（維持剩餘字元的原本相對順序）所留下的序列。
  - 範例： $s_1 = \texttt{uvwxyz}$，刪除 `v` 與 `x` 後得到 $s_2 = \texttt{uwyz}$，則稱 $s_2$ 是 $s_1$ 的一個 subsequence（00:23–00:51）。
- **最長共同子序列（Longest Common Subsequence, LCS）**：兩個字串共有的子序列中，長度最長者。
  - **相似度衡量（Similarity）**：兩字串之間的相似度可定義為其 LCS 的長度；LCS 越長，代表兩字串越相似（01:12–01:25）。
  - **投影片範例**： $\texttt{abcdefg}$ 與 $\texttt{xzackdfwgh}$ 的 LCS 為 **$\texttt{acdfg}$**（長度 5：**a**b**cd**e**fg** 與 xz**ac**k**df**w**g**h）。📝 Python 驗算確認 $\texttt{acdfg}$ 為此對字串的**唯一** LCS。
- **應用：Word 拼字建議（For word suggestion!）**（01:29–02:24）：
  - 概念上可在字典中找出與拼錯字有最長 LCS 的候選字。
  - 老師補充實務做法：字典通常有上萬個詞，若每次都逐一計算 LCS 速度太慢；實務上常將輸入字刪除少數字元後，直接透過 **Hash Table** 查詢字典中是否存在對應字詞。

📝 **補充（易混淆術語釐清）**：老師在 01:02 口頭將 LCS 稱為「最長的共同子字串」，但在演算法標準術語中兩者必須區分：
- **Subsequence（子序列）**：**不必連續**，只需保持原本前後順序（如 `uwyz` 是 `uvwxyz` 的 subsequence）。
- **Substring（子字串）**：**必須連續**（如 `uwyz` **不是** `uvwxyz` 的 substring）。

---

## 2. 暴力法與複雜度分析（p.3）｜影片 02:57–03:59

- **暴力法（Brute-Force Solution）步驟**：
  1. 列舉字串 $X$ 的所有 subsequences。
  2. 逐一檢查哪些也是字串 $Y$ 的 subsequence。
  3. 挑出長度最長者。
- **複雜度分析**（03:30–03:55）：
  - 若 $X$ 的長度為 $n$，每個字元都有「選」或「不選」兩種可能，共有 **$2^n$** 個 subsequences。
  - 當 $n = 100$ 時就有 $2^{100}$ 種組合，為**指數時間（exponential-time）演算法**，無法在合理時間內算完。

📝 **補充**：若 $\lvert X \rvert = n$、 $\lvert Y \rvert = m$，檢查單一子序列是否為 $Y$ 的子序列（雙指標掃描）需 $O(m)$ 時間，因此暴力法總時間複雜度為 $O(m \cdot 2^n)$。相較之下，後續動態規劃（DP）演算法只需 $O(mn)$ 多項式時間。

---

## 3. DP for LCS：三部曲公式（p.4）🔴🎤｜影片 03:59–12:46

![p.4 DP for LCS: 3-step Formula](img/dp_lcs/p04.png)

> 老師：「Quiz，今天會考的題目，各位特別注意，Quiz right here。」（04:04–04:06）
> 老師：「那因為我們 quiz 要考這一題，請你們花十秒鐘把它記下來……在記下來的過程中，當然你要了解啦，如果你了解的話，記憶就變成不是一件困難的事情。」（10:44–10:58）

### 作答範本：Three-step DP formula for computing $\text{lcs}(\vec{A}, \vec{B})$

> 符號說明： $\vec{A}, \vec{B}, \vec{p}, \vec{q}, \vec{a}, \vec{b}$ 上方的箭頭用來表示它們是**字串（向量記法）**（04:13–04:19）； $\vec{a}x$ 表示前綴字串 $\vec{a}$ 接上最後一個字元 $x$（例如 $\vec{p} = \texttt{DEFG}$ 時， $\vec{a} = \texttt{DEF}$、 $x = \texttt{G}$，10:07–10:33）； $[]$ 表示空字串。

1. **Optimum-value function**（最佳值函數）：
   $$\text{lcs}(\vec{p}, \vec{q}) \text{ is the length of LCS between string } \vec{p} \text{ and } \vec{q}.$$
2. **Recurrent formula**（遞迴式與邊界條件）：
   $$\text{lcs}(\vec{a}x, \vec{b}y) = \begin{cases} \text{lcs}(\vec{a}, \vec{b}) + 1, & \text{if } x = y \\ \max \begin{cases} \text{lcs}(\vec{a}x, \vec{b}) \\ \text{lcs}(\vec{a}, \vec{b}y) \end{cases}, & \text{if } x \neq y \end{cases}$$
   $$\text{Boundary condition : } \text{lcs}(\vec{a}, []) = \text{lcs}([], \vec{b}) = 0.$$
3. **Answer**（最終答案）：
   $$\text{lcs}(\vec{A}, \vec{B})$$

### 觀念與課堂 Q&A 重點

- **為何會收斂到邊界條件**（07:32–09:10）：設 $\lvert \vec{a}x \rvert = m$、 $\lvert \vec{b}y \rvert = n$，遞迴展開後的三個子問題規模分別為 $(m-1, n-1)$、 $(m, n-1)$、 $(m-1, n)$，字串長度皆嚴格縮短，最終必抵達其中一方為空字串 $[]$ 的邊界條件（LCS 長度為 0）。
- **只算得出長度，如何取得實際子序列？**（11:16–11:53）：學生提問此公式是否只能得出最長長度。老師確認 $\text{lcs}(\vec{p}, \vec{q})$ 定義為「數值（長度）」；要還原實際的 LCS 字串，必須透過後續的**填表（table filling）與回溯（backtracking）**。

📝 **補充推導（為何此遞迴式正確？最優子結構證明）**：
設 $Z = z_1 z_2 \dots z_k$ 為 $\vec{a}x$ 與 $\vec{b}y$ 的任一最長共同子序列（長度 $k$）：
1. **若 $x = y$**：必然滿足 $z_k = x = y$（若 $z_k \neq x$，則把 $x$ 接在 $Z$ 尾端可得長度 $k+1$ 的共同子序列，與最長矛盾）。去掉尾字元後， $z_1 \dots z_{k-1}$ 必為 $\vec{a}$ 與 $\vec{b}$ 的 LCS（否則若 $\vec{a}, \vec{b}$ 有更長共同子序列，尾端補上 $x$ 會比 $Z$ 更長）。故 $\text{lcs}(\vec{a}x, \vec{b}y) = \text{lcs}(\vec{a}, \vec{b}) + 1$。
2. **若 $x \neq y$**： $Z$ 的尾字元 $z_k$ 不可能同時等於 $x$ 又等於 $y$，因此至少有一者不在 $Z$ 中：
   - 若 $z_k \neq y$，則 $Z$ 必為 $\vec{a}x$ 與 $\vec{b}$ 的共同子序列，故 $k \le \text{lcs}(\vec{a}x, \vec{b})$；
   - 若 $z_k \neq x$，則 $Z$ 必為 $\vec{a}$ 與 $\vec{b}y$ 的共同子序列，故 $k \le \text{lcs}(\vec{a}, \vec{b}y)$。
   另一方面，兩子問題的任意共同子序列也是原問題的共同子序列，故 $k \ge \max\{\text{lcs}(\vec{a}x, \vec{b}),\, \text{lcs}(\vec{a}, \vec{b}y)\}$。兩側夾擠即得等式成立。

📝 **補充（索引版遞迴式與複雜度）**：寫程式或填 $(m+1)\times(n+1)$ 表格時，令 $A = a_1 \dots a_m$、 $B = b_1 \dots b_n$，定義 $dp[i][j] = \text{lcs}(A[1..i], B[1..j])$：
$$dp[i][j] = \begin{cases} 0, & \text{if } i = 0 \text{ or } j = 0 \\ dp[i-1][j-1] + 1, & \text{if } i,j > 0 \text{ and } a_i = b_j \\ \max(dp[i-1][j],\, dp[i][j-1]), & \text{if } i,j > 0 \text{ and } a_i \neq b_j \end{cases}$$
- **時間複雜度**： $O(mn)$（共填 $mn$ 格，每格 $O(1)$；回溯耗時 $O(m+n)$）。
- **空間複雜度**：保留整張表供回溯需 $O(mn)$；若只需 LCS 長度不需還原字串，滾動陣列可壓至 $O(\min(m, n))$。

---

## 4. 填表觀念：將 DP 視覺化為路徑搜尋（p.5）｜影片 12:46–15:39

![p.5 DP for LCS: Table Filling (1/2)](img/dp_lcs/p05.png)

> 老師：「in terms of pathfinding，你在走那個路徑的時候，就一旦碰到兩個相等，加 1 你就直接走主對角線；如果兩個不等，你就是要一個走水平、一個走垂直，那找出一個最大值把它放進去。」（15:18–15:30）

- **座標軸配置**：
  - X 軸（由左至右）：`String1 = prosperity`
  - Y 軸（**由下至上**）：`String2 = properties`
  - 任何 DP 問題皆可視為二維網格上的**路徑搜尋（path finding）**問題。
- **投影片兩點示範**：
  - **橘紅點** `('prosp', 'prop')`（13:36–14:25）：尾字元同為 `p`（ $x = y$），故由左下角 45° 對角線前一點加 1 而來：
    $$\text{lcs}(\texttt{prosp}, \texttt{prop}) = \text{lcs}(\texttt{pros}, \texttt{pro}) + 1$$
  - **藍點** `('pro', 'prope')`（14:30–15:13）：尾字元為 `o` 與 `e`（ $x \neq y$），故比較下方點（刪去 $y$）與左方點（刪去 $x$）取最大值：
    $$\text{lcs}(\texttt{pro}, \texttt{prope}) = \max\begin{cases} \text{lcs}(\texttt{pro}, \texttt{prop}) \\ \text{lcs}(\texttt{pr}, \texttt{prope}) \end{cases}$$

| 尾字元比較 | 遞迴式 | 前進方向（填表來源） | 回溯箭頭方向 |
|---|---|---|---|
| $x = y$（配對成功） | $\text{lcs}(\vec{a}, \vec{b}) + 1$ | 左下角 45° 主對角線 `+1` | 指向左下角 `↙`（45°） |
| $x \neq y$（配對失敗） | $\max\{\text{lcs}(\vec{a}x, \vec{b}),\, \text{lcs}(\vec{a}, \vec{b}y)\}$ | 比較左方（水平 0°）與下方（垂直 90°）取大者 | 指向較大者 `←` 或 `↓`（平手可兩者皆畫 `←↓`） |

---

## 5. 完整填表與多重 LCS 觀察（p.6）｜影片 15:39–17:15

![p.6 DP for LCS: Table Filling (2/2)](img/dp_lcs/p06.png)

> 老師：「只要走 45 度角就是一個 match……我們利用這個方式，就可以把它對應的 LCS 的字串找出來。」（16:59–17:06）

- **投影片兩大觀察（Observations）**：
  1. **可能存在多組等長 LCS**：`prosperity` 與 `properties` 的 LCS 長度為 **7**，透過保留多重回溯路徑（multiple back-tracking paths）可得兩組不同 LCS：**`properi`** 與 **`propert`**（16:32–16:40）。
  2. **45° 箭頭即配對點（Match）**：從右上角回溯至左下角時，凡是節點具有 **45° 對角線回溯路徑**（圖中以紅圈標出），即代表該格的 X 軸與 Y 軸字元相同，依序由左下往右上讀取所有紅圈字元即得 LCS。

📝 **補充驗證（Python 驗算 `prosperity` vs `properties`）**：
- 經 Python 逐格驗算，p.6 圖上 10×10 表格中全部 100 格數值皆正確，最右上角 `(10, 10)` 值為 7。
- 若保留所有平手箭頭，全表共有 **10 條**最佳回溯路徑，對應兩組相異 LCS（座標記為 `(X索引, Y索引):字元`，索引從 1 起算）：
  - **`properi`**（共 6 條路徑，p.6 粉紅線所繪為其中一條）：`(1,1):p` → `(2,2):r` → `(3,3):o` → `(5,4):p` → `(6,5):e` → `(7,6):r` → `(8,8):i`
  - **`propert`**（共 4 條路徑）：`(1,1):p` → `(2,2):r` → `(3,3):o` → `(5,4):p` → `(6,5):e` → `(7,6):r` → `(9,7):t`
- **讀圖注意**：p.6 的 MATLAB 圖只繪出 $10\times 10$ 內部格點，**省略了第 0 列與第 0 行**；因此位於第 1 列或第 1 行的配對點（如 `(1,1)` 紅圈 `1`、`(5,1)` 與 `(1,4)` 的綠框 `1`）因前驅落在被省略的第 0 列／第 0 行，圖上沒有畫出 `↙` 箭頭，手算填表時務必補畫第 0 列與第 0 行。

---

## 6. 課堂小考練習：手算填表與回溯（p.7）🔴🎤｜影片 17:15–30:03

![p.7 DP for LCS: Quiz for Table Filling](img/dp_lcs/p07.png)

> 老師：「然後因為待會考試就會考這一題……好 Quiz 在這裡，但是 Quiz 的字串跟這一題是不一樣的，所以這一題是讓各位練習，到時候我會換不同的字串進去，各位要真的做一遍。」（17:21、17:40–17:51）

### 填表標準作答步驟（Hints 與老師口頭細節）

1. **建立 $(m+1)\times(n+1)$ 矩陣**：若 `String1` 長度為 $m$、`String2` 長度為 $n$，額外多加一列與一行代表空字串 `[]`（本題 `about` 長 5、`aeiopu` 長 6，故建 $6 \times 7$ 表格）。
2. **先填邊界條件（Row 0 與 Column 0 全填 0）**：包含原點 `(0,0) = 0`。老師強調加這一層 0-layer 是為了讓後續所有格子統一套用「45° 加 1 或取水平／垂直最大」的規則，**不需在邊界寫額外的特例判斷**（28:53–29:27）。
3. **逐層填滿其餘格子（layer-by-layer manner）**（27:36–28:02）：
   - 可逐直行（由左至右、每行由下至上，老師課堂示範法）、逐橫列（由下至上、每列由左至右），或沿反對角線從左下往右上逐層填滿。
   - 填每格時同步畫出回溯箭頭：字元相同畫 `↙` 並填左下值加 1；字元不同填左方與下方的最大值，若兩者**平手則同時畫 `←` 與 `↓`**，以便回溯時找出所有可能路徑（21:16–21:31）。
4. **讀取長度與回溯字串**（26:59–27:32）：
   - 若題目**只問 LCS 長度**：不需記錄回溯箭頭，直接看最右上角 `(m, n)` 的數值即可。
   - 若題目要求**寫出 LCS 子序列**：從最右上角沿箭頭回溯至第 0 列或第 0 行，圈出所有 **45° 對角線 `↙`** 的格子，由左下往右上依序讀出字元即為 LCS。

### 課堂示範題完整填表：`String1 = about`（ $m=5$）vs `String2 = aeiopu`（ $n=6$）

> 以下表格依投影片座標方向排列（Y 軸由下而上為 `[] → a → e → i → o → p → u`，X 軸由左而右為 `[] → a → b → o → u → t`），並完整標出平手時的雙向箭頭（📝 經 Python 驗算與課堂 18:15–26:53 逐行演算完全一致）。

| Y \ X | `[]` (0) | `a` (1) | `b` (2) | `o` (3) | `u` (4) | `t` (5) |
|---|---|---|---|---|---|---|
| **`u` (6)** | 0 | 1 `↓` | 1 `←↓` | 2 `↓` | **3 `↙`** | 3 `←` |
| **`p` (5)** | 0 | 1 `↓` | 1 `←↓` | 2 `↓` | 2 `←↓` | 2 `←↓` |
| **`o` (4)** | 0 | 1 `↓` | 1 `←↓` | **2 `↙`** | 2 `←` | 2 `←` |
| **`i` (3)** | 0 | 1 `↓` | 1 `←↓` | 1 `←↓` | 1 `←↓` | 1 `←↓` |
| **`e` (2)** | 0 | 1 `↓` | 1 `←↓` | 1 `←↓` | 1 `←↓` | 1 `←↓` |
| **`a` (1)** | 0 | **1 `↙`** | 1 `←` | 1 `←` | 1 `←` | 1 `←` |
| **`[]` (0)** | 0 | 0 | 0 | 0 | 0 | 0 |

- **LCS 長度**：右上角 `(5, 6)` 的值為 **3**。
- **回溯路徑範例**（從 `(5, 6)` 出發，標粗體為 45° 配對點）：
  $$(5,6)\xrightarrow{\leftarrow} \mathbf{(4,6)[\texttt{u}]}\xrightarrow{\swarrow} (3,5)\xrightarrow{\downarrow} \mathbf{(3,4)[\texttt{o}]}\xrightarrow{\swarrow} (2,3)\xrightarrow{\leftarrow} (1,3)\xrightarrow{\downarrow} (1,2)\xrightarrow{\downarrow} \mathbf{(1,1)[\texttt{a}]}\xrightarrow{\swarrow} (0,0)$$
- **對應 LCS**：依序收集 45° 配對點 `(1,1)`、`(3,4)`、`(4,6)` → **`aou`**（📝 Python 驗算：雖然在 `(2,3)` 分岔出共 3 條最佳回溯路徑，但全部都經過同樣 3 個配對點，因此本題 LCS **唯一**為 `aou`）。

---

📝 **補充：考試模擬算例（含多重 LCS，Python 驗算）**

因老師預告考試會換新字串，以下設計一題同樣為 $5 \times 6$、但具有**兩組相異 LCS** 的模擬題，練習「平手保留雙箭頭」的完整回溯。

- **題目**：求 `String1 = trade`（ $m=5$）與 `String2 = traced`（ $n=6$）的 LCS 長度與**所有** LCS 子序列。
- **完整 $(5+1)\times(6+1)$ DP 表格與箭頭**：

| Y \ X | `[]` (0) | `t` (1) | `r` (2) | `a` (3) | `d` (4) | `e` (5) |
|---|---|---|---|---|---|---|
| **`d` (6)** | 0 | 1 `↓` | 2 `↓` | 3 `↓` | **4 `↙`** | 4 `←↓` |
| **`e` (5)** | 0 | 1 `↓` | 2 `↓` | 3 `↓` | 3 `←↓` | **4 `↙`** |
| **`c` (4)** | 0 | 1 `↓` | 2 `↓` | 3 `↓` | 3 `←↓` | 3 `←↓` |
| **`a` (3)** | 0 | 1 `↓` | 2 `↓` | **3 `↙`** | 3 `←` | 3 `←` |
| **`r` (2)** | 0 | 1 `↓` | **2 `↙`** | 2 `←` | 2 `←` | 2 `←` |
| **`t` (1)** | 0 | **1 `↙`** | 1 `←` | 1 `←` | 1 `←` | 1 `←` |
| **`[]` (0)** | 0 | 0 | 0 | 0 | 0 | 0 |

- **答案與全路徑回溯**（從右上角 `(5, 6) = 4` 出發，遇 `←↓` 分岔）：
  1. **往左分岔**（得 **`trad`**）：
     $$(5,6)\xrightarrow{\leftarrow} \mathbf{(4,6)[\texttt{d}]}\xrightarrow{\swarrow} (3,5)\xrightarrow{\downarrow} (3,4)\xrightarrow{\downarrow} \mathbf{(3,3)[\texttt{a}]}\xrightarrow{\swarrow} \mathbf{(2,2)[\texttt{r}]}\xrightarrow{\swarrow} \mathbf{(1,1)[\texttt{t}]}\xrightarrow{\swarrow} (0,0)$$
  2. **往下分岔**（得 **`trae`**，在 `(4,4)` 處另有兩條等價路徑皆匯聚回 `(3,3)`）：
     - 路徑 A： $(5,6)\xrightarrow{\downarrow} \mathbf{(5,5)[\texttt{e}]}\xrightarrow{\swarrow} (4,4)\xrightarrow{\leftarrow} (3,4)\xrightarrow{\downarrow} \mathbf{(3,3)[\texttt{a}]}\xrightarrow{\swarrow} \mathbf{(2,2)[\texttt{r}]}\xrightarrow{\swarrow} \mathbf{(1,1)[\texttt{t}]}\xrightarrow{\swarrow} (0,0)$
     - 路徑 B： $(5,6)\xrightarrow{\downarrow} \mathbf{(5,5)[\texttt{e}]}\xrightarrow{\swarrow} (4,4)\xrightarrow{\downarrow} (4,3)\xrightarrow{\leftarrow} \mathbf{(3,3)[\texttt{a}]}\xrightarrow{\swarrow} \mathbf{(2,2)[\texttt{r}]}\xrightarrow{\swarrow} \mathbf{(1,1)[\texttt{t}]}\xrightarrow{\swarrow} (0,0)$
- **結論**：LCS 長度為 **4**，共有兩組相異 LCS：**`trad`** 與 **`trae`**（全表共 3 條最佳回溯路徑）。

---

## 7. Quiz 解答與 MATLAB 視覺化（p.8）｜影片 30:03–32:11

![p.8 Quiz Solution](img/dp_lcs/p08.png)

> 本頁標題為「Quiz Solution」，視覺上並無 `Quiz!` 標籤框，為 p.7 練習題的標準解答與 MATLAB 繪圖示範。

- **MATLAB 繪圖工具**（30:10–30:54）：
  - 下載張老師的 **Machine Learning Toolbox**。
  - 在 MATLAB 中執行：`lcs('about', 'aeiopu', 1)`（第三個參數 `1` 代表開啟繪圖選項）。
- **MATLAB 繪圖與手算的兩點差異**（30:30–31:05）：
  1. **平手時只畫單一箭頭**：MATLAB 程式在水平與垂直值相同時只擇一記錄（由圖可見其優先選水平 `←`），不像手算時可雙向標記，因此單看粉紅路徑只會顯示其中一條最佳路徑。
  2. **第 0 列與第 0 行未繪出**：因此左下角 `(a, a)` 的紅圈 `1` 看不到指向 `(0,0)` 的 45° 箭頭；老師提醒：「1 可以想像從 (0,0) 這裡走過來，所以第一個也算」（31:05）。
- **收尾總結**（31:16–32:11）：LCS 本質上是 pathfinding 問題——每個格點依當前 X 軸與 Y 軸字元是否相等決定走 45° 對角線或水平／垂直；逐格填完即完整解出 DP 問題。
