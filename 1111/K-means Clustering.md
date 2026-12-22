# K-means Clustering（K-means 分群）筆記

> 來源：`K-means Clustering.pptx`（共 28 頁）＋ `K-means Clustering.srt`（影片約 1:17:45）
> 講者：張智星教授｜1111 週的 pre-class reading（課前預習影片）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🎤 | 老師在影片中親口說會考 |
| 🔇 | 投影片有，但影片中沒有講解 |
| 📝 | Claude 補充的推導、算例或更正，不是投影片原文 |

> ⚠️ **「今天 Quiz」與「期中考」指的是哪一次？**
> 這支影片是往年的上課錄影，裡面說的「今天 Quiz 要考」「期中考會考」指的是當年。
> 今年 11/11 上課時，張老師說 K-means 與 Hierarchical Clustering 是 pre-class reading：「這些等於是基本知識……K-means 當然就有一些數學在裡面……**我們的 final 裡面，可能就會出現一些類似的題目**」（演講影片 00:24–01:01）。
> 所以下面的考點都當作**期末考範圍**來準備。

---

## 🔴 考點總覽

★★★ = 有 Quiz 標籤，老師也親口說會考；★★ = 有 Quiz 標籤，或老師說「可能」會考。

| 優先 | 投影片 | 要會什麼 | 老師原話（影片時間） |
|---|---|---|---|
| ★★★ | p.2 🔴🎤 | 用文字說明 K-means 要解決的問題（輸入、輸出、要求） | 「在我們的 Quiz 就會問說 K-means 他的目標是什麼、這個問題的定義是什麼，你就可以用文字說明」（03:54） |
| ★★★ | p.4 🔴🎤 | 寫出目標函數 $J(X;C,A)$，說明 X、C、A 的意義與維度、A 的限制條件 | 「所以待會考的問題是 K-means 到底要解決什麼樣的問題……那接著他要你把目標函式寫出來……這個我只是跟各位講說會考這一題」（17:44–18:12） |
| ★★★ | p.8 🔴🎤 | 固定 C 求 A 的公式，**看懂 arg min 是什麼意思** | 「我們小考 quiz 就會出來，就出現一個 arg，你要想像那個是什麼意義」（32:14） |
| ★★★ | p.10 🔴🎤 | K-means 演算法的 4 個步驟 | 「這個也是我們今天會 quiz 會考的」（39:35） |
| ★★★ | p.18 🔴🎤 | True-color 與 Index-color 影像的定義、各自優點 | 「這是我們今天 Quiz 要考的問題，你要說明一下什麼叫 True Color Image、什麼叫 Index Color Image，然後它各有什麼優點」（56:03）；1:01:18 再說一次 |
| ★★★ | p.17 🔴🎤 | 影像壓縮率：before、after、 $\rho$ 的推導；c = 256 時 $\rho\approx 3$ | 「Quiz 沒有，今天沒有，但是你要知道期中考會考這一題」（1:00:48） |
| ★★ | p.7 🔴🎤 | Coordinate optimization 範例：偏微分、寫出 $x(y)$ 與 $y(x)$、輪流求解 | 「這個今天沒有考，但是可能期中考會出來」（21:38–21:45） |
| ★★ | p.9 🔴 | 固定 A 求 C 的公式（群中心 = 群內平均） | 只有 Quiz 標籤 |
| ★★ | p.11 🔴 | 另一種演算法：先給 initial clusters（A）再開始 | 只有 Quiz 標籤 |
| ★★ | p.12 🔴 | 為什麼 K-means 保證收斂 | 只有 Quiz 標籤（標在 “Convergence is guaranteed…” 這句旁邊） |
| ★★ | p.26 🔴🔇 | q×q 區塊壓縮的壓縮率公式 | 只有 Quiz 標籤；影片中說「這個我就不仔細講」（1:15:38） |
| ★★ | p.27 🔴🔴 | L1-norm 版本：中心改用 median；優點是較不受 outlier 影響 | 兩個 Quiz 標籤（各標一句）；影片講到這頁結尾斷掉，見第 17 節 |

另外老師在開場說：「我這邊投影片裡面幾乎每一頁都有 quiz，但是什麼東西會考、什麼東西不會考，這個來上課的人才會知道」（00:35）。

---

## 1. 問題定義（p.2）🔴🎤｜影片 00:50–04:20

![p.2 Problem Definition](img/kmeans/p02.png)

| | 內容 |
|---|---|
| Input | 一組 d 維空間中的資料 $X=\{x_1,x_2,\dots,x_n\}$；m：群的數目（number of clusters） |
| Output | m 個群中心 $C=\{c_1,c_2,\dots,c_m\}$，且 $m \ll n$ |
| Requirement | X 和 C 的差異要越小越好（因為要用 C 來代表 X） |

**作答範本（用文字說明）**，依老師 04:04 的示範說法：

> 給定 n 個 d 維的資料點（例如 100 個點），要找出 m 個代表點（群中心，例如 3 個），使得用這 m 個點來代表全部 n 個點時，整體誤差最小（誤差 = 每個點到它所屬群中心的距離平方總和）。因為 $m \ll n$，可以用少數點代表大量資料，所以能用在資料壓縮上。

- 維度（02:40–03:15）：每個 $x_i$、 $c_j$ 都是 d 維的行向量（column vector），所以 X 是 $d\times n$、C 是 $d\times m$。
  例：d = 2、n = 100、m = 3 → X 是 2×100，C 是 2×3。

## 2. 目標函數 Objective function（p.4）🔴🎤｜影片 06:39–11:40、15:55–19:10

![p.4 Objective Function](img/kmeans/p04.png)

目標函數又叫 **distortion（失真）**：用群中心代表原始資料，到底差了多少。

$$e_j=\sum_{x_i\in G_j}\|x_i-c_j\|^2 \qquad(\text{第 } j \text{ 群的誤差})$$

$$J(X;C,A)=\sum_{j=1}^{m}e_j=\sum_{j=1}^{m}\sum_{x_i\in G_j}\|x_i-c_j\|^2=\sum_{j=1}^{m}\sum_{i=1}^{n}a_{ij}\|x_i-c_j\|^2$$

| 符號 | 意義 | 大小 |
|---|---|---|
| $X=\{x_1,\dots,x_n\}$ | 資料集（固定不變，所以寫在分號前面） | $d\times n$ |
| $C=\{c_1,\dots,c_m\}$ | 群中心（要調整的參數） | $d\times m$， $m\ll n$ |
| $A$ | assignment matrix（分配矩陣，要調整的參數） | $n\times m$ |
| $G_j$ | 第 j 群（group） | |

**A 的限制條件**：

$$a_{ij}\in\{0,1\},\quad a_{ij}=1 \text{ iff } x_i\in G_j,\quad \text{with } \sum_{j=1}^{m}a_{ij}=1,\ \forall i$$

- 每個元素不是 0 就是 1。
- 每一列（橫列）加起來等於 1 → 每個點**只能屬於一群**，不能同時屬於兩群，也不能都不屬於。
- 用 $a_{ij}$ 取代「 $x_i\in G_j$」這個條件： $a_{ij}=0$ 的項乘起來是 0，等於沒加到。

老師用 p.5 的例子說明（n = 100、m = 3、d = 2，左邊是原始資料，右邊是分成 3 群的結果）：

![p.5 Example of n=100, m=3, d=2](img/kmeans/p05.png)

A 的樣子（老師 13:44–15:40 的例子，100 個點、3 群）：

```
          群1  群2  群3
點 1   [   0    1    0  ]   ← 點 1 屬於第 2 群
點 2   [   0    0    1  ]   ← 點 2 屬於第 3 群
點 3   [   0    0    1  ]
點 4   [   1    0    0  ]   ← 點 4 屬於第 1 群
 ⋮
點 100
```

**參數個數**：C 有 $d\cdot m$ 個，A 有 $n\cdot m$ 個（但有限制條件）。

- 例：d = 2、m = 3、n = 100 → C 有 6 個、A 有 300 個，看起來共 306 個（16:55–17:34）。不過 A 只能是 0/1，而且每列和為 1，實際的自由度沒有這麼多。
- 若要求精確解，這是 **NP-hard** 問題（不容易很快找到最佳解，18:19–18:54）。實務上找到一個還不錯的解就可以了。

## 3. 最小化策略：Coordinate Optimization（p.6）｜影片 19:14–21:34

- 觀察： $J(X;C,A)$ 的參數是 C 和 A。**同時**對兩者最佳化很難，但**分別**對 C 或 A 最佳化很容易。
- 策略：
  1. 固定 C，找最好的 A 讓 J 最小
  2. 固定 A，找最好的 C 讓 J 最小
  3. 重複上面兩步直到收斂
- 這種「固定一組、最佳化另一組，輪流進行」的方法叫 **coordinate optimization**（沿著座標軸方向輪流做最佳化）。

## 4. Coordinate Optimization 範例（p.7）🔴🎤｜影片 21:34–26:41

> 老師：「這個今天沒有考，但是可能期中考會出來」（21:38–21:45）

![p.7 Example of Coordinate Optimization](img/kmeans/p07.png)

$$f(x,y)=x^2(y^2+y+1)+x(y^2-1)+y^2-1$$

$$\frac{\partial f}{\partial x}=2x(y^2+y+1)+(y^2-1)=0\ \Rightarrow\ x=-\frac{y^2-1}{2(y^2+y+1)}$$

$$\frac{\partial f}{\partial y}=x^2(2y+1)+x(2y)+2y=0\ \Rightarrow\ y=-\frac{x^2}{2(x^2+x+1)}$$

- 關鍵：**固定 y 時，f 是 x 的二次式；固定 x 時，f 是 y 的二次式**，所以各自一步就能找到最佳解。
- 兩個偏微分聯立起來不好解，所以改成輪流：猜一個 $y_1$ → 代第一式得 $x_1$ → 代第二式得 $y_2$ → 得 $x_2$ → …
- 在等高線圖上，路徑是一段一段沿座標軸方向、轉 90° 的折線，逐步逼近最小值（23:40–25:48）。
- MATLAB 畫圖：`ezmeshc(@(x,y) x.^2.*(y.^2+y+1)+x.*(y.^2-1)+y.^2-1)`（c 代表 contour，同時畫曲面和等高線）。
- K-means 剛好也有這個性質：固定一組參數，另一組很容易解出來。

📝 **推導補充**：

- $\partial f/\partial y=x^2(2y+1)+2xy+2y=2y(x^2+x+1)+x^2=0\Rightarrow y=-\dfrac{x^2}{2(x^2+x+1)}$
- 為什麼每一步求到的是「最小值」而不是最大值？固定 y 時 $x^2$ 的係數是 $y^2+y+1$；固定 x 時 $y^2$ 的係數是 $x^2+x+1$。這兩個式子的判別式都是 $1-4<0$，所以永遠大於 0 → 拋物線開口向上，令微分為 0 得到的就是最小值。

📝 **算例**（從 $y_0=2$ 開始，數值已用程式驗算）：

| 迭代 | 先更新 x | 再更新 y | 更新 y 後的 f |
|---|---|---|---|
| 1 | $x=-0.2143$ | $y=-0.0276$ | $-0.7404$ |
| 2 | $x=0.5134$ | $y=-0.0742$ | $-1.2596$ |
| 3 | $x=0.5339$ | $y=-0.0784$ | $-1.2600$ |
| 收斂 | $x\approx0.5358$ | $y\approx-0.0787$ | $f\approx-1.2600$ |

f 每一步都只會變小（不會變大），這正是第 9 節收斂證明的精神。

## 5. Task 1：固定 C，求 A（p.8）🔴🎤｜影片 26:41–33:23

![p.8 Task 1: How to Find Assignment A?](img/kmeans/p08.png)

- Goal：在 C 固定的情況下，找 A 讓 $J(X;C,A)$ 最小。
- Fact：有 analytic（closed-form）解，直接套公式就好，不用像作業的 `fminsearch` 那樣用數值方法慢慢找。

$$\hat a_{ij}=\begin{cases}1, & \text{if } j=\arg\min_{q}\|x_i-c_q\|^2\\[2pt] 0, & \text{otherwise}\end{cases}$$

$$\hat A=\arg\min_{A}J(X;C,A)\iff J(X;C,A)\ge J(X;C,\hat A),\ \forall C$$

**白話**：每個點分給離它最近的群中心。每個點都找最近的中心，總和自然也最小（27:40–28:37）。

**min 和 arg min 的差別（老師特別強調會考）**：

| 寫法 | 得到的是什麼 |
|---|---|
| $\min_q \lVert x_i-c_q\rVert^2$ | 最小的**距離值**是多少 |
| $\arg\min_q \lVert x_i-c_q\rVert^2$ | 最小值發生時，**q 是多少**（也就是第幾群） |

例：老師的例子（31:11–32:03）中， $x_i$ 離第 3 群的中心最近 → $\arg\min_q = 3$ → $a_{i3}=1$，該列其他元素為 0。
📝 數字版： $x_i$ 到 $c_1,c_2,c_3$ 的距離平方分別是 9、4、1 → $\min=1$， $\arg\min=3$。

**2D 的幾何意義**（28:47–29:23）：把群中心兩兩連線、畫**中垂線**，切出來的區域就是各群的範圍。

📝 投影片上的「 $\forall C$」：老師解釋成「對於所有固定的 C，這邊應該加一個 fix」（32:56–33:01）。完整意思是：**任意固定一個 C**，對所有的 A 都有 $J(X;C,A)\ge J(X;C,\hat A)$。

## 6. Task 2：固定 A，求 C（p.9）🔴｜影片 33:26–39:16

![p.9 Task 2: How to Find Centers in C?](img/kmeans/p09.png)

- Goal：在 A 固定的情況下，找 C 讓 $J(X;C,A)$ 最小。
- Fact：一樣有 closed-form 解——**每一群的中心 = 該群資料的平均**。

$$\hat c_j=\frac{\sum_{i=1}^{n}a_{ij}x_i}{\sum_{i=1}^{n}a_{ij}}$$

$$\hat C=\arg\min_{C}J(X;C,A)\iff J(X;C,A)\ge J(X;\hat C,A),\ \forall A$$

- 分子：把屬於第 j 群的點（ $a_{ij}=1$）座標全部加起來， $a_{ij}=0$ 的點不算。
- 分母：A 的第 j 行加總 = 第 j 群有幾個點。
- 分子 ÷ 分母 = 第 j 群的平均。
- 投影片上的「 $\forall A$」同第 5 節，意思是「任意固定的 A」。

老師引用的數學事實（34:25–35:52）：

$$\arg\min_{s}\sum_{i=1}^{n}\|s-x_i\|^2=\frac{1}{n}\sum_{i=1}^{n}x_i$$

在 n 個點中找一個向量 s，使 s 到所有點的距離平方和最小，答案就是平均值。

📝 **證明**（老師說「這可以證明出來，待會再講」，但影片中沒有講到）：

$$f(s)=\sum_{i=1}^{n}(s-x_i)^T(s-x_i),\qquad \nabla f(s)=2\sum_{i=1}^{n}(s-x_i)=2\Big(ns-\sum_{i=1}^{n}x_i\Big)=0\ \Rightarrow\ s=\frac{1}{n}\sum_{i=1}^{n}x_i$$

二次微分（Hessian）是 $2nI$，為正定，所以這個點是最小值。

## 7. 演算法（p.10）🔴🎤｜影片 39:32–41:55

> 老師：「這個也是我們今天會 quiz 會考的，但是你只要前面瞭解其實就很簡單」（39:35）

![p.10 Algorithm](img/kmeans/p10.png)

從**初始中心**開始（Start with initial centers）：

1. **Initialize**：選出初始的群中心 C（隨便選通常不會太差；有更好的選法，但這門課不談）
2. **Find clusters (assignment) in A**：把每個點分給最近的中心
   → 也就是固定 C，找讓 $J(X;C,A)$ 最小的 A
3. **Find centers in C**：每一群的中心 = 該群資料的平均
   → 也就是固定 A，找讓 $J(X;C,A)$ 最小的 C
4. **Stopping criterion**：如果「變化很小」就停止，否則回到步驟 2

步驟 2、3 反覆進行。

## 8. 另一種演算法（p.11）🔴｜影片 41:55–42:43

![p.11 Another Algorithm](img/kmeans/p11.png)

從**初始分群**開始（Start with initial clusters）：

1. **Initialize**：先給初始分群 A（隨便分也可以）
2. **Find centers in C**：每一群的中心 = 該群資料的平均（固定 A 求 C）
3. **Find clusters in A**：每個點分給最近的中心（固定 C 求 A）
4. **Stopping criterion**：變化很小就停止，否則回到步驟 2

| | p.10 演算法 | p.11 演算法 |
|---|---|---|
| 起點 | 先給**中心** C | 先給**分群** A |
| 步驟 2 | 求 A（最近中心） | 求 C（群內平均） |
| 步驟 3 | 求 C（群內平均） | 求 A（最近中心） |

兩種做法幾乎一樣，結果也差不多（42:38）。

## 9. 停止條件與收斂（p.12）🔴｜影片 42:43–45:05

![p.12 More about Stopping Criteria](img/kmeans/p12.png)

**常用的停止條件**：

- Distortion 比上一次迭代的改善幅度很小（例如小於 $10^{-5}$）——最常用
- 分群不再變動
- 群中心的移動量很小（例如小於 $10^{-8}$）

**Fact：保證收斂**（Quiz 標籤標在這句）—— Convergence is guaranteed since J is reduced repeatedly.

- J 每一步都不會變大。
- J 是平方和，永遠 $\ge 0$。
- 一個有下界、而且一直變小的數列，一定會停在某個固定值 → 收斂。

以「從初始中心開始」的演算法為例：

$$J(X;C_1,\_)\ge J(X;C_1,A_1)\ge J(X;C_2,A_1)\ge J(X;C_2,A_2)\ge J(X;C_3,A_2)\ge J(X;C_3,A_3)\ge\cdots$$

$$\Rightarrow\ J(X;C_1)\ge J(X;C_2)\ge J(X;C_3)\ge\cdots$$

- 第二行是把 A 看成 C 的函數：給定 C，A 就跟著決定（44:40–44:47）。
- 📝 每個「≥」的理由： $C_k\to A_k$ 這一步用 Task 1（ $A_k$ 是給定 $C_k$ 時最好的 A）； $A_k\to C_{k+1}$ 這一步用 Task 2（ $C_{k+1}$ 是給定 $A_k$ 時最好的 C）。

## 10. K-means 的性質（p.13）｜影片 45:07–47:20

- **Always converges**（一定收斂）
- **No guarantee to converge to global minimum**（不保證收斂到全域最小值）
- 提高到達 global minimum 機率的方法：
  - 用多組不同的初始中心跑很多次，取目標函數最小的那次（暴力法）
  - 用比較聰明的方式選初始中心（有其他論文在研究，本課不講）
- 可用的距離函數：
  - Euclidean distance：相減、平方、相加（再開根號）
  - Taxicab distance：相減、取絕對值、相加
- 怎麼決定最好的 k？→ 查 **cluster validation**。一種做法是每個 k 都跑一遍，看目標函數在哪裡下降得最多。

## 11. 動畫與 Demo（p.14–16）｜影片 47:25–51:07

![p.14 Snapshots of K-means Clustering](img/kmeans/p14.png)

- p.14 動畫：選 2 個中心 → 用中垂線切成兩群 → 重新算中心 → 再切 → 幾次之後就收斂。如果資料明顯分成幾群，K-means 的結果通常不錯；不明顯的時候，結果可能和人的直覺不一樣。
- 📝 p.14 圖上的 **E step**（parameters fixed、distributions optimized）就是「固定 C 求 A」；**M step**（distributions fixed、parameters optimized）就是「固定 A 求 C」。老師在影片中沒有提到這兩個名詞。

![p.16 Demo of K-means Clustering](img/kmeans/p16.png)

- p.15–16 Demo（需要 Utility Toolbox 和 Machine Learning Toolbox）：
  - `kMeansClustering.m`：甜甜圈形狀的資料，m = 8，切成漂亮的 8 塊。
  - `vecQuantize.m`：**center splitting**，用來得到 $2^p$ 群。先有 1 個中心（全部資料的平均）→ 分裂成 2 個 → 跑 K-means → 每個中心再分裂成 2 個 → 1→2→4→8…，像細胞分裂一樣。
- 老師在 50:46 說這個方法叫 LBG，接著又說「抱歉我講錯了，LBG 不是這個方法……你可以回去查一下」（50:52–51:02）。
  📝 一般教科書中的 LBG（Linde–Buzo–Gray）演算法，確實就是用這種 codebook splitting 加上 K-means 的做法。如果考試問到，就照投影片的「center splitting to reach $2^p$ clusters」描述作答。

## 12. 應用：影像壓縮（p.17）🔴🎤｜影片 51:13–51:35、56:20–1:00:55

> 老師：「Quiz 沒有，今天沒有，但是你要知道期中考會考這一題」（1:00:48）

![p.17 Application: Image Compression](img/kmeans/p17.png)

- **Goal**：把影像從 true color 轉成 index color，並讓 distortion 最小。
- **Steps**：
  1. 從 true-color 影像收集每個 pixel 的資料（每個 pixel 是一個長度 3 的向量 [R, G, B]）
  2. 跑 K-means，得到的群中心就是 index colors（color map 裡的顏色）

**壓縮率 Compression ratio**（影像大小 m×n、使用 c 種顏色）：

$$\text{before}=m\cdot n\cdot 3\cdot 8\ \text{bits}$$

$$\text{after}=m\cdot n\cdot \log_2(c)+c\cdot 3\cdot 8\ \text{bits}$$

$$\rho=\frac{\text{before}}{\text{after}}=\frac{m\cdot n\cdot 3\cdot 8}{m\cdot n\cdot\log_2(c)+c\cdot 3\cdot 8}=\frac{24}{\log_2(c)+\dfrac{24c}{m\cdot n}}\approx\frac{24}{\log_2(c)}$$

| 項目 | 意義 |
|---|---|
| $3\cdot 8$ | RGB 三個分量，每個分量是 0–255，需要 8 bits |
| $m\cdot n\cdot\log_2(c)$ | 每個 pixel 只存「顏色編號」；要分辨 c 種顏色需要 $\log_2 c$ bits（c = 256 → 8 bits） |
| $c\cdot 3\cdot 8$ | color map 本身：c 種顏色 × RGB × 8 bits，要跟著資料一起傳 |
| 約等於 | m、n 很大時， $24c/(mn)$ 很小，可以忽略 |

- **c = 256 → $\rho\approx 24/8=3$**，壓縮成原來的約 1/3（1:00:34–1:00:44）。
- 📝 推導中的移項：分子、分母同除以 $m\cdot n$ 就得到第三個等號。

**算例**（480×640 的影像， $mn=307200$）：p.22–23 每張圖的標題都有寫 compression ratio，跟上面的精確公式算出來的一致。

| c（顏色數） | $\log_2 c$ | 近似 $24/\log_2 c$ | 精確 $\rho$（p.22–23 圖上的值） |
|---|---|---|---|
| 2 | 1 | 24 | 23.996 |
| 4 | 2 | 12 | 11.998 |
| 8 | 3 | 8 | 7.998 |
| 16 | 4 | 6 | 5.998 |
| 32 | 5 | 4.8 | 4.798 |
| 64 | 6 | 4 | 3.997 |
| 128 | 7 | 3.43 | 3.424 |
| 256 | 8 | 3 | 📝 2.993（投影片沒有這張，用公式算的） |

## 13. True-color vs. Index-color 影像（p.18）🔴🎤｜影片 51:35–56:20、1:01:14

> 老師：「這是我們今天 Quiz 要考的問題，你要說明一下什麼叫 True Color Image、什麼叫 Index Color Image，然後它各有什麼優點」（56:03）

![p.18 True-color vs. Index-color Images](img/kmeans/p18.png)

| | True-color image | Index-color image |
|---|---|---|
| 表示方式 | 每個 pixel 用 3 個分量的向量 [R, G, B] 表示 | 每個 pixel 存一個 **index**，指到一個有 $2^b$ 種顏色的 color map |
| 細節 | 每個分量 8 bits → 每個 pixel 24 bits（「24 位元全彩」），共 $2^{24}$ 種顏色 | 例：b = 8 → color map 有 256 種顏色，是 256×3 的矩陣（每列是一種顏色的 RGB） |
| **優點** | **More colors**（顏色多） | **Less storage**（儲存空間小） |
| 缺點 | 需要較多儲存空間 | 能表示的顏色少 |

- 老師：「反正 A 和 B 嘛，A 的優點就是 B 的缺點，B 的優點就是 A 的缺點」（56:15）。
- Index-color 的例子（54:21–54:54）：某個 pixel 存的是 107 → 到 color map 的第 107 種顏色取出 RGB 值來顯示；另一個 pixel 存 38 → 取第 38 種顏色。
- 以前網路頻寬很低，傳影像很麻煩，所以會用 index color 儲存。

⚠️ 老師在 55:20 說「譬如說 b 是 256」，是口誤。投影片寫的是 $2^b$ 種顏色，所以應該是 **b = 8， $2^b=256$**。

## 14. 壓縮實例（p.19–23）｜影片 1:01:21–1:06:56

| 投影片 | 照片 | 尺寸 | 原始大小 | 檔案大小 | 壓縮率 |
|---|---|---|---|---|---|
| p.19 | 1998/04/05（老師女兒 4 歲的照片） | 480×640 | 480×640×3 bytes = 900 KB | 49.1 KB | 900/49.1 = 18.33 |
| p.20 | 2015/11/01（網路照片） | 3648×5472 | 3648×5472×3 bytes = 57.1 MB | 3.1 MB | 57.1/3.1 = 18.42 |

- 這裡用 bytes 計算（1 byte = 8 bits），所以沒有乘 8。
- 這些檔案用了各式各樣的壓縮方法，不是只有 K-means。
- 📝 驗算：480×640×3 = 921,600 bytes = 900 KB（1 KB = 1024 bytes）。

**用 K-means 壓縮這張照片時的各個量**（p.21）：

- $n=480\times640=307200$（要分群的向量個數）
- $d=3$（R, G, B）
- $m=256$（群數 = 顏色數）

![p.22 Example: Image Compression Using K-means（2、4、8、16 色）](img/kmeans/p22.png)

![p.23 Example: Image Compression Using K-means（32、64、128 色與原圖）](img/kmeans/p23.png)

**結果**（p.22–23）：code book size（顏色數）2, 4, 8, 16, 32, 64, 128 與原圖比較，各張的壓縮率見第 12 節的表。2 色幾乎是黑白；128 色已經跟原圖差不多。用 256 色時資料量約為原來的 1/3，人眼幾乎看不出差別。
（老師提醒：講這幾頁時他用 m 代表顏色數，跟其他地方 m 的意思不同，容易混淆，也可以改用 c 代表顏色數，1:06:04–1:06:15。）

## 15. 索引技巧與程式碼（p.24–25）｜影片 1:06:56–1:14:38

![p.24 Indexing Techniques](img/kmeans/p24.png)

MATLAB 是按 **column-major**（一行一行）的順序儲存元素。以 2×3×3 的影像為例：R 層存在位置 1–6、G 層在 7–12、B 層在 13–18。要把每個 pixel 的 RGB 從上往下「貫穿」三層取出來：

$$\text{index}=\begin{bmatrix}1&2&3&4&5&6\\7&8&9&10&11&12\\13&14&15&16&17&18\end{bmatrix}$$

第 1 個 pixel 的 RGB 在位置 1、7、13；第 2 個在 2、8、14……
（逐字稿裡的「1713」「2814」是語音辨識把「1、7、13」「2、8、14」黏在一起了。）

```matlab
X = imread('annie19980405.jpg');    % 480×640×3，型別是 uint8
image(X);
[m, n, p] = size(X);                % p = 3
index = reshape(1:m*n*p, m*n, 3)';  % 3×(m*n)，第 k 欄 = 第 k 個 pixel 的 R、G、B 位置
data = double(X(index));            % 3×307200
```

- 為什麼要加 `double`？`imread` 讀進來的是 uint8（不帶正負號的 8 位元整數），後面加減乘除要用雙精度（double precision）才會算對。

p.25 的程式（以 $2^1$ 到 $2^6$ 種顏色各跑一次）：

```matlab
maxI = 6;
for i = 1:maxI
    centerNum = 2^i;
    center = kMeansClustering(data, centerNum);  % 3×centerNum，就是 color map
    distMat = distPairwise(center, data);        % centerNum×307200，每個中心到每個 pixel 的距離
    [minValue, minIndex] = min(distMat);         % 每一欄的最小值在第幾列 → 該 pixel 的顏色編號
    X2 = reshape(minIndex, m, n);                % 要傳送的 index 矩陣
    map = center'/255;                           % MATLAB 的 colormap 要 0~1 之間
    figure; image(X2); colormap(map); colorbar; axis image; drawnow;
end
```

- 作業提醒（1:12:13–1:12:27）：本機跑之前要先把 Machine Learning Toolbox 加到路徑；上傳 judge 系統時**不要**把 toolbox 一起上傳，助教那邊已經準備好了。

## 16. 延伸：區塊式影像壓縮（p.26）🔴🔇｜影片 1:14:38–1:15:45

![p.26 Extensions to Block-based Image Compression](img/kmeans/p26.png)

- 不用單一 pixel，改用 **q×q 的區塊**當作 VQ（vector quantization）的單位（例如 2×2、3×3；**作業用 8×8**，1:15:00）。
  - Smart indexing：先建立第 1 頁（R 層）各區塊的 index
  - True-color image display：壓縮後的影像沒辦法用 index-color 的方式顯示
- 也可以對 R、G、B 分別使用不同的 codebook。

$$\text{before}=m\cdot n\cdot 3\cdot 8\ \text{bits}$$

$$\text{after}=\frac{m}{q}\cdot\frac{n}{q}\cdot\log_2(c)+c\cdot q^2\cdot 3\cdot 8\ \text{bits}$$

$$\rho=\frac{m\cdot n\cdot 3\cdot 8}{\frac{m}{q}\cdot\frac{n}{q}\cdot\log_2(c)+c\cdot q^2\cdot 3\cdot 8}=\frac{24q^2}{\log_2(c)+\dfrac{24cq^4}{m\cdot n}}$$

老師說「壓縮率會是這個樣子，這個我就不仔細講」（1:15:36），以下是補充：

📝 **各項意義**：

- $\frac{m}{q}\cdot\frac{n}{q}$：總共有這麼多個區塊，每個區塊存一個 index（ $\log_2 c$ bits）。
- $c\cdot q^2\cdot 3\cdot 8$：codebook 有 c 個向量，每個向量是 $q^2\times 3$ 維（一個區塊的所有 pixel 的 RGB），每維 8 bits。
- 推導：分子、分母同乘 $q^2/(mn)$。

📝 **注意：區塊越大，codebook 越大（跟 $q^4$ 成正比），第二項不能隨便忽略。**
以 480×640、c = 256 計算：

| q | 精確 $\rho$ | 忽略 codebook 的 $24q^2/\log_2 c$ |
|---|---|---|
| 2 | 11.54 | 12 |
| 4 | 29.27 | 48 |
| 8 | 17.08 | 192 |

## 17. 延伸：L1-norm（p.27）🔴🔴｜影片 1:15:45–1:16:49

![p.27 Extension to L1-norm](img/kmeans/p27.png)

| | 內容 |
|---|---|
| 做法 | 目標函數改用 **L1-norm**（相減取絕對值再相加）取代 L2-norm（平方相加再開根號，即 Euclidean distance） |
| 最佳化策略 | 跟 K-means 一樣，只是**群中心改用 median（中位數）求**（Quiz） |
| 優點 | **Less susceptible to outliers**，比較不受離群值（outlier）影響（Quiz） |

- L2-norm：直接算平均就能得到最佳中心。L1-norm：要算 median 才能得到最佳中心，稍微複雜一點。
- Outlier 是資料出錯、偏移很多的點；算平均值會被它拖著走，用 L1-norm 就比較不會。
- ⚠️ 影片在這頁最後講到「但是這個沒有……」（1:16:44）就斷掉了，可能是「這個沒有考／沒有要講」，無法確定。投影片上有兩個 Quiz 標籤，建議照考點準備。

📝 **為什麼是 median**：要最小化 $\sum_i|s-x_i|$，對 s 微分得到「比 s 小的點數 − 比 s 大的點數」。令它等於 0 → s 兩邊的點一樣多 → s 就是中位數。多維資料則是每一維各自取中位數。

📝 **outlier 例子**：資料 {1, 2, 3, 4, 100}，平均 = 22（被 100 拖走），中位數 = 3（不受影響）。

## 18. 延伸：找圓（p.28）｜影片 1:16:49–1:17:40

![p.28 Extension to Circle Fitting](img/kmeans/p28.png)

- 例子：把一把銅板灑在地上拍照，讓電腦算總共多少錢。
- 做法：先做 edge detection 找出邊緣，再用 K-means 的概念找出有幾個圓；距離要改成「點到圓的距離」，而不是點到中心點的距離。
- 老師說這部分比較複雜，不講。
