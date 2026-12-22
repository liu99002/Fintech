# Jensen's Inequality（Jensen 不等式與算幾不等式）筆記

> 來源：`Jensen's inequality.pptx`（共 15 頁）＋ `Jensen's inequality.srt`（影片約 33:52）
> 講者：張智星教授｜0923 週的 pre-class reading（課前預習影片）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🔇 | 投影片有，但影片中沒有講解 |
| 📝 | Claude 補充的推導、算例或更正，不是投影片原文 |

> ⚠️ 影片中老師**沒有**口頭提到考試，考點只能依投影片的 Quiz 標籤判斷。
> 投影片日期是 2025/9/23，影片的頁碼標示「x/10」，可能是今年錄的；但 p.11–15 的練習題影片沒講。
> 影片 24:12–31:02 把 p.6–7 的 Jensen 不等式又講了一次，內容和 14:20–21:54 相同。
> 老師的出題原則：「只要是數學都是容易考的東西，如果是那些觀念題反而不容易考。」（11/11 上課）

---

## 🔴 考點總覽

★★ = 有 Quiz 標籤，但影片中沒親口說會考；★ = 沒有標籤，但是考點的基礎。

| 優先 | 投影片 | 要會什麼 | 依據（影片時間） |
|---|---|---|---|
| ★★ | p.8 🔴 | **算幾不等式**的敘述與等號條件；**用 Jensen 不等式證明**（取 $f(x)=\ln x$、 $\lambda_i=1/n$） | Quiz 標籤標在「AM-GM inequality」旁（21:58–23:52） |
| ★ | p.6–7 | Jensen 不等式（凹函數）： $f(\sum\lambda_ix_i)\ge\sum\lambda_if(x_i)$，以及幾何解釋 | p.8 的證明直接套用它（14:20–21:54） |
| ★ | p.2–5 | Convex combination 的定義（ $\lambda_i\ge0$、 $\sum\lambda_i=1$）；凸函數與凹函數的三種等價說法 | Jensen 不等式的基礎（00:50–14:20） |
| ★ | p.11–15 🔇 | 用算幾不等式解最佳化：無蓋盒子、圓柱、圓錐的最大體積 | 投影片的練習題；影片沒講，下面附完整解答 |

---

## 1. Convex combination（p.2）｜影片 00:50–08:20

![p.2 Convex Combination](img/jensen/p02.png)

**定義：** $d$ 維空間中 $n$ 個點 $\mathbf{x}_1,\ldots,\mathbf{x}_n$ 的 convex combination 是

$$\sum_{i=1}^n\lambda_i\mathbf{x}_i,\qquad \lambda_i\ge0,\quad \sum_{i=1}^n\lambda_i=1$$

| $n$ | 所有 convex combination 形成的集合 |
|---|---|
| 2 | $\mathbf{x}_1$ 和 $\mathbf{x}_2$ 連線上的任一點 |
| 3 | 三角形內部（含邊界），三角形外的點 Q 表示不出來 |
| 4 以上 | 這些點的 convex hull |

- **$\lambda$ 是比值，不是長度**（02:36–02:42）。 $n=2$ 時， $\lambda_1\to1$ 點就靠近 $\mathbf{x}_1$； $\lambda_1\to0$ 點就靠近 $\mathbf{x}_2$。
- **$n=3$ 的證明**（03:46–06:06）：三角形內任一點 P，先連 $\mathbf{x}_3$ P 延伸交 $\mathbf{x}_1\mathbf{x}_2$ 於 Q。
  1. $Q=\alpha_1\mathbf{x}_1+\alpha_2\mathbf{x}_2$，其中 $\alpha_1+\alpha_2=1$。
  2. $P=\beta_1Q+\beta_2\mathbf{x}_3$，其中 $\beta_1+\beta_2=1$。
  3. 代入得 $P=\beta_1\alpha_1\mathbf{x}_1+\beta_1\alpha_2\mathbf{x}_2+\beta_2\mathbf{x}_3$。
  4. 係數都 $\ge0$，總和是 $\beta_1(\alpha_1+\alpha_2)+\beta_2=\beta_1+\beta_2=1$。

## 2. Convex hull（p.3）｜影片 08:20–10:04

![p.3 Convex Hull](img/jensen/p03.png)

- **定義：** 集合 $X$ 中 $n$ 個點所有 convex combination 形成的集合，就是 $X$ 的 **convex hull**（凸包）。
- **橡皮筋比喻（rubber band analogy）：** 用一條橡皮筋把所有點套住，鬆手後橡皮筋圍出的區域就是 convex hull。
- $X$ 可以是零散的點、多邊形或線段，做法都一樣。

## 3. 凸函數與凹函數（p.4–5）｜影片 10:08–14:20

![p.4 Convex Functions](img/jensen/p04.png)

![p.5 Concave Functions](img/jensen/p05.png)

| | 凸函數 convex（向上凹） | 凹函數 concave（向下凹） |
|---|---|---|
| 兩點連線 | 在函數圖形**上方** | 在函數圖形**下方** |
| 二階導數 | $f''\ge0$（nonnegative） | $f''\le0$（nonpositive） |
| 凸集合 | 函數圖形**上方**的區域是 convex set | 函數圖形**下方**的區域是 convex set |
| 例子 | $y=x^2$、 $y=e^x$ | $y=\ln x$： $y'=\frac1x$、 $y''=-\frac{1}{x^2}<0$ |

- **Convex set 的另一個定義**（11:00–11:16）：集合中任取兩點，連線上的每一點都還在集合裡。
- $f''\ge0$ 表示斜率一路增加，所以曲線向上彎（11:48–12:01）。

📝 **中文名稱容易混淆：** 台灣課本常說「凸函數」= convex，「凹函數」= concave，但口語的「向上凹」指的是 convex。作答時直接寫英文 convex / concave，再附上「連線在上方或下方」的說明，最不會錯。

## 4. Jensen 不等式（p.6–7）｜影片 14:20–21:54

![p.6 Jensen's Inequality when n=2](img/jensen/p06.png)

**$n=2$：** 若 $f$ 是**凹函數**（concave），則

$$f(\lambda_1x_1+\lambda_2x_2)\ge\lambda_1f(x_1)+\lambda_2f(x_2),\qquad \lambda_1+\lambda_2=1,\ \lambda_1,\lambda_2\ge0$$

**幾何意義**（14:56–16:36）：

- 左邊是曲線在 $x=\lambda_1x_1+\lambda_2x_2$ 的高度。
- 右邊是 $(x_1,f(x_1))$ 和 $(x_2,f(x_2))$ 連線在同一個 $x$ 的高度。
- 凹函數的連線在曲線下方，所以左邊 ≥ 右邊。這就是凹函數的定義。

![p.7 Jensen's Inequality in General](img/jensen/p07.png)

**一般情況：** 若 $f$ 是凹函數，則

$$f\left(\sum_{i=1}^n\lambda_ix_i\right)\ge\sum_{i=1}^n\lambda_if(x_i),\qquad \sum_{i=1}^n\lambda_i=1,\ \lambda_i\ge0$$

**老師的幾何證明**（17:20–21:54，不用歸納法）：

1. 曲線上的 $n$ 個點 $(x_i,f(x_i))$ 圍成一個 convex hull（ $n=3$ 時是三角形）。
2. 因為 $f$ 是凹函數，這個 convex hull **整個在曲線下方**。
3. 點 $\left(\sum\lambda_ix_i,\ \sum\lambda_if(x_i)\right)$ 是這 $n$ 點的 convex combination，所以落在 convex hull 裡面。
4. 同一個 $x$ 座標 $\sum\lambda_ix_i$ 上，曲線的高度 $f(\sum\lambda_ix_i)$ 一定 ≥ 這個點的高度 $\sum\lambda_if(x_i)$。

📝 **凸函數版本（方向相反）：** 若 $f$ 是 convex，則 $f\left(\sum\lambda_ix_i\right)\le\sum\lambda_if(x_i)$。很多教科書和機率課用的是這個版本，例如 $f(E[X])\le E[f(X)]$。投影片用的是凹函數版本，因為接下來要取 $f=\ln x$。

📝 14:40–14:44 老師在講凹函數的例子時，口誤說成「convex function 的定義」；投影片寫的是 concave 才對。

## 5. 算幾不等式（p.8–9）🔴｜影片 21:58–24:10

![p.8 Inequality of Arithmetic and Geometric Means](img/jensen/p08.png)

**🔴 AM-GM inequality（算術平均數 ≥ 幾何平均數）：**

$$\frac{1}{n}\sum_{i=1}^nx_i\ \ge\ \left(\prod_{i=1}^nx_i\right)^{1/n},\qquad x_i\ge0$$

**等號成立：** 只有在 $x_1=x_2=\cdots=x_n$ 時。

**用 Jensen 不等式證明**（23:02–23:40）：取 $f(x)=\ln x$（凹函數）、 $\lambda_i=\frac1n$。

1. 套 Jensen 不等式：

$$\ln\left(\frac{\sum_{i=1}^nx_i}{n}\right)\ge\frac1n\sum_{i=1}^n\ln x_i$$

2. 右邊用對數性質，把加法變乘法、 $\frac1n$ 移進去當次方：

$$\frac1n\sum_{i=1}^n\ln x_i=\frac1n\ln\left(\prod_{i=1}^nx_i\right)=\ln\left(\left(\prod_{i=1}^nx_i\right)^{1/n}\right)$$

3. $\ln$ 是遞增函數，兩邊拿掉 $\ln$，不等號方向不變，得證。

📝 **作答時要寫出的關鍵點：** ① $\ln x$ 是凹函數，因為 $(\ln x)''=-1/x^2<0$；② $\lambda_i=1/n$ 滿足 $\lambda_i\ge0$、總和為 1；③ $\ln$ 遞增，所以可以拿掉。（嚴格來說 $\ln$ 只定義在 $x>0$；若某個 $x_i=0$，右邊幾何平均為 0，不等式直接成立。）

📝 **算例：** $1,2,4,8$ 的算術平均是 $3.75$，幾何平均是 $(64)^{1/4}=2\sqrt2\approx2.83$，確實 $3.75\ge2.83$。

- 投影片說 Wikipedia 上的證明「Cumbersome!」（很笨拙），用 Jensen 不等式就很簡單（22:38–22:42）。

![p.9 Proof by Induction](img/jensen/p09.png)

**p.9 歸納法證明**（23:54–24:10）：老師說「看起來就是比較笨一點，你看不到它的直覺」。

- $n=2$： $\ln\frac{x_1+x_2}{2}\ge\frac{\ln x_1+\ln x_2}{2}$，也可以從 $(\sqrt{x_1}-\sqrt{x_2})^2\ge0$ 開始證。
- 由 $n=k$ 推 $n=k+1$：把前 $k$ 個數的平均看成一個數，以權重 $\frac{k}{k+1}$ 和 $\frac{1}{k+1}$ 和 $x_{k+1}$ 做兩點的 Jensen 不等式，再套用 $n=k$ 的假設。

## 6. 總結：看到直覺最重要（p.10）｜影片 31:20–33:52

![p.10 Summary](img/jensen/p10.png)

- 算幾不等式可以由 Jensen 不等式推出；Jensen 不等式可以由 convex combination 證明。
- **"Seeing the insight is the key to math!"**（31:48–31:56）

**兩個看圖就懂的證明：**

- **$\frac{a+b}{2}\ge\sqrt{ab}$**（31:56–32:44）：
  1. 以 $a+b$ 為直徑畫半圓，直徑上分成長度 $a$ 和 $b$ 兩段。
  2. 在分點往上畫垂線交半圓於 G，三角形 PGR 是直角三角形，高 $GQ=\sqrt{ab}$。
  3. 半徑是 $\frac{a+b}{2}$，而任何一條垂直的弦一半都不會超過半徑，所以 $\frac{a+b}{2}\ge\sqrt{ab}$。等號在 $a=b$ 時（Q 剛好在圓心）。
- **$(x+y)^2\ge4xy$**（32:50–33:20）：邊長 $x+y$ 的正方形裡，可以放進 4 個 $x\times y$ 的長方形，中間剩一個邊長 $\lvert x-y\rvert$ 的小正方形。

📝 第一個證明中「高 $=\sqrt{ab}$」的原因：直角三角形斜邊上的高 $h$ 滿足 $h^2=a\cdot b$（射影定理，兩個小三角形相似）。第二個證明寫成式子就是 $(x+y)^2=4xy+(x-y)^2\ge4xy$。

## 7. 算幾不等式的應用題（p.11–15）🔇

影片沒講這幾頁。**技巧：** 把「固定的量」（表面積）拆成幾項，讓它們的**乘積**和「要最大化的量」（體積）有關，再套算幾不等式；**等號條件**就是最佳解。以下答案都已用 Python 數值最佳化驗算。

### 7.1 無蓋長方體盒子（p.12）

**題目：** 用 12 平方英尺的紙板做無蓋盒子，底邊 $x,y$、高 $h$。體積最大時 $x+y+h=$？

📝 **解：**

1. 表面積： $xy+2xh+2yh=12$；體積： $V=xyh$。
2. 三項的乘積： $xy\cdot2xh\cdot2yh=4x^2y^2h^2=4V^2$。
3. 算幾不等式：

$$\frac{xy+2xh+2yh}{3}\ge\sqrt[3]{4V^2}\ \Rightarrow\ 4\ge\sqrt[3]{4V^2}\ \Rightarrow\ V\le4$$

4. 等號條件： $xy=2xh=2yh=4$。由 $2xh=2yh$ 得 $x=y$；由 $xy=2xh$ 得 $y=2h$。所以 $x=y=2$、 $h=1$。

**答案： $x+y+h=5$**（最大體積 4）。

### 7.2 無蓋正方形底盒子（p.13）

**題目：** 底是邊長 $x$ 的正方形、高 $h$，紙板 12 平方英尺。體積最大時 $x/h=$？

📝 **解：** 表面積 $x^2+4xh=12$，拆成 $x^2+2xh+2xh$，乘積 $4x^4h^2=4V^2$，和上一題相同，得 $V\le4$。等號條件 $x^2=2xh$，所以 $x=2h$，即 $x=2$、 $h=1$。

**答案： $x/h=2$**

### 7.3 無蓋圓柱（p.14）

**題目：** 底半徑 $r$、高 $h$，紙板 12 平方公尺。體積最大時 $r/h=$？

📝 **解：**

1. 表面積： $\pi r^2+2\pi rh=12$，拆成 $\pi r^2+\pi rh+\pi rh$。
2. 乘積： $\pi^3r^4h^2=\pi(\pi r^2h)^2=\pi V^2$。
3. 算幾不等式： $4\ge\sqrt[3]{\pi V^2}$，所以 $V\le\dfrac{8}{\sqrt\pi}\approx4.51$。
4. 等號條件： $\pi r^2=\pi rh$，所以 $r=h=\dfrac{2}{\sqrt\pi}\approx1.128$。

**答案： $r/h=1$**

### 7.4 無蓋圓錐（p.15）

**題目：** 開口圓半徑 $r$、高 $h$，紙板（側面積）12 平方公尺。體積最大時 $h^2/r^2=$？

📝 **解：**

1. 側面積： $\pi r\sqrt{r^2+h^2}=12$，兩邊平方得 $r^4+r^2h^2=c$，其中 $c=(12/\pi)^2$ 是常數。
2. 體積 $V=\frac13\pi r^2h$，所以要最大化 $r^4h^2$。
3. 把 $r^2h^2$ 拆成兩半： $r^4+\frac{r^2h^2}{2}+\frac{r^2h^2}{2}=c$，三項乘積 $=\frac{r^8h^4}{4}=\frac{(r^4h^2)^2}{4}$。
4. 算幾不等式：左邊平均是 $c/3$，固定；所以乘積最大、也就是 $r^4h^2$ 最大時，三項相等。
5. 等號條件： $r^4=\frac{r^2h^2}{2}$，所以 $h^2=2r^2$。

**答案： $h^2/r^2=2$**（此時 $r\approx1.485$、 $h\approx2.100$、 $V\approx4.85$）。
