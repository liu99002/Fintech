# Linear Combination of Random Variables（隨機變數的線性組合）筆記

> 來源：`Linear combination of random variables.pptx`（共 4 頁）＋ `Linear combination of random variables.srt`（影片約 17:51）
> 講者：張智星教授｜0930 週的 pre-class reading（課前預習影片）

## 標註說明

| 標記 | 意義 |
|---|---|
| 📝 | Claude 補充的推導、算例或更正，不是投影片原文 |

---

## 考試相關

- **投影片沒有 Quiz 標籤**，影片裡也沒有提到考試。
- 老師說這些公式在後面的 **Portfolio Optimization** 會用到（17:15–17:23）；0923 的 Sharpe ratio 也用它推導 $\sqrt{252}$。
- 依老師「只要是數學都是容易考的東西」（11/11 上課）的原則，📝 推測考點如下：

| 可能性 | 投影片 | 要會什麼 | 出處（影片時間） |
|---|---|---|---|
| 高 | p.3–4 | **證明** $V(aX+bY)=a^2\sigma_X^2+b^2\sigma_Y^2+2ab\,\sigma_{XY}$ | （12:39–13:15、15:03–17:13） |
| 高 | p.3 | 用公式算兩個資產組合後的平均與變異數 | （11:39–13:15） |
| 中 | p.3 | 證明 $V(X)=E(X^2)-\mu_X^2$ | （08:29–09:53） |
| 中 | p.2 | 給離散機率分布，算期望值與變異數 | （06:11–07:20） |
| 低 | p.4 | 相關係數的定義與範圍 $-1\le\rho_{XY}\le1$ | （14:19–14:57） |

---

## 1. 隨機變數：離散與連續（p.2）｜影片 00:00–08:01

![p.2 Math Background: Random Variables](img/lincomb/p02.png)

| | 離散（Discrete） | 連續（Continuous） |
|---|---|---|
| 值 | 有限個或可數個 | 任意實數 |
| 機率表示 | Discrete Probability Distribution（機率質量函數） | **PDF**（Probability Density Function，機率密度函數） $f(x)$ |
| 總和為 1 | $\sum_i p(x_i)=1$ | $\int_{-\infty}^{\infty}f(x)\,dx=1$（曲線下面積為 1） |
| 期望值 | $E(X)=\sum_{i=1}^{N}p(x_i)\,x_i$ | $E(X)=\int_{-\infty}^{\infty}x\,f(x)\,dx$ |

**離散的例子：**

- **p.2 左圖：** X 可能是 1、3、7，機率分別是 0.2、0.5、0.3，加起來要等於 1（00:47–01:23）。
- **丟兩個銅板，X = 正面次數（01:23–02:29）：** 結果有 00、01、10、11 四種。

| x | 0 | 1 | 2 |
|---|---|---|---|
| P(x) | 1/4 | 2/4 | 1/4 |

期望值 $E(X)=0\cdot\frac14+1\cdot\frac24+2\cdot\frac14=1$，平均會出現一個正面（06:27–06:49）。

📝 老師在 06:21–06:25 口述成「1/4、1/4、1/4」，應該是 1/4、2/4、1/4，後面計算時用的是正確的 2/4。

**連續的例子（03:08–05:37）：**

- 台灣每日平均溫度，平均約 23 度。
- 「明天剛好 24 度」的機率算不出來，因為溫度可能是 24.17589231……
- 所以改問區間：明天溫度介於 24 到 26 度的機率是 $\int_{24}^{26}f(x)\,dx$，也就是曲線下 24 到 26 的面積。

📝 **p.2 右圖是常態分布：** 平均 ±1σ 內約 68.2%（34.1% × 2）、±2σ 內約 95.4%、±3σ 內約 99.7%。

📝 **算例：**

- **p.2 左圖的分布：**
  - $E(X)=0.2\cdot1+0.5\cdot3+0.3\cdot7=3.8$
  - $E(X^2)=0.2\cdot1+0.5\cdot9+0.3\cdot49=19.4$
  - $V(X)=19.4-3.8^2=4.96$
- **兩個銅板：** $E(X^2)=0+\frac24+4\cdot\frac14=1.5$，所以 $V(X)=1.5-1^2=0.5$。
- **擲兩顆骰子的點數和**（老師在 02:38–02:58 提出問題，沒有算）：

| 和 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 機率（/36） | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |

$E=7$， $V=\frac{35}{6}$。也可以用第 2 節的公式：一顆骰子 $\mu=3.5$、 $\sigma^2=\frac{35}{12}$，兩顆**獨立**相加，平均 $3.5+3.5=7$，變異數 $\frac{35}{12}+\frac{35}{12}=\frac{35}{6}$。

---

## 2. 線性組合的公式（p.3）｜影片 08:01–13:43

![p.3 Linear Combination of Random Variables](img/lincomb/p03.png)

### 2.1 定義

| 名稱 | 公式 |
|---|---|
| 平均（Mean） | $\mu_X=E(X)$ |
| 變異數（Variance） | $\sigma_X^2=V(X)=E\big((X-\mu_X)^2\big)=E(X^2)-\mu_X^2$ |
| 共變異數（Covariance） | $\sigma_{XY}=\sigma_{YX}=E\big((X-\mu_X)(Y-\mu_Y)\big)=E(XY)-\mu_X\mu_Y$ |

**推導 $V(X)=E(X^2)-\mu_X^2$**（08:55–09:53）： $E$ 是**線性運算子**，可以拆開，而且 $\mu_X$ 是常數。

$$
\begin{aligned}
E\big((X-\mu_X)^2\big)&=E\big(X^2-2\mu_X X+\mu_X^2\big)\\
&=E(X^2)-2\mu_X E(X)+\mu_X^2\\
&=E(X^2)-2\mu_X^2+\mu_X^2=E(X^2)-\mu_X^2
\end{aligned}
$$

📝 **共變異數的展開**（老師說「展開就得到」，10:19–10:21）：

$$
E\big((X-\mu_X)(Y-\mu_Y)\big)=E(XY)-\mu_Y E(X)-\mu_X E(Y)+\mu_X\mu_Y=E(XY)-\mu_X\mu_Y
$$

### 2.2 單一變數乘上常數（10:27–11:33）

$$
E(aX)=aE(X)\Rightarrow\mu_{aX}=a\mu_X,\qquad V(aX)=a^2V(X)\Rightarrow\sigma_{aX}^2=a^2\sigma_X^2
$$

📝 變異數要乘 $a^2$，因為 $V(aX)=E\big((aX-a\mu_X)^2\big)=a^2E\big((X-\mu_X)^2\big)$。

### 2.3 兩個變數（不一定獨立）（11:39–13:15）

$$
E(aX+bY)=aE(X)+bE(Y)\Rightarrow\mu_{aX+bY}=a\mu_X+b\mu_Y
$$

$$
\sigma_{aX+bY}^2=a^2\sigma_X^2+b^2\sigma_Y^2+2ab\,\sigma_{XY}=a^2\sigma_X^2+b^2\sigma_Y^2+2ab\,\sigma_X\sigma_Y\rho_{XY}
$$

- **平均是線性的**，直接相加。
- **變異數不是**，多了一項共變異數 $2ab\,\sigma_{XY}$。
- 📝 X、Y 獨立時 $\sigma_{XY}=0$，變異數才可以直接相加： $a^2\sigma_X^2+b^2\sigma_Y^2$。0923 Sharpe ratio 的 $\sigma_y^2=252\sigma_d^2$ 就是用這個。

📝 **容易錯的地方：** $V(X-Y)=\sigma_X^2+\sigma_Y^2-2\sigma_{XY}$（ $a=1$、 $b=-1$）。獨立時是 $\sigma_X^2+\sigma_Y^2$，變異數是**相加**，不是相減。

---

## 3. 變異數公式的證明（p.4）｜影片 13:43–17:51

![p.4 Proof of Variance after Combination](img/lincomb/p04.png)

依變異數的定義，一步一步展開（15:11–16:43）：

$$
\begin{aligned}
V(aX+bY)&=E\big((aX+bY-E(aX+bY))^2\big)\\
&=E\big((aX+bY-a\mu_X-b\mu_Y)^2\big)\\
&=E\big((a(X-\mu_X)+b(Y-\mu_Y))^2\big)\\
&=E\big(a^2(X-\mu_X)^2+b^2(Y-\mu_Y)^2+2ab(X-\mu_X)(Y-\mu_Y)\big)\\
&=a^2E\big((X-\mu_X)^2\big)+b^2E\big((Y-\mu_Y)^2\big)+2abE\big((X-\mu_X)(Y-\mu_Y)\big)\\
&=a^2\sigma_X^2+b^2\sigma_Y^2+2ab\,\sigma_{XY}\\
&=a^2\sigma_X^2+b^2\sigma_Y^2+2ab\,\sigma_X\sigma_Y\rho_{XY}
\end{aligned}
$$

每一步的理由：

1. 變異數的定義。
2. 平均是線性的： $E(aX+bY)=a\mu_X+b\mu_Y$。
3. 重新分組。
4. 展開平方 $(u+v)^2=u^2+v^2+2uv$。
5. $E$ 是線性運算子，常數可以提出來。
6. 代入變異數與共變異數的定義。
7. 代入相關係數的定義。

**相關係數（correlation coefficient）：**

$$
\rho_{XY}=\frac{\sigma_{XY}}{\sigma_X\sigma_Y},\qquad -1\le\rho_{XY}\le1
$$

- 老師說可以用 **Cauchy–Schwarz 不等式**證明範圍（14:51–15:01）。
- 📝 老師在 16:51 口述成「σX 加上 σY 乘上 ρXY」，應該是**相乘**： $\sigma_{XY}=\sigma_X\sigma_Y\rho_{XY}$。

📝 **證明 $-1\le\rho_{XY}\le1$（兩種方法）：**

1. **Cauchy–Schwarz：** $\lvert E(UV)\rvert\le\sqrt{E(U^2)E(V^2)}$。取 $U=X-\mu_X$、 $V=Y-\mu_Y$，得到 $\lvert\sigma_{XY}\rvert\le\sigma_X\sigma_Y$。
2. **變異數不可能是負的：** 令 $U=\frac{X}{\sigma_X}$、 $V=\frac{Y}{\sigma_Y}$，代入本頁的公式：
   $$
   0\le V(U\pm V)=1+1\pm2\rho_{XY}=2(1\pm\rho_{XY})
   $$
   所以 $1+\rho_{XY}\ge0$ 而且 $1-\rho_{XY}\ge0$，也就是 $-1\le\rho_{XY}\le1$。

📝 **算例（投資組合的預告）：** 兩支股票報酬的標準差 $\sigma_X=0.2$、 $\sigma_Y=0.1$，資金 60% 放 X、40% 放 Y（ $a=0.6$、 $b=0.4$）。

$$
\sigma_P^2=0.36(0.04)+0.16(0.01)+2(0.6)(0.4)(0.2)(0.1)\rho=0.016+0.0096\rho
$$

| $\rho$ | $\sigma_P^2$ | $\sigma_P$ |
|---|---|---|
| 1 | 0.0256 | 0.160 |
| 0 | 0.0160 | 0.126 |
| −0.5 | 0.0112 | 0.106 |
| −1 | 0.0064 | 0.080 |

- $\rho=1$ 時 $\sigma_P=0.6(0.2)+0.4(0.1)=0.16$，就是標準差的加權平均。
- **$\rho$ 越小，組合的風險越低**，這就是分散投資的原理，也是 Portfolio Optimization 的出發點。
- 這些數字都用 Python 算過， $\rho=-0.5$ 的情況也用模擬驗證過。
