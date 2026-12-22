# Portfolio Optimization（投資組合最佳化）筆記

> 來源：`Portofolio Optimization.pptx`（共 25 頁）＋ `Portofolio Optimization.srt`（影片約 41:26）
> 講者：張智星教授｜0930 週的 pre-class reading（課前預習影片）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🎤 | 老師在影片中說可能會考 |
| 🔇 | 投影片有，但影片中沒有講解 |
| 📝 | Claude 補充的推導、算例或更正，不是投影片原文 |

> ⚠️ 課前預習影片是**往年的錄影**。影片裡說的「期中考小考」指的是當年的考試。
> 今年的考試範圍以上課時老師的說法為準；這個資料夾裡沒有今年上課的錄影。
>
> 📝 影片的講解順序和投影片不同：p.7 之後直接講 p.17–18（Lagrange 解法），再回到 p.8–9、p.19–21。**p.10–16 和 p.22–25 影片都沒講。**

---

## 考試相關

- **投影片沒有 Quiz 標籤。**
- 老師講到兩個資產（n = 2）的 HackMD 練習題時說：「你們這些 exercise 就是很可能我們的**期中考小考會出的題目**」（13:01–13:03）。投影片 p.23–24 就是 n = 2 的練習題。
- 依老師「只要是數學都是容易考的東西」（11/11 上課）的原則，📝 整理如下：

| 可能性 | 投影片 | 要會什麼 | 出處（影片時間） |
|---|---|---|---|
| ★★ 🎤 | p.23–24 🔇 | **n = 2 的練習題**：給兩個資產的 μ、σ、ρ 和權重，算組合的 μ、σ；求最小變異組合 | 「這些 exercise 就是很可能我們的期中考小考會出的題目」（12:50–13:03） |
| ★★ 🎤 | p.5–6 | 兩資產組合的 $\mu$、 $\sigma^2$ 公式與矩陣形式；效率前緣在 σ-μ 平面是雙曲線 | 同上（07:16–13:03） |
| 📝 高 | p.10–12 🔇 | ρ = 1、0、−1 三種特例的最小變異數與權重 | p.23 第 1–5 題直接考這些 |
| 📝 中 | p.7–9 | 寫出各種目標函數（固定報酬最小風險、固定風險最大報酬、最大夏普率……） | （13:09–16:30、24:23–27:19） |
| 📝 中 | p.17–18 | 用 Lagrange multiplier 列出方程組，寫成 block form | （16:30–24:23） |
| 📝 中 | p.19 | 效率前緣上各目標函數對應的點（最大夏普率是切線點） | （27:19–34:02） |
| 低 | p.4、p.21 | Markowitz、MPT；實務上要考慮的問題 | （04:06–07:16、36:04–41:26） |

---

## 1. 數學背景：隨機變數的線性組合（p.3）｜影片 00:42–04:06

內容和 0930「Linear combination of random variables」p.3 相同，完整推導見 [那份筆記](<Linear combination of random variables.md>)。這裡只列要用的公式：

$$
\mu_{aX+bY}=a\mu_X+b\mu_Y,\qquad \sigma_{aX+bY}^2=a^2\sigma_X^2+b^2\sigma_Y^2+2ab\,\sigma_{XY},\qquad \sigma_{XY}=\sigma_X\sigma_Y\rho_{XY}
$$

📝 老師在 03:38 口述成「介於 −1 和 −1 中間」，應該是 $-1\le\rho_{XY}\le1$。

---

## 2. 什麼是投資組合最佳化（p.4）｜影片 04:06–07:16

- **目標：** 有 n 種資產（股票、債券、現金……），每種資產的報酬看成一個隨機變數，有自己的平均報酬 $\mu_i$ 和標準差 $\sigma_i$。決定每種資產的配置比例，讓組合的**總報酬最大**或**總變異數最小**（04:06–05:07）。
- **Risk = volatility = 標準差。** 變異數是它的平方（05:18–05:42）。
- **歷史：** 1952 年 Harry Markowitz 的博士論文提出，1990 年獲諾貝爾經濟學獎（05:48–06:05）。
- **別名：** mean-variance model、Markowitz model；是 **Modern Portfolio Theory（MPT）** 的基礎（06:14–06:31）。
- **假設：** 風險等於標準差；不考慮稅、交易手續費等（06:45–07:11）。

📝 投影片寫 Harry Markowitz，老師口述成「Henry」（05:55），以投影片為準。

---

## 3. 兩個資產：組合的平均與變異數（p.5）🎤｜影片 07:16–09:49

![p.5 PO for Two Assets: Combined Mean and Variance](img/portfolio/p05.png)

兩個資產：資產 1 的 $\mu_1$、 $\sigma_1^2$；資產 2 的 $\mu_2$、 $\sigma_2^2$。資金按權重 $w_1$、 $w_2$ 分配， $w_1+w_2=1$：

$$
\begin{cases}\mu=w_1\mu_1+w_2\mu_2 & \text{（組合的平均報酬）}\\ \sigma^2=w_1^2\sigma_1^2+w_2^2\sigma_2^2+2w_1w_2\sigma_{12} & \text{（組合的風險）}\end{cases}
$$

**矩陣形式**（ $\sigma_{12}=\sigma_{21}$，共變異矩陣是對稱的）：

$$
\mu=\begin{bmatrix}\mu_1 & \mu_2\end{bmatrix}\begin{bmatrix}w_1\\ w_2\end{bmatrix}=\boldsymbol\mu^T\mathbf w,\qquad
\sigma^2=\begin{bmatrix}w_1 & w_2\end{bmatrix}\begin{bmatrix}\sigma_1^2 & \sigma_{12}\\ \sigma_{21} & \sigma_2^2\end{bmatrix}\begin{bmatrix}w_1\\ w_2\end{bmatrix}=\mathbf w^T\Sigma\,\mathbf w
$$

---

## 4. 兩個資產的效率前緣（p.6）🎤｜影片 09:49–13:09

![p.6 PO for Two Assets: Efficient Frontier](img/portfolio/p06.png)

令 $w_1=w$、 $w_2=1-w$（ $0\le w\le1$），只剩一個變數：

$$
\mu=w\mu_1+(1-w)\mu_2,\qquad \sigma^2=w^2\sigma_1^2+(1-w)^2\sigma_2^2+2w(1-w)\sigma_{12}
$$

w 變動時， $(\sigma,\mu)$ 在平面上畫出一條曲線。從第一式解出 w：

$$
w=\frac{\mu_2-\mu}{\mu_2-\mu_1},\qquad 1-w=\frac{\mu-\mu_1}{\mu_2-\mu_1}
$$

代入第二式，展開整理成 μ 的二次式（老師說「同學應該要自己推導一下」，11:13–11:20）：

$$
\sigma^2=\frac{(\sigma_1^2+\sigma_2^2-2\sigma_{12})\mu^2-2\big(\mu_2\sigma_1^2+\mu_1\sigma_2^2-(\mu_1+\mu_2)\sigma_{12}\big)\mu+\mu_2^2\sigma_1^2+\mu_1^2\sigma_2^2-2\mu_1\mu_2\sigma_{12}}{(\mu_2-\mu_1)^2}
$$

📝 這個展開式已用 sympy 驗證和原式完全相等。

**$\mu^2$ 的係數非負：**

$$
\sigma_1^2+\sigma_2^2-2\sigma_{12}\ \ge\ 2\sigma_1\sigma_2-2\sigma_{12}=2(\sigma_1\sigma_2-\sigma_{12})\ \ge\ 0
$$

- 第一個 ≥： $\sigma_1^2+\sigma_2^2\ge2\sigma_1\sigma_2$（AM-GM）。
- 第二個 ≥： $\sigma_{12}=\sigma_1\sigma_2\rho_{12}\le\sigma_1\sigma_2$。

所以 $\sigma^2=a\mu^2+b\mu+c$ 且 $a>0$，在 **σ-μ 平面上是雙曲線**（12:31–12:50）。

📝 **為什麼是雙曲線：** 配方後 $\sigma^2-a(\mu-h)^2=k$，k 就是最小變異數。 $k>0$ 時這正是雙曲線的標準形式。

📝 **投影片「 $\sigma_1^2+\sigma_2^2-2\sigma_{12}=0$ 時退化成拋物線」需要注意：**

- $\sigma_1^2+\sigma_2^2-2\sigma_{12}$ 就是 $V(X_1-X_2)$。它等於 0 時，必須 $\sigma_1=\sigma_2$ 且 $\rho_{12}=1$。
- 這時 μ 的一次項係數也剛好是 0，整個式子化簡成 $\sigma^2=\sigma_1^2$（sympy 驗證過），也就是一條**垂直線** $\sigma=\sigma_1$，不是真正的拋物線。
- 考試若問 p.23 第 2 題，建議寫投影片的條件，再補一句這個觀察。

---

## 5. n 個資產的問題定義（p.7）｜影片 13:09–16:30

![p.7 PO for n Assets: Problem Definition](img/portfolio/p07.png)

$$
\mu=\boldsymbol\mu^T\mathbf w,\qquad \sigma^2=\mathbf w^T\Sigma\,\mathbf w
$$

- $\mathbf w=[w_1,\dots,w_n]^T$：權重向量； $\boldsymbol\mu=[\mu_1,\dots,\mu_n]^T$：各資產的平均報酬。
- $\Sigma$：n 個資產的共變異矩陣，通常是正定（positive definite）；資料特殊時是半正定（14:22–14:39）。
- 沒特別說明時，向量都是**行向量**，所以寫成 $[\,\cdots]^T$（13:54–14:18）。

**固定報酬、最小化風險：**

$$
\min_{\mathbf w}\ \sigma^2=\mathbf w^T\Sigma\,\mathbf w\qquad \text{s.t.}\ \begin{cases}\mathbf 1^T\mathbf w=1 & \text{（權重總和為 1）}\\ \boldsymbol\mu^T\mathbf w=\mu_0 & \text{（報酬固定為 }\mu_0\text{，例如每年 5\%）}\end{cases}
$$

$\mathbf 1=[1,\dots,1]^T$。

---

## 6. 目標函數（p.8–9）｜影片 24:23–27:19

![p.8 Objective Functions for PO (1/2)](img/portfolio/p08.png)

![p.9 Objective Functions for PO (2/2)](img/portfolio/p09.png)

| 目標 | 式子 | 解法難度 |
|---|---|---|
| 固定報酬，最小化風險 | $\min\ \mathbf w^T\Sigma\mathbf w$，s.t. $\mathbf w^T\mathbf 1=1$、 $\boldsymbol\mu^T\mathbf w=\mu_0$ | 微分後全是一次式，直接解（25:10–25:14） |
| 固定風險，最大化報酬 | $\max\ \boldsymbol\mu^T\mathbf w$，s.t. $\mathbf w^T\mathbf 1=1$、 $\mathbf w^T\Sigma\mathbf w=\sigma_0^2$ | 限制式有二次項，微分後解不出來，較難（25:14–25:33） |
| 不管報酬，最小化風險 | $\min\ \mathbf w^T\Sigma\mathbf w$，s.t. $\mathbf w^T\mathbf 1=1$ | 見第 8 節 |
| 最大化夏普率 | $\max\ \frac{\mu-\mu_0}{\sigma}$，s.t. $\mathbf w^T\mathbf 1=1$ | 不能直接微分等於 0，要先轉換（25:49–26:22） |
| 最大化報酬與風險的差 | $\max\ \mu-\beta\sigma$，s.t. $\mathbf w^T\mathbf 1=1$ | 也可改成 $\mu-\beta\sigma^2$（26:24–26:47） |

- **原則：** μ 越大越好、σ 越小越好；權重加起來等於 1（26:49–26:57）。
- 實務上還有更多目標函數和限制式（27:00–27:09）。
- 📝 老師在 26:27 口述成「minimize」，投影片是 **maximize** $\mu-\beta\sigma$。

---

## 7. 固定報酬的 Lagrange 解法（p.17–18）｜影片 16:30–24:23

![p.17 POn: Min. Var. with Fixed Return](img/portfolio/p17.png)

**Lagrange multiplier：** 把兩個限制式乘上 $\lambda_1$、 $\lambda_2$ 加進目標函數，變成沒有限制式的問題，但多了兩個變數（16:36–17:24）：

$$
J(\mathbf w,\lambda_1,\lambda_2)=\mathbf w^T\Sigma\mathbf w+\lambda_1(\mathbf 1^T\mathbf w-1)+\lambda_2(\boldsymbol\mu^T\mathbf w-\mu_0)
$$

J 是二次式，梯度是一次式，令它等於 0（17:29–18:30）：

$$
\begin{cases}2\Sigma\mathbf w+\mathbf 1\lambda_1+\boldsymbol\mu\lambda_2=\mathbf 0 & (\nabla_{\mathbf w}J=0)\\ \mathbf 1^T\mathbf w=1 & (\partial J/\partial\lambda_1=0)\\ \boldsymbol\mu^T\mathbf w=\mu_0 & (\partial J/\partial\lambda_2=0)\end{cases}
$$

- 對 $\lambda$ 微分得到的就是原來的限制式（18:15–18:30）。
- 解出來的是特定值，應該寫 $\hat{\mathbf w}$、 $\hat\lambda$；為了簡化省略 hat（18:41–19:24）。
- 📝 投影片寫 $\max_{\mathbf w,\lambda}$，但對 $\mathbf w$ 而言是求**最小**變異數。Lagrange 函數的解是鞍點，用「梯度為 0」來找即可。

**n = 3 展開（19:29–20:04）：**

$$
\begin{bmatrix}2\Sigma_{11} & 2\Sigma_{12} & 2\Sigma_{13} & 1 & \mu_1\\ 2\Sigma_{21} & 2\Sigma_{22} & 2\Sigma_{23} & 1 & \mu_2\\ 2\Sigma_{31} & 2\Sigma_{32} & 2\Sigma_{33} & 1 & \mu_3\\ 1 & 1 & 1 & 0 & 0\\ \mu_1 & \mu_2 & \mu_3 & 0 & 0\end{bmatrix}\begin{bmatrix}w_1\\ w_2\\ w_3\\ \lambda_1\\ \lambda_2\end{bmatrix}=\begin{bmatrix}0\\ 0\\ 0\\ 1\\ \mu_0\end{bmatrix}
$$

![p.18 Block-form Solution](img/portfolio/p18.png)

**Block form（20:04–21:29）：**

$$
\begin{bmatrix}2\Sigma & B\\ B^T & \mathbf 0_{2\times2}\end{bmatrix}\begin{bmatrix}\mathbf w\\ \boldsymbol\lambda\end{bmatrix}=\begin{bmatrix}\mathbf 0_{n\times1}\\ \mathbf k\end{bmatrix},\quad
B=\begin{bmatrix}1 & \mu_1\\ \vdots & \vdots\\ 1 & \mu_n\end{bmatrix},\ \boldsymbol\lambda=\begin{bmatrix}\lambda_1\\ \lambda_2\end{bmatrix},\ \mathbf k=\begin{bmatrix}1\\ \mu_0\end{bmatrix}
$$

各區塊的維度： $\Sigma$ 是 $n\times n$，B 是 $n\times2$， $B^T$ 是 $2\times n$， $\mathbf w$ 是 $n\times1$， $\boldsymbol\lambda$ 和 $\mathbf k$ 是 $2\times1$（20:52–21:29）。

區塊可以像純量一樣相乘展開（21:32–22:10）：

$$
2\Sigma\mathbf w+B\boldsymbol\lambda=\mathbf 0,\qquad B^T\mathbf w=\mathbf k
$$

**常見錯誤：** 看到 $B^T\mathbf w=\mathbf k$ 就寫 $\mathbf w=(B^T)^{-1}\mathbf k$ 是**錯的**。 $B^T$ 是 $2\times n$，不是方陣，沒有反矩陣（22:18–23:07）。

**正確做法**（老師說留作作業，23:09–23:22）：

📝 由第一式得 $\mathbf w=-\frac12\Sigma^{-1}B\boldsymbol\lambda$，代入第二式：

$$
-\frac12B^T\Sigma^{-1}B\boldsymbol\lambda=\mathbf k\ \Rightarrow\ \boldsymbol\lambda=-2(B^T\Sigma^{-1}B)^{-1}\mathbf k
$$

再代回 $\mathbf w$：

$$
\mathbf w=\Sigma^{-1}B(B^T\Sigma^{-1}B)^{-1}\mathbf k
$$

- $B^T\Sigma^{-1}B$ 是 $2\times2$ 方陣，可以求反矩陣。
- 📝 已用 numpy 隨機產生 n = 3 的例子，確認這組公式和直接解 $5\times5$ 方程組的結果相同，而且滿足兩個限制式。

---

## 8. 不管報酬、只求最小風險（p.15–16）🔇

![p.16 Min. Variance Only (Block-form Solution)](img/portfolio/p16.png)

$$
\min_{\mathbf w}\ \sigma^2=\mathbf w^T\Sigma\mathbf w\qquad\text{s.t. }\ \mathbf 1^T\mathbf w=1
$$

Lagrange 函數 $J(\mathbf w,\lambda)=\mathbf w^T\Sigma\mathbf w+\lambda(\mathbf 1^T\mathbf w-1)$：

$$
\nabla_{\mathbf w}J=2\Sigma\mathbf w+\mathbf 1\lambda=\mathbf 0\ \Rightarrow\ \mathbf w=-\frac12\Sigma^{-1}\mathbf 1\lambda
$$

代入 $\mathbf 1^T\mathbf w=1$：

$$
-\frac12\mathbf 1^T\Sigma^{-1}\mathbf 1\,\lambda=1\ \Rightarrow\ \lambda=-\frac{2}{\mathbf 1^T\Sigma^{-1}\mathbf 1}
\qquad\Rightarrow\qquad
\mathbf w=\frac{\Sigma^{-1}\mathbf 1}{\mathbf 1^T\Sigma^{-1}\mathbf 1}
$$

📝 **補充：**

- 最小變異數本身是 $\sigma^2_{\min}=\mathbf w^T\Sigma\mathbf w=\frac{1}{\mathbf 1^T\Sigma^{-1}\mathbf 1}$（numpy 驗證過）。
- 這組權重就是效率前緣最左邊的 **minimum-variance portfolio**。
- 這個解允許權重是負的（放空）。如果限制 $0\le w_i\le1$，答案可能不同（見第 9 節 ρ = 1 的例子）。

---

## 9. n = 2 的三種特例（p.10–14）🔇

### 9.1 ρ = 1（p.10）

![p.10 ρ12 = 1](img/portfolio/p10.png)

$$
\sigma^2=w_1^2\sigma_1^2+w_2^2\sigma_2^2+2w_1w_2\sigma_1\sigma_2=(w_1\sigma_1+w_2\sigma_2)^2\ \Rightarrow\ \sigma=\lvert w_1\sigma_1+w_2\sigma_2\rvert
$$

- μ 和 σ 都是 $w_1$ 的一次式，所以 $w_1$ 從 0 變到 1 時，畫出連接 $(\sigma_1,\mu_1)$ 和 $(\sigma_2,\mu_2)$ 的**線段**。
- 最小變異數是 $\min(\sigma_1^2,\sigma_2^2)$：全部投資風險較小的那個資產。

📝 前提是 $0\le w_1\le1$（不放空）。若允許放空，取 $w_1=\frac{\sigma_2}{\sigma_2-\sigma_1}$（ $\sigma_1\ne\sigma_2$），也能讓 σ = 0。

### 9.2 ρ = 0（p.11）

![p.11 ρ12 = 0](img/portfolio/p11.png)

$\sigma^2=w_1^2\sigma_1^2+w_2^2\sigma_2^2$。用 **Cauchy–Schwarz 不等式**：

$$
(w_1^2\sigma_1^2+w_2^2\sigma_2^2)(\sigma_1^{-2}+\sigma_2^{-2})\ \ge\ (w_1+w_2)^2=1
$$

$$
\sigma^2\ \ge\ (\sigma_1^{-2}+\sigma_2^{-2})^{-1}=\frac{\sigma_1^2\sigma_2^2}{\sigma_1^2+\sigma_2^2}
$$

等號成立時 $w_1\sigma_1^2=w_2\sigma_2^2$：

$$
w_1=\frac{\sigma_2^2}{\sigma_1^2+\sigma_2^2},\qquad w_2=\frac{\sigma_1^2}{\sigma_1^2+\sigma_2^2}
$$

📝 **直覺：** 權重和變異數成反比，風險小的資產放比較多。即使兩者不相關，組合的風險也比任何單一資產小。

### 9.3 ρ = −1（p.12）

![p.12 ρ12 = −1](img/portfolio/p12.png)

$$
\sigma^2=w_1^2\sigma_1^2+w_2^2\sigma_2^2-2w_1w_2\sigma_1\sigma_2=(w_1\sigma_1-w_2\sigma_2)^2
$$

令 $w_1\sigma_1=w_2\sigma_2$，**風險可以降到 0**：

$$
w_1=\frac{\sigma_2}{\sigma_1+\sigma_2},\quad w_2=\frac{\sigma_1}{\sigma_1+\sigma_2},\qquad \mu=\frac{\sigma_2\mu_1+\sigma_1\mu_2}{\sigma_1+\sigma_2}
$$

### 9.4 ρ 從 −1 變到 1 的效率前緣（p.13–14）

![p.13 Efficient Frontier with Varying ρ12 (1/2)](img/portfolio/p13.png)

- p.13： $(\sigma_1,\mu_1)=(0.15,0.2)$、 $(\sigma_2,\mu_2)=(0.25,0.3)$。
- ρ = 1 是兩點間的直線；ρ 越小，曲線越往左彎（風險越低）；ρ = −1 時折成兩段直線，碰到 σ = 0 的點 (0, 0.2375)。
- 📝 驗算： $\frac{0.25(0.2)+0.15(0.3)}{0.15+0.25}=\frac{0.095}{0.4}=0.2375$ ✓。

![p.14 Efficient Frontier with Varying ρ12 (2/2)](img/portfolio/p14.png)

- p.14： $(0.2,0.1)$、 $(0.1,0.3)$，ρ = −1 的零風險點是 (0, 0.2333)。
- 📝 驗算： $\frac{0.1(0.1)+0.2(0.3)}{0.3}=\frac{0.07}{0.3}=0.2333$ ✓。
- 這個例子裡資產 2 報酬高、風險低，明顯比資產 1 好。

### 9.5 📝 n = 2 最小變異組合的一般公式

對 $\sigma^2(w)=w^2\sigma_1^2+(1-w)^2\sigma_2^2+2w(1-w)\sigma_{12}$ 微分，令其為 0（sympy 驗證過）：

$$
w_1^*=\frac{\sigma_2^2-\sigma_{12}}{\sigma_1^2+\sigma_2^2-2\sigma_{12}},\qquad
\sigma^2_{\min}=\frac{\sigma_1^2\sigma_2^2-\sigma_{12}^2}{\sigma_1^2+\sigma_2^2-2\sigma_{12}}
$$

- ρ = 0（ $\sigma_{12}=0$）時就是 9.2 的結果；ρ = −1 時 $\sigma^2_{\min}=0$。
- 這就是 p.23 第 4 題的答案。若算出的 $w_1^*$ 不在 [0, 1]，而且題目不允許放空，就取端點。

---

## 10. 效率前緣（p.19）｜影片 27:19–34:02

![p.19 Efficient Frontier](img/portfolio/p19.png)

- 每個資產是 σ-μ 平面上的一個點。權重任意變動時，所有組合點的**左上方包絡線**就是**效率前緣（Efficient Frontier）**（27:34–27:56）。
- **各目標函數對應的點：**

| 目標函數 | 在圖上的意義 |
|---|---|
| 固定 σ，最大化 μ | 畫一條垂直線，取它和前緣的交點（最高點）（28:08–28:31） |
| 固定 μ，最小化 σ | 畫一條水平線，取最左邊的交點（28:50–29:15） |
| 最大化夏普率 $\frac{\mu-\mu_f}{\sigma}$ | 從 $(0,\mu_f)$ 畫直線，夏普率就是斜率；**和前緣相切**的那條斜率最大，切點就是答案（29:27–31:37） |
| 最大化 $\mu-\beta\sigma$ | 畫斜率為 β 的直線，和前緣相切的那條在 σ = 0 的截距最大，截距就是 $\mu-\beta\sigma$（31:44–32:44） |
| 最小化 σ | 前緣最左邊的點，**minimum-variance portfolio**，最保守的投資（32:58–33:27） |

- **σ 越大，μ 也越大：** 想要更高報酬，就得承擔更高風險，這是不變的原則（28:39–28:47）。
- 📝 **注意：** 雙曲線的下半段（最小變異點以下）同樣風險卻報酬較低，不算效率前緣。

---

## 11. 資源（p.20）｜影片 34:02–36:04

![p.20 Resources](img/portfolio/p20.png)

- 範例：Google、Toyota、Coke、Pepsi 四支股票的組合。每一點是一組隨機權重，點夠多時就逼近效率前緣（34:18–34:34）。
- 顏色代表夏普率；紅星是夏普率最大的點，黃星是最小變異的點。

---

## 12. 其他要考慮的事（p.21）｜影片 36:04–41:26

| 問題 | 老師的說明 |
|---|---|
| μ 和 Σ 怎麼算？ | 例如用每個月的報酬率算平均和共變異矩陣；一般套裝軟體的共變異除以 **n−1**（36:23–37:04） |
| 什麼時候 rebalance？ | μ 會變（景氣、產業輪動），要定期重算，例如一年、三個月或一個月，稱為 auto rebalancing（37:13–38:00） |
| n 最多多少？ | 台股 1700 多支不可能全買；真的全買就等於買大盤，直接買台灣 50 就好（38:05–38:30） |
| 一次最多換幾支？ | 換越多，交易手續費越高；還有零股或整股的問題（38:32–39:01） |
| 個人風險屬性 | 積極的人可以 all in；退休軍公教比較保守，要轉成合適的目標函數（39:04–39:32） |
| 個人偏好 | 例如一定要有台積電，偏好要加進目標函數（39:36–40:02） |

- 銀行要幫上百萬顧客 rebalance，所以**演算法效率**很重要（40:07–40:39）。
- **機器人理財（Robo-advisor）**的核心就是 Portfolio Optimization（40:43–40:59）。
- 這裡講的是**長期持有**，不是當沖。短期進出靠的是運氣（41:02–41:23）。

---

## 13. 練習題（p.22–24）🔇

### 13.1 共變異矩陣（p.22）

和 MLE 投影片 p.14 是同一題，只是改稱兩個資產的**年報酬**： $X=[1,4,3,2,0]$、 $Y=[3,1,1,2,3]$，答案是 $\begin{bmatrix}2.5 & -1.5\\ -1.5 & 1\end{bmatrix}$（除以 n−1 = 4）。完整解法見 [Maximum Likelihood Estimate 筆記](<Maximum Likelihood Estimate.md>) 第 12.1 節。

### 13.2 n = 2 練習題（p.23–24）🎤

![p.23 Exercises: PO with n=2](img/portfolio/p23.png)

![p.24 Exercises: PO with n=2](img/portfolio/p24.png)

📝 **解答**（數字都用 Python 驗算過）：

**1. 什麼時候效率前緣退化成直線？**
- $\rho_{12}=1$：σ 和 μ 都是 w 的一次式，是連接兩點的線段（第 9.1 節）。
- $\rho_{12}=-1$ 時是兩段直線，在 σ = 0 處相接（第 9.3 節）。

**2. 什麼時候退化成拋物線？**
- 投影片答案： $\sigma_1^2+\sigma_2^2-2\sigma_{12}=0$（ $\mu^2$ 的係數為 0）。
- 但如第 4 節所述，這時 μ 的一次項也為 0，實際上是垂直線 $\sigma=\sigma_1=\sigma_2$。

**3. 什麼時候風險可以降到 0？權重是多少？**
- $\rho_{12}=-1$ 時， $w_1=\frac{\sigma_2}{\sigma_1+\sigma_2}$、 $w_2=\frac{\sigma_1}{\sigma_1+\sigma_2}$。

**4. 最小變異組合的一般公式？** 見第 9.5 節：

$$
w_1^*=\frac{\sigma_2^2-\sigma_{12}}{\sigma_1^2+\sigma_2^2-2\sigma_{12}},\quad
\sigma^2_{\min}=\frac{\sigma_1^2\sigma_2^2-\sigma_{12}^2}{\sigma_1^2+\sigma_2^2-2\sigma_{12}},\quad
\mu=w_1^*\mu_1+(1-w_1^*)\mu_2
$$

**5. 資產 1：μ = 0.2、σ = 0.1；資產 2：μ = 0.3、σ = 0.2。最小變異組合：**

| $\rho_{12}$ | $w_1$ | 最小變異數 $\sigma^2$ | σ | μ |
|---|---|---|---|---|
| 1 | 1 | 0.01 | 0.1 | 0.2 |
| 0 | 0.8 | 0.008 | 0.0894 | 0.22 |
| −1 | 2/3 | 0 | 0 | 0.2333 |

- ρ = 1： $w_1\in[0,1]$ 時全買資產 1。一般公式會算出 $w_1=\frac{0.04-0.02}{0.01+0.04-0.04}=2$，代表放空資產 2；若允許放空，風險也能降到 0。
- ρ = 0： $w_1=\frac{0.04}{0.05}=0.8$， $\sigma^2=\frac{0.01\times0.04}{0.05}=0.008$， $\mu=0.8(0.2)+0.2(0.3)=0.22$。
- ρ = −1： $w_1=\frac{0.2}{0.3}=\frac23$， $\mu=\frac23(0.2)+\frac13(0.3)=0.2333$。

**6. 同上資產， $\rho_{12}=0$：**
- $w_1=0.4$、 $w_2=0.6$：
  - $\mu=0.4(0.2)+0.6(0.3)=0.26$
  - $\sigma^2=0.16(0.01)+0.36(0.04)=0.0016+0.0144=0.016$， $\sigma=0.1265$
- 最小變異組合： $w_1=0.8$， $\mu=0.22$， $\sigma=0.0894$（同第 5 題）。

**7. 同上資產， $\rho_{12}=0.4$**（ $\sigma_{12}=0.4\times0.1\times0.2=0.008$）：
- $w_1=0.4$、 $w_2=0.6$：
  - $\mu=0.26$
  - $\sigma^2=0.016+2(0.4)(0.6)(0.008)=0.016+0.00384=0.01984$， $\sigma=0.1409$
- 最小變異組合：
  - $w_1=\frac{0.04-0.008}{0.01+0.04-0.016}=\frac{0.032}{0.034}=0.9412$
  - $\mu=0.9412(0.2)+0.0588(0.3)=0.2059$
  - $\sigma^2=\frac{0.0004-0.000064}{0.034}=0.009882$， $\sigma=0.0994$

📝 比較第 6、7 題：相關係數從 0 升到 0.4，同樣權重的風險從 0.1265 升到 0.1409，分散風險的效果變差。
