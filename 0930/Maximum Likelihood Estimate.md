# Maximum Likelihood Estimate（最大概似估計，MLE）筆記

> 來源：`Maximum Likelihood Estimate.pptx`（共 16 頁）＋ `Maximum Likelihood Estimate.srt`（影片約 59:16）
> 講者：張智星教授｜0930 週的 pre-class reading（往年的上課錄影，有學生提問）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🎤 | 老師在影片中親口說會考 |
| ⚪ | 老師說不考 |
| 🔇 | 投影片有，但影片中沒有講解 |
| 📝 | Claude 補充的推導、算例或更正，不是投影片原文 |

> ⚠️ 這支影片是**往年**的上課錄影。影片裡說的「今天 Quiz 會考」指的是當年那堂課的隨堂 Quiz。
> 老師在影片中提到「我們這邊沒有期中考」（29:55），指的也是當年那門課。
> 今年的考試範圍以上課時老師的說法為準；這個資料夾裡沒有今年上課的錄影。

---

## 🔴 考點總覽

★★★ = 有 Quiz 標籤，而且老師親口說會考；★★ = 只有 Quiz 標籤；★ = 沒有標籤，但是考點的基礎；⚪ = 老師說不考。

| 優先 | 投影片 | 要會什麼 | 老師原話（影片時間） |
|---|---|---|---|
| ★★★ | p.4 🔴🎤 | **背出高斯（常態）分布的 PDF** $g(x;\mu,\sigma^2)$，並會寫區間機率的積分 | 「請把它背起來，待會就會考這一題」（09:18–09:21） |
| ★★★ | p.7 🔴🎤 | **寫出 AM-GM 不等式**（含等號成立條件），並**用它解** $p^3q^2$ 的最大值 | 「記得我們這一題今天會考喔……Quiz 是叫你寫這個不等式，然後出這樣的題目，叫你用算數平均數大於等於幾何平均數來解這個問題」（24:44–24:55） |
| ★★★ | p.10 🔴🎤 | **三面骰子**擲出 $n_1, n_2, n_3$ 次，用 AM-GM 推出 $p=\frac{n_1}{n_1+n_2+n_3}$ 等 | 「這也是我們今天考試會考的」（36:56）；「我們考試會考這題，所以你要知道它是怎麼做出來」（41:08–41:12） |
| ★★★ | p.11 🔴🎤 | **背出一維高斯 MLE 的結果**： $\hat\mu=\frac1n\sum x_i$、 $\hat\sigma^2=\frac1n\sum(x_i-\hat\mu)^2$。不用推導 | 「今天我們 quiz 也會考這一題，請背下來」（44:50–44:54）；「這一題我們今天要考，麻煩同學把它背下來」（51:44–51:48）；「只考這兩個……你只要把答案背出來給我就可以了」（52:32–52:44） |
| ★★ | p.13 🔴 | 除了高斯還能用哪些分布（uniform、Poisson……）；怎麼判斷選的分布合不合適（畫 histogram 比對） | 只有 Quiz 標籤（58:18–59:08；histogram 在 48:34–51:42） |
| ★ | p.6 | 用微分解銅板問題： $J(p)=p^3(1-p)^2$， $J'(p)=0\Rightarrow p=\frac35$ | 沒有標籤，是 p.7 的基礎（14:34–16:51） |
| 不確定 | p.9 | AM-GM 的歸納法證明 | 先說「我們待會 quiz 不會考」（29:47），後來舉手調查後說「那我們就來考這一題好了」（34:10），聽起來像玩笑，詳見第 7 節 |
| ⚪ | p.12 | 多維高斯的 MLE（共變異矩陣公式） | 「我們今天也不會考這個這麼複雜的方程式……通通不會考，因為太複雜」（56:48–56:56） |

p.14–16 是練習題，影片沒講（🔇），本筆記附完整解答。

---

## 1. MLE 的目標（p.2）｜影片 00:00–01:51

- **MLE = Maximum Likelihood Estimate（最大概似估計）。**
- **直覺：** 銅板丟 10 次出現 6 正 4 反，我們會猜正面機率 0.6。換個角度看：既然**已經發生**了這個結果，它應該是**最有可能發生**的情況。所以要找出讓「已發生的資料」機率最大的參數（00:33–01:03）。
- **Goal：** 給一組**沒有標記（no labels）**的資料，找出最好的**統計模型**與最佳參數來描述它。
- **應用：** 預測（prediction）、分析（analysis）。

---

## 2. 統計模型與高斯分布（p.3–4）🔴🎤｜影片 01:51–12:40

![p.3 What Are Statistical Models?](img/mle/p03.png)

統計模型用來描述隨機變數的機率：

| 類型 | 用什麼描述 | 例子 |
|---|---|---|
| 離散變數 | 機率函數（probability function） | 丟銅板、丟骰子 |
| 連續變數 | 機率密度函數（PDF） | 射飛鏢離紅心的距離、跑 100 公尺的時間、國小二年級學生的身高 |

- **Personalized PDF：** 射飛鏢冠軍的距離都很小，一般人可能射到別桌；Bolt 跑 100 公尺約 10 秒，老師約 15 秒。每個人有自己的 PDF（03:44–05:01）。
- **連續變數不能問「剛好等於某個值」的機率：** 跑出 15.961 秒的機率是 0，只能問一個區間的機率（06:16–06:48）。

![p.4 More about Models](img/mle/p04.png)

**離散：** 公平銅板 $\Pr\{\text{head}\}=\Pr\{\text{tail}\}=\frac12$；公平骰子 $\Pr\{1\}=\cdots=\Pr\{6\}=\frac16$。

**連續：** 夏天的溫度可以用**高斯分布（常態分布）**描述。**要背的公式（🔴🎤）：**

$$
g(x;\mu,\sigma^2)=\frac{1}{\sigma\sqrt{2\pi}}\exp\left[-\frac12\left(\frac{x-\mu}{\sigma}\right)^2\right]
$$

| 符號 | 意義 |
|---|---|
| $\mu$ | 平均值（mean），PDF 最高點的位置 |
| $\sigma^2$ | 變異數（variance）； $\sigma$ 是標準差（standard deviation） |
| $\frac{1}{\sigma\sqrt{2\pi}}$ | 讓曲線下面積等於 1 的係數；也是 $x=\mu$ 時的最高點高度（10:09–10:30） |

**區間機率（例如跳遠距離在 4 到 6 公尺之間）：**

$$
\Pr\{x\in[4,6]\}=\int_4^6 g(x;\mu,\sigma^2)\,dx
$$

**常態分布的面積（07:31–08:22）：**

| 範圍 | 機率 |
|---|---|
| $\mu\pm\sigma$ | 約 68% |
| $\mu\pm2\sigma$ | 約 95% |
| $\mu\pm3\sigma$ | 約 99.7% |

- 例：Bolt 平均 10 秒、 $\sigma=0.2$ 秒，則 9.8 到 10.2 秒的機率約 68%（07:12–07:58）。
- 高斯 PDF 在整條實數線上都大於 0，例如跑步時間理論上可以是負的，實際上不可能；但用它建模很方便（08:23–08:49）。

📝 **寫法注意：** 當年投影片寫成 $g(x;\mu,\sigma)$，學生指出後老師說應該寫 $\sigma^2$，「我考試這樣寫就算錯了」（11:35–11:54）。現在的投影片已改成 $g(x;\mu,\sigma^2)$，作答時照這個寫。

📝 **算例：** $\mu=5$、 $\sigma=1$ 時， $\Pr\{x\in[4,6]\}=\Pr\{\mu-\sigma\le x\le\mu+\sigma\}\approx0.6827$；若 $\sigma=2$，同一區間的機率只剩約 0.3829（分布變寬，機率被攤開）。

---

## 3. MLE 的基本步驟（p.5）｜影片 12:40–14:34

1. **做實驗收集資料。** 例如射 100 次飛鏢，量出每次離紅心的距離。
2. **選一個有參數的模型（parametric model）。** 例如高斯分布，有 $\mu$、 $\sigma^2$ 兩個參數。
3. **把 likelihood 寫成要最大化的目標函數。**
4. **最大化目標函數，求出模型參數。**

**為什麼叫 likelihood 而不叫 probability？** 離散時把機率相乘還是機率；但連續時把**機率密度**相乘，得到的還是密度，不是機率，所以改稱 likelihood（13:41–14:04）。

---

## 4. 銅板問題：用微分解（p.6）｜影片 14:34–19:26

![p.6 Probability Functions for Discrete Variables](img/mle/p06.png)

**題目：** 一枚不公平的銅板丟 5 次，得到 3 正 2 反。

- **直覺：** $\Pr\{\text{head}\}=\frac35$、 $\Pr\{\text{tail}\}=\frac25$。
- **MLE：** 假設 5 次丟擲**彼此獨立**，正面機率 p、反面機率 q，整體機率是：

$$
J(p,q)=p^3q^2,\quad p+q=1,\ p\ge0,\ q\ge0
$$

代入 $q=1-p$，令導數為 0：

$$
J(p)=p^3(1-p)^2,\qquad \frac{dJ}{dp}=0\ \Rightarrow\ p=\frac35,\ q=\frac25
$$

- **MLE 的結果和直覺一致**，所以 MLE 是一個好的標準（16:26–17:25）。
- 微分等於 0 找極值；判斷極大或極小要看二階導數（17:36–18:35）。這裡 $J(0)=J(1)=0$，中間一定有極大值（18:38–18:50）。

📝 **展開微分：**

$$
\frac{dJ}{dp}=3p^2(1-p)^2-2p^3(1-p)=p^2(1-p)\big[3(1-p)-2p\big]=p^2(1-p)(3-5p)
$$

導數為 0 的點有 $p=0, 1, \frac35$。 $J(0)=J(1)=0$，所以最大值在 $p=\frac35$， $J=\frac{108}{3125}$。

📝 **更簡單的做法：** 取 log 再微分， $\ln J=3\ln p+2\ln(1-p)$， $\frac{3}{p}-\frac{2}{1-p}=0\Rightarrow p=\frac35$。

---

## 5. 用 AM-GM 不等式解 MLE（p.7）🔴🎤｜影片 19:26–25:06

![p.7 Inequality of Arithmetic and Geometric Means](img/mle/p07.png)

**AM-GM 不等式（要會寫）：**

$$
\frac{\sum_{i=1}^{n}x_i}{n}\ \ge\ \left(\prod_{i=1}^{n}x_i\right)^{1/n},\qquad x_i\ge0,\ \forall i
$$

**等號只在 $x_1=x_2=\cdots=x_n$ 時成立。**

- AM = Arithmetic Mean（算術平均數）：連加後除以 n。
- GM = Geometric Mean（幾何平均數）：連乘後開 n 次方。
- 兩個數： $\frac{x_1+x_2}{2}\ge\sqrt{x_1x_2}$；三個數： $\frac{x_1+x_2+x_3}{3}\ge\sqrt[3]{x_1x_2x_3}$（21:28–21:45）。

**用 AM-GM 解 $p^3q^2$ 的最大值（不用微分）：**

把 p 拆成 3 個 $\frac p3$、q 拆成 2 個 $\frac q2$，共 5 個數。這樣**分子加起來剛好是 $p+q=1$**，而乘積會湊出 $p^3q^2$（22:31–23:13）：

$$
\frac{\frac p3+\frac p3+\frac p3+\frac q2+\frac q2}{5}\ \ge\ \left(\left(\frac p3\right)^3\left(\frac q2\right)^2\right)^{1/5}
$$

左邊等於 $\frac{p+q}{5}=\frac15$ 是常數，所以 $p^3q^2$ 有上限。**最大值發生在等號成立時**，也就是 5 個數全部相等：

$$
\frac p3=\frac q2,\quad p+q=1\ \Rightarrow\ p=\frac35,\ q=\frac25
$$

- 題目問的是**最大值發生時的 p、q**，不是最大值本身（23:32–23:38）。
- 📝 若要求最大值： $\left(\frac15\right)^5\ge\frac{p^3q^2}{3^3\cdot2^2}$，所以 $p^3q^2\le\frac{108}{3125}$，和第 4 節微分的結果相同。

📝 **作答步驟：**

1. 寫出 AM-GM 不等式與等號條件。
2. 依指數把每個機率拆開：指數是 k，就拆成 k 個「機率 ÷ k」。
3. 說明左邊（算術平均）因為機率總和為 1 而是常數。
4. 由等號條件列出「拆開後每一項相等」，再配合總和為 1 解出答案。

---

## 6. 如何證明 AM-GM：Jensen 不等式（p.8）｜影片 25:06–29:01

![p.8 How to Prove AM-GM Inequality?](img/mle/p08.png)

**關鍵： $y=\ln x$ 是凹函數（concave，向下凹）。** 曲線上任兩點 p、q 連一條直線，兩點之間曲線**永遠在直線上方**（26:13–28:54）：

$$
\ln\left(\frac{mp+nq}{m+n}\right)\ \ge\ \frac{m\ln p+n\ln q}{m+n},\qquad p,q,m,n>0
$$

- 左邊：在內分點 $\frac{mp+nq}{m+n}$ 處的**曲線**高度。
- 右邊：同一點在**直線**上的高度（兩端點高度 $\ln p$、 $\ln q$ 的內插）。

**要證的式子：** AM-GM 兩邊取 ln，連乘變連加，所以只要證：

$$
\ln\left(\frac{\sum_{i=1}^{n}x_i}{n}\right)\ \ge\ \frac{\sum_{i=1}^{n}\ln x_i}{n},\qquad x_i>0
$$

- 老師當年說不知道這個性質叫什麼，學生說是 Jensen 不等式（35:30–36:08）。現在投影片附了老師講 Jensen 不等式的影片，0923 有對應的筆記：[Jensen's inequality](<../0923/Jensen's inequality.md>)。

---

## 7. 歸納法證明（p.9）｜影片 29:01–36:52

![p.9 Proof by Induction](img/mle/p09.png)

> 老師：「這邊比較數學一點，但是我們待會 quiz 不會考」（29:45–29:47）
> 之後老師問「如果我今天考這一題，你覺得你會做的請舉手」，看大家都舉手後說「那我們就來考這一題好了」，接著又說這種舉手調查很 biased（33:52–34:44）。
> **不確定：** 前面明確說不考，後面聽起來像玩笑。建議至少會 n = 2 的證明和歸納法的架構。

**證明步驟：**

- **n = 1：** $x_1\ge x_1$，成立。
- **n = 2：** 直接套 p.8 的凹函數性質（ $m=n=1$）：
  $$
  \ln\frac{x_1+x_2}{2}\ge\frac{\ln x_1+\ln x_2}{2}
  $$
  或從 $(\sqrt{x_1}-\sqrt{x_2})^2\ge0$ 展開得到 $\frac{x_1+x_2}{2}\ge\sqrt{x_1x_2}$（30:18–30:58）。
- **n = 3**（只是讓你有感覺）：把前兩項合成一個點，權重 2 比 1：
  $$
  \ln\frac{x_1+x_2+x_3}{3}=\ln\frac{2\cdot\frac{x_1+x_2}{2}+x_3}{3}\ge\frac{2\ln\frac{x_1+x_2}{2}+\ln x_3}{3}\ge\frac{\ln x_1+\ln x_2+\ln x_3}{3}
  $$
  第一個 ≥ 用 p.8（ $m=2$、 $n=1$），第二個 ≥ 用 n = 2 的結果（31:20–32:26）。
- **假設 n = k 成立**，證明 n = k+1（32:30–33:16）：
  $$
  \ln\frac{\sum_{i=1}^{k}x_i+x_{k+1}}{k+1}=\ln\frac{k\cdot\frac{\sum_{i=1}^{k}x_i}{k}+x_{k+1}}{k+1}\ge\frac{k\ln\frac{\sum_{i=1}^{k}x_i}{k}+\ln x_{k+1}}{k+1}\ge\frac{k\cdot\frac{\sum_{i=1}^{k}\ln x_i}{k}+\ln x_{k+1}}{k+1}=\frac{\sum_{i=1}^{k+1}\ln x_i}{k+1}
  $$
  第一個 ≥ 用 p.8（ $p=\frac{\sum_{i=1}^k x_i}{k}$、 $q=x_{k+1}$、 $m=k$、 $n=1$），第二個 ≥ 用歸納假設。

📝 **補充：** 證明裡用 ln，所以要求 $x_i>0$。如果某個 $x_i=0$，右邊的幾何平均是 0，不等式直接成立。

---

## 8. 三面骰子（p.10）🔴🎤｜影片 36:52–41:20

![p.10 三面骰子](img/mle/p10.png)

**題目：** 一顆三面的骰子丟很多次，第 1、2、3 面分別出現 $n_1$、 $n_2$、 $n_3$ 次。每一面最可能的機率是多少？

**直覺：**

$$
p=\frac{n_1}{n_1+n_2+n_3},\quad q=\frac{n_2}{n_1+n_2+n_3},\quad r=\frac{n_3}{n_1+n_2+n_3}
$$

**MLE：** 目標函數（每次獨立）：

$$
J(p,q,r)=p^{n_1}q^{n_2}r^{n_3},\quad p+q+r=1,\ p,q,r\ge0
$$

**用 AM-GM 解（老師示範的做法，38:36–40:48）：** 把 p 拆成 $n_1$ 個 $\frac{p}{n_1}$、q 拆成 $n_2$ 個 $\frac{q}{n_2}$、r 拆成 $n_3$ 個 $\frac{r}{n_3}$，共 $N=n_1+n_2+n_3$ 個數：

$$
\frac{\overbrace{\tfrac{p}{n_1}+\cdots+\tfrac{p}{n_1}}^{n_1\text{ 個}}+\overbrace{\tfrac{q}{n_2}+\cdots+\tfrac{q}{n_2}}^{n_2\text{ 個}}+\overbrace{\tfrac{r}{n_3}+\cdots+\tfrac{r}{n_3}}^{n_3\text{ 個}}}{N}\ \ge\ \left[\left(\frac{p}{n_1}\right)^{n_1}\left(\frac{q}{n_2}\right)^{n_2}\left(\frac{r}{n_3}\right)^{n_3}\right]^{1/N}
$$

- 左邊分子加起來是 $p+q+r=1$，所以左邊是常數 $\frac1N$。
- 因此 $p^{n_1}q^{n_2}r^{n_3}$ 有上限；**最大值發生在所有項都相等時**：

$$
\frac{p}{n_1}=\frac{q}{n_2}=\frac{r}{n_3}
$$

- 再配合 $p+q+r=1$，就得到和直覺**完全相同**的答案（40:30–40:54）。

📝 **最後一步的細節：** 設三個比值都等於 t，則 $p=n_1t$、 $q=n_2t$、 $r=n_3t$，相加得 $Nt=1$，所以 $t=\frac1N$。

📝 **數字例：** $n_1=2$、 $n_2=3$、 $n_3=5$ → $p=0.2$、 $q=0.3$、 $r=0.5$。已用 sympy 對 $\ln J$ 求偏導驗證過。

📝 **推廣：** k 面骰子，第 i 面出現 $n_i$ 次，MLE 就是 $p_i=\frac{n_i}{\sum_j n_j}$，證法完全一樣。

---

## 9. 一維高斯分布的 MLE（p.11）🔴🎤｜影片 41:22–52:58

![p.11 MLE for PDF of Continuous Variables in 1D](img/mle/p11.png)

**設定：** 資料 $X=\{x_1,x_2,\dots,x_n\}$，例如跑 n 次 100 公尺的成績。

| 名稱 | 式子 |
|---|---|
| PDF | $g(x;\mu,\sigma^2)=\frac{1}{\sigma\sqrt{2\pi}}\exp\left[-\frac12\left(\frac{x-\mu}{\sigma}\right)^2\right]$ |
| 整體 PDF（likelihood） | $p(X;\mu,\sigma^2)=\prod_{i=1}^{n}g(x_i;\mu,\sigma^2)$ |
| log likelihood | $J(\mu,\sigma^2)=\ln p(X;\mu,\sigma^2)$ |

- $\prod$ 是**連乘**（ $\sum$ 是連加）： $g(x_1)\,g(x_2)\cdots g(x_n)$（46:52–47:56）。
- 取 natural log 只是為了計算方便，不取也能算，只是式子更複雜（46:18–46:26）。

**要背的結果（🔴🎤）：**

$$
\hat\mu=\frac1n\sum_{i=1}^{n}x_i,\qquad \hat\sigma^2=\frac1n\sum_{i=1}^{n}(x_i-\hat\mu)^2
$$

- $\hat\mu$：所有資料的平均。很合理，平均值就是最可能發生的地方（48:04–48:20）。
- $\hat\sigma^2$：資料減掉平均後平方、加總、**除以 n**（44:34–44:42）。
- 老師說不建議考試時臨場推導，背答案比較快（52:38–52:54）。

**完整推導（📝 補上投影片省略的部分）：**

$$
\begin{aligned}
J(\mu,\sigma^2)&=\sum_{i=1}^{n}\ln g(x_i;\mu,\sigma^2)\\
&=\sum_{i=1}^{n}\left[-\frac12\ln(2\pi)-\ln\sigma-\frac12\left(\frac{x_i-\mu}{\sigma}\right)^2\right]\\
&=-\frac n2\ln(2\pi)-n\ln\sigma-\frac12\sum_{i=1}^{n}\left(\frac{x_i-\mu}{\sigma}\right)^2
\end{aligned}
$$

對 $\mu$ 偏微分：

$$
\frac{\partial J}{\partial\mu}=\sum_{i=1}^{n}\frac{x_i-\mu}{\sigma^2}=0\ \Rightarrow\ \sum_{i=1}^{n}x_i=n\mu\ \Rightarrow\ \hat\mu=\frac1n\sum_{i=1}^{n}x_i
$$

📝 投影片這一行的分母寫 $\sigma$，正確是 $\sigma^2$。因為等於 0 時可以把它約掉，不影響答案。

對 $\sigma$ 偏微分：

$$
\frac{\partial J}{\partial\sigma}=-\frac n\sigma+\sum_{i=1}^{n}\frac{(x_i-\mu)^2}{\sigma^3}=0\ \Rightarrow\ \hat\sigma^2=\frac1n\sum_{i=1}^{n}(x_i-\hat\mu)^2
$$

📝 **注意除以 n 還是 n−1：**

- **MLE** 的 $\hat\sigma^2$ 除以 **n**。
- 0923 Sharpe ratio 例題和本講義 p.14 用的**樣本變異數**除以 **n−1**。
- 題目問「MLE」就除以 n；問「sample variance」或照 p.14 的做法就除以 n−1。

📝 **算例：** 跑 5 次 100 公尺：15.6, 14.3, 15.1, 14.8, 15.2 秒

- $\hat\mu=\frac{75}{5}=15.0$
- 偏差平方：0.36, 0.49, 0.01, 0.04, 0.04，總和 0.94
- $\hat\sigma^2=\frac{0.94}{5}=0.188$， $\hat\sigma\approx0.434$（用 scipy 的 `norm.fit` 驗證過）
- 若除以 n−1 則是 0.235。

### 9.1 用 histogram 檢查分布（p.11 右圖）｜影片 48:34–51:42

- **Histogram（直方圖）：** 把資料範圍切成很多 bin（例如 1.95 到 2.05），數每個 bin 裡有幾筆資料，畫成長條圖（48:46–50:18）。
- 正規化成面積為 1 後，資料夠多時，histogram 會逼近產生資料的 PDF。把 MLE 找出的 PDF（紅線）疊上去比較（50:20–51:04）。
- **Unimodal**（只有一個高峰）通常可以用高斯分布描述；**bimodal**（兩個高峰）就不能用單一高斯，要用其他 PDF（51:14–51:42）。

---

## 10. 多維高斯分布的 MLE（p.12）⚪｜影片 53:00–58:18

![p.12 MLE for PDF of Continuous Variables of ND](img/mle/p12.png)

> 老師：「我們今天也不會考這個這麼複雜的方程式，然後也不會考這 maximum likelihood estimate，通通不會考，因為太複雜」（56:48–56:56）

資料 $x\in\mathbb{R}^d$ 是向量， $\mu$ 也是向量， $\Sigma$ 是 $d\times d$ 的共變異矩陣：

$$
g(x;\mu,\Sigma)=\frac{1}{\sqrt{(2\pi)^d\lvert\Sigma\rvert}}\exp\left[-\frac12(x-\mu)^T\Sigma^{-1}(x-\mu)\right]
$$

結果（只需要知道長相）：

$$
\hat\mu=\frac1n\sum_{i=1}^{n}x_i,\qquad \hat\Sigma=\frac1n\sum_{i=1}^{n}(x_i-\hat\mu)(x_i-\hat\mu)^T
$$

- 和一維的結果形式相同：平均向量，以及偏差的外積平均。
- 二維資料散成斜斜的橢圓（像橄欖球），找出的 PDF 等高線是一圈圈的橢圓，越靠近中心機率越高（57:12–57:52）。
- 好處是高維也能直接算，不用畫圖（58:00–58:10）。

---

## 11. Q & A：其他分布（p.13）🔴｜影片 58:18–59:16

![p.13 Q & A](img/mle/p13.png)

| 問題 | 答案 |
|---|---|
| 可以用高斯以外的 PDF 嗎？ | **可以。** |
| 還有哪些 PDF？ | Uniform（均勻）分布、Poisson 分布……統計課會學到更多 |
| 怎麼知道選的 PDF 合不合適？ | 📝 投影片沒寫答案。依老師在 48:34–51:42 的說法：畫 **histogram** 和找出的 PDF 比對；例如資料是 bimodal 就不適合用單一高斯 |

**任何分布都可以套 MLE（58:56–59:08）：** 每個分布都有參數 → 把資料代進去連乘得到 likelihood → 取 log 寫成目標函數 → 微分找最好的參數。

---

## 12. 練習題（p.14–16）🔇

### 12.1 計算共變異矩陣（p.14）

![p.14 Exercise: How to Compute Covariance Matrix](img/mle/p14.png)

**題目：** $X=[1,4,3,2,0]$、 $Y=[3,1,1,2,3]$，求共變異矩陣。

1. 平均： $\text{mean}(X)=2$、 $\text{mean}(Y)=2$。
2. 減掉平均： $X_2=[-1,2,1,0,-2]$、 $Y_2=[1,-1,-1,0,1]$。
3. 疊成 $2\times5$ 矩陣 $A=\begin{bmatrix}X_2\\Y_2\end{bmatrix}$。
4. 共變異矩陣 $=\frac{AA^T}{4}$：

$$
AA^T=\begin{bmatrix}\sum X_2^2 & \sum X_2Y_2\\ \sum X_2Y_2 & \sum Y_2^2\end{bmatrix}=\begin{bmatrix}10 & -6\\ -6 & 4\end{bmatrix},\qquad \frac{AA^T}{4}=\begin{bmatrix}2.5 & -1.5\\ -1.5 & 1\end{bmatrix}
$$

📝 **補充：**

- 除以 4 = n−1，是**樣本**共變異矩陣，和 numpy 的 `np.cov(X, Y)` 相同。若照 p.12 的 MLE 公式除以 n = 5，會得到 $\begin{bmatrix}2 & -1.2\\ -1.2 & 0.8\end{bmatrix}$。
- 對角線是各自的變異數，非對角線是共變異數。這裡是負的，表示 X 大時 Y 傾向小。
- 相關係數 $\rho=\frac{-1.5}{\sqrt{2.5}\sqrt{1}}\approx-0.95$，高度負相關。

### 12.2 Poisson 分布的 MLE（p.15）

**題目：** 推導 Poisson 分布的 MLE：

$$
P(x;\lambda)=\frac{e^{-\lambda}\lambda^x}{x!},\qquad x=0,1,2,\dots
$$

📝 **解答：** 資料 $x_1,\dots,x_n$（非負整數），log likelihood：

$$
J(\lambda)=\sum_{i=1}^{n}\ln P(x_i;\lambda)=\sum_{i=1}^{n}\big(-\lambda+x_i\ln\lambda-\ln x_i!\big)=-n\lambda+\ln\lambda\sum_{i=1}^{n}x_i-\sum_{i=1}^{n}\ln x_i!
$$

$$
\frac{dJ}{d\lambda}=-n+\frac{1}{\lambda}\sum_{i=1}^{n}x_i=0\ \Rightarrow\ \hat\lambda=\frac1n\sum_{i=1}^{n}x_i
$$

- 二階導數 $-\frac{1}{\lambda^2}\sum x_i<0$，所以是最大值。
- **結論：λ 的 MLE 就是資料的平均。** 這很合理，因為 Poisson 分布的平均就是 λ。
- 例：某路口每小時經過的車數 3, 5, 4, 6, 2 → $\hat\lambda=4$。

### 12.3 均勻分布的 MLE（p.16）

**題目：** 推導均勻分布的 MLE：

$$
u(x;a,b)=\begin{cases}\frac{1}{b-a}, & a\le x\le b\\ 0, & \text{otherwise}\end{cases}
$$

📝 **解答：** 資料 $x_1,\dots,x_n$，likelihood：

$$
L(a,b)=\prod_{i=1}^{n}u(x_i;a,b)=\begin{cases}\dfrac{1}{(b-a)^n}, & a\le\min_i x_i\ \text{且}\ b\ge\max_i x_i\\ 0, & \text{otherwise}\end{cases}
$$

- 只要有一筆資料落在 $[a,b]$ 外面，likelihood 就是 0。所以 a 不能大於最小值，b 不能小於最大值。
- 在這個限制下， $\frac{1}{(b-a)^n}$ 隨 $b-a$ 變小而變大，所以要讓區間**盡量窄**：

$$
\hat a=\min_i x_i,\qquad \hat b=\max_i x_i
$$

- **這題不能用「微分等於 0」解：** $\frac{1}{(b-a)^n}$ 對 a、b 的導數永遠不為 0，最大值發生在限制條件的**邊界**上。
- 例：資料 2.3, 4.1, 3.7, 1.8, 4.6 → $\hat a=1.8$、 $\hat b=4.6$。
