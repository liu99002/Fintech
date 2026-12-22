# Backpropagation (BP) for Adaptive Networks（倒傳遞）筆記

> 來源：`Backpropagation (BP) for adaptive networks.pptx`（共 15 頁）＋ `Backpropagation (BP) for adaptive networks.srt`（影片約 41:05）
> 講者：張智星老師｜1104 週課前預習影片

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🔇 | 投影片有，但影片中沒有專門講解 |
| 📝 | Claude 補充的推導、算例或更正，不是投影片原文 |

> ⚠️ **考試範圍：** 影片中老師沒有說這份會考，只有 p.11 有「Quiz!」標籤。錄影年份影片沒有交代（投影片日期是 2024/11，推測是往年錄的）。我也沒找到今年老師明說這個主題會考；不過老師在 11/11 說過「只要是數學都是容易考的東西」，而這份幾乎都是計算，建議當成期末範圍準備（📝 這是推論）。

---

## 🔴 考點總覽

★★ = 投影片有 Quiz! 標籤，但老師沒有口頭說會考；★ = 沒有標籤，但它是 ★★ 的基礎，或屬於很容易出題的計算

| 優先 | 投影片 | 要會什麼 | 老師原話或依據（影片時間） |
|---|---|---|---|
| ★★ | p.11 🔴🔇 | 推導 sigmoid 與 tanh(x/2) 的微分，並**用 y 表示 y'** | 影片沒停在這頁；講 p.12 時說「這是我們常常用到的式子」（35:29） |
| ★ | p.15 | 四個函數的 y' 都改寫成 y 的函數；由 sigmoid 推出 tanh(x/2) 的微分 | 「怎麼把這個微分項 表示成它自己」（40:18） |
| ★ | p.8–9 | 給一個 adaptive network，用連鎖律寫出 output 對參數的微分 | 「你只要看到說這個訊號的流動」「把這兩個導函式直接寫出來」（22:34–22:57） |
| ★ | p.12–13 | 寫出 2 層、3 層 MLP 的 ∂o/∂α | 33:44–40:18 |
| ★ | p.7 | BP 是什麼？和 gradient descent 有什麼不同？ | 「他並不是Gradient Decent」「千萬不要搞錯」（19:34） |
| ★ | p.14 🔇 | 說明 gradient vanishing 的成因與解法 | 這支影片沒講，MLP 影片 46:10–51:36 有講 |

---

## 1. 微分複習（p.2）｜影片 0:20–6:26

**定義：** $y'=\dfrac{dy}{dx}=\lim_{\Delta x\to 0}\dfrac{\Delta y}{\Delta x}$，可以看成**斜率**，也可以看成**放大率**（input 動一點，output 會動幾倍）。

| 函數 | 微分 |
|---|---|
| $y=x^m$（m 不必是整數） | $mx^{m-1}$ |
| $y=e^x$ | $e^x$（等於自己） |
| $y=\ln x$ | $1/x$ |
| 連鎖律 $y=f(g(x))$ | $f'(g(x))\,g'(x)$ |
| 乘法律 $y=f(x)g(x)$ | $f'g+fg'$ |

老師說前三個基本公式要直接背下來（4:15），並留了兩個練習（3:09、3:31）：

📝 **解答：**
- $y=\sqrt x=x^{1/2}\Rightarrow y'=\dfrac{1}{2\sqrt x}$
- $y=2^x=e^{x\ln2}\Rightarrow y'=2^x\ln 2$

---

## 2. Adaptive network 是什麼（p.3）｜影片 6:26–10:42

![p.3 Adaptive networks](img/bp/p03.png)

- **Feedforward 架構**：所有箭頭都往同一個方向走，不會繞回來。
- 每個節點可以是**任意函數**，節點裡可以有可調參數（圖中方框裡的 α、β、γ），參數也可以共用。
- **MLP 只是 adaptive network 的一個特例**（7:06）。
- 目標：調整參數，讓 output 越來越接近訓練資料。迴歸和分類都適用。

---

## 3. 連鎖律：放大率相乘、路徑相加（p.4–6）｜影片 10:42–18:32

![p.5 Chain rule：單一路徑](img/bp/p05.png)

**單一路徑：相乘。** $y=f(x),\ z=g(y)$：

$$\frac{dz}{dx}=\frac{dz}{dy}\cdot\frac{dy}{dx}$$

![p.6 Chain rule：兩條路徑](img/bp/p06.png)

**多條路徑：每條各自相乘，再加起來。** $y=f(x),\ z=g(x),\ u=h(y,z)$：

$$\frac{du}{dx}=\frac{\partial u}{\partial y}\frac{dy}{dx}+\frac{\partial u}{\partial z}\frac{dz}{dx}$$

特例： $h(y,z)=yz$ 時，上式變成 $g(x)f'(x)+f(x)g'(x)$，就是乘法律（17:07–18:32）。

---

## 4. Backpropagation 是什麼（p.7）｜影片 18:32–19:57

- **有系統地計算 gradient 的方法**，從 output 開始往前一層一層算。
- 1986 年因為 MLP 而被「重新發明」（reinvented），更早的名稱是 **ordered derivatives**。
- **BP 不是 gradient descent**：BP 只負責算出 gradient；拿 gradient 去更新參數的才是 gradient descent（或其他最佳化方法）。

> 老師：「所以他不是Gradient Decent 他並不是Gradient Decent 他只是一個系統化的方法來計算Gradient」（19:34）

---

## 5. 兩層的例子（p.8）｜影片 19:57–23:20

![p.8 兩層 adaptive network](img/bp/p08.png)

$$u=x+e^{\alpha y},\qquad v=\ln(\beta x+y),\qquad o=\frac{u^2+v^3}{\gamma}$$

α 只影響 u，β 只影響 v，所以各只有一條路徑：

$$\frac{\partial o}{\partial\alpha}=\frac{\partial u}{\partial\alpha}\frac{\partial o}{\partial u}=y\,e^{\alpha y}\cdot\frac{2u}{\gamma}$$

$$\frac{\partial o}{\partial\beta}=\frac{\partial v}{\partial\beta}\frac{\partial o}{\partial v}=\frac{x}{\beta x+y}\cdot\frac{3v^2}{\gamma}$$

📝 γ 直接出現在 output 節點： $\dfrac{\partial o}{\partial\gamma}=-\dfrac{u^2+v^3}{\gamma^2}$

---

## 6. 三層的例子：為什麼要「往回傳」（p.9）｜影片 23:20–30:10

![p.9 三層 adaptive network](img/bp/p09.png)

$$p=x+e^{\alpha y},\quad q=\ln(\beta x+y),\quad u=\frac{p^2+q^3}{\gamma},\quad v=pq,\quad o=u\ln v+v\ln u$$

α 先影響 p，再經過 u 和 v **兩條路徑**影響 o：

$$\frac{\partial o}{\partial\alpha}=\frac{\partial p}{\partial\alpha}\left(\frac{\partial u}{\partial p}\frac{\partial o}{\partial u}+\frac{\partial v}{\partial p}\frac{\partial o}{\partial v}\right)$$

**計算順序由後往前**（27:20–27:42）：

1. 第 3 層的 input： $\dfrac{\partial o}{\partial u}=\ln v+\dfrac vu,\quad \dfrac{\partial o}{\partial v}=\dfrac uv+\ln u$
2. 第 2 層的 input： $\dfrac{\partial o}{\partial p}=\dfrac{2p}{\gamma}\dfrac{\partial o}{\partial u}+q\dfrac{\partial o}{\partial v}$；📝 $\dfrac{\partial o}{\partial q}=\dfrac{3q^2}{\gamma}\dfrac{\partial o}{\partial u}+p\dfrac{\partial o}{\partial v}$
3. 參數： $\dfrac{\partial o}{\partial\alpha}=y\,e^{\alpha y}\dfrac{\partial o}{\partial p}$；📝 $\dfrac{\partial o}{\partial\beta}=\dfrac{x}{\beta x+y}\dfrac{\partial o}{\partial q}$；📝 $\dfrac{\partial o}{\partial\gamma}=-\dfrac u\gamma\dfrac{\partial o}{\partial u}$

📝 **數值例**（ $x=y=1,\ \alpha=0,\ \beta=\gamma=1$，已用數值微分驗證）：

| 步驟 | 結果 |
|---|---|
| Forward | $p=2,\ q=0.6931,\ u=4.3330,\ v=1.3863,\ o=3.4480$ |
| 第 3 層 | $\partial o/\partial u=0.6466,\ \partial o/\partial v=4.5919$ |
| 第 2 層 | $\partial o/\partial p=5.7691,\ \partial o/\partial q=10.1157$ |
| 參數 | $\partial o/\partial\alpha=5.7691,\ \partial o/\partial\beta=5.0579,\ \partial o/\partial\gamma=-2.8016$ |

---

## 7. BP 的通式（p.10）｜影片 30:10–33:44

![p.10 BP 通式](img/bp/p10.png)

節點 x 的 output 接到下一層的 $y_1,y_2,y_3$：

$$\underbrace{\frac{\partial o}{\partial x}}_{\text{current layer}}=\sum_i\underbrace{\frac{\partial o}{\partial y_i}}_{\text{next layer}}\frac{\partial y_i}{\partial x},\qquad \frac{\partial o}{\partial\alpha}=\frac{\partial o}{\partial x}\frac{\partial x}{\partial\alpha}$$

**一句話：** 用下一層的微分算這一層的微分，一路往前推；有了每個節點 output 的微分，再乘一次連鎖律就得到參數的微分。

---

## 8. Activation function 的微分（p.11）🔴🔇｜影片只在 35:29 帶到

![p.11 Chain rule in activation functions](img/bp/p11.png)

**結論（要背）：**

$$y=\sigma(x)=\frac1{1+e^{-x}}\Rightarrow y'=y(1-y)\qquad\qquad y=\tanh\frac x2=\frac{1-e^{-x}}{1+e^{-x}}\Rightarrow y'=\frac{(1+y)(1-y)}2$$

工具是**除法律**： $\left(\dfrac fg\right)'=\dfrac{g f'-f g'}{g^2}$

📝 **Sigmoid 完整推導：** $f=1,\ g=1+e^{-x},\ g'=-e^{-x}$

$$y'=\frac{0-(-e^{-x})}{(1+e^{-x})^2}=\frac{1}{1+e^{-x}}\cdot\frac{e^{-x}}{1+e^{-x}}$$

因為 $1-y=\dfrac{(1+e^{-x})-1}{1+e^{-x}}=\dfrac{e^{-x}}{1+e^{-x}}$，所以 $y'=y(1-y)$。

📝 **tanh(x/2) 完整推導：** $f=1-e^{-x},\ f'=e^{-x};\ g=1+e^{-x},\ g'=-e^{-x}$

$$y'=\frac{(1+e^{-x})e^{-x}+(1-e^{-x})e^{-x}}{(1+e^{-x})^2}=\frac{2e^{-x}}{(1+e^{-x})^2}$$

又 $1+y=\dfrac{2}{1+e^{-x}},\ 1-y=\dfrac{2e^{-x}}{1+e^{-x}}$，相乘得 $\dfrac{4e^{-x}}{(1+e^{-x})^2}$，剛好是 $y'$ 的兩倍，所以 $y'=\dfrac{(1+y)(1-y)}2$。

📝 **為什麼要用 y 表示？** Forward 時 y 已經算好了，BP 時直接拿來乘，不用再算一次指數。

📝 **注意：** 是 $\tanh(x/2)$ 才有分母 2；標準的 $\tanh x$ 是 $y'=1-y^2$。

---

## 9. 兩層 MLP（p.12）｜影片 33:44–37:01

![p.12 兩層 MLP 的 BP](img/bp/p12.png)

$$y_1=\sigma(\alpha_{11}x_1+\alpha_{12}x_2+\alpha_1),\quad y_2=\sigma(\alpha_{21}x_1+\alpha_{22}x_2+\alpha_2),\quad o=\sigma(\beta_{11}y_1+\beta_{12}y_2+\beta_1)$$

$$\frac{\partial o}{\partial\alpha_{11}}=\frac{\partial y_1}{\partial\alpha_{11}}\frac{\partial o}{\partial y_1}=\underbrace{y_1(1-y_1)\,x_1}_{\partial y_1/\partial\alpha_{11}}\cdot\underbrace{o(1-o)\,\beta_{11}}_{\partial o/\partial y_1}$$

📝 **正負號更正：** 老師推導時口頭說成「-x1」和「負的 β」（35:49–36:35）。正確的兩項**都是正的** $+x_1$ 和 $+\beta_{11}$；兩個負號相乘會抵銷，所以乘積剛好對，但單獨寫任何一項時不能加負號。

📝 **所有參數的微分：** 令 $\delta=o(1-o)$

| 參數 | 微分 |
|---|---|
| $\beta_{11},\ \beta_{12},\ \beta_1$ | $\delta y_1,\ \delta y_2,\ \delta$ |
| $\alpha_{11},\ \alpha_{12},\ \alpha_1$ | $\delta\beta_{11}y_1(1-y_1)\times(x_1,\ x_2,\ 1)$ |
| $\alpha_{21},\ \alpha_{22},\ \alpha_2$ | $\delta\beta_{12}y_2(1-y_2)\times(x_1,\ x_2,\ 1)$ |

📝 **數值例**（已用數值微分驗證）： $x=(1,2)$， $(\alpha_{11},\alpha_{12},\alpha_1)=(1,-1,1)$， $(\alpha_{21},\alpha_{22},\alpha_2)=(0.5,0.5,-1.5)$， $(\beta_{11},\beta_{12},\beta_1)=(2,-1,-0.5)$

- Forward：三個節點的加權和都是 0，所以 $y_1=y_2=o=0.5$， $\delta=0.25$
- 對 $\beta_{11},\beta_{12},\beta_1$： $0.125,\ 0.125,\ 0.25$
- 對 $\alpha_{11},\alpha_{12},\alpha_1$： $0.25\times2\times0.25=0.125$，再乘 $(1,2,1)$ 得 $0.125,\ 0.25,\ 0.125$
- 對 $\alpha_{21},\alpha_{22},\alpha_2$： $0.25\times(-1)\times0.25=-0.0625$，得 $-0.0625,\ -0.125,\ -0.0625$

---

## 10. 三層 MLP（p.13）｜影片 37:01–40:18

![p.13 三層 MLP 的 BP](img/bp/p13.png)

$y_1$ 會經過 $z_1$ 和 $z_2$ 兩條路徑影響 o：

$$\frac{\partial o}{\partial y_1}=\frac{\partial z_1}{\partial y_1}\frac{\partial o}{\partial z_1}+\frac{\partial z_2}{\partial y_1}\frac{\partial o}{\partial z_2}$$

📝 展開（ $\beta_{ij}$： $y_j\to z_i$； $\gamma_{1i}$： $z_i\to o$）：

$$\frac{\partial o}{\partial y_1}=z_1(1-z_1)\beta_{11}\cdot o(1-o)\gamma_{11}+z_2(1-z_2)\beta_{21}\cdot o(1-o)\gamma_{12}$$

再乘 $\partial y_1/\partial\alpha_{11}=y_1(1-y_1)x_1$ 就是 $\partial o/\partial\alpha_{11}$。

---

## 11. Gradient vanishing（p.14）🔇｜改看 MLP 影片 46:10–51:36

![p.14 Gradient vanishing](img/bp/p14.png)

$x_{i+1}=\sigma(\alpha_{i+1}x_i+\beta_{i+1})$ 一路串下去：

1. 算幾不等式： $\sqrt{y(1-y)}\le\dfrac{y+(1-y)}2=\dfrac12$，所以 sigmoid 的 $y'=y(1-y)\le\dfrac14$
2. $\dfrac{\partial x_4}{\partial x_1}=x_2(1-x_2)\alpha_2\cdot x_3(1-x_3)\alpha_3\cdot x_4(1-x_4)\alpha_4\le\dfrac{1}{4^3}\alpha_2\alpha_3\alpha_4$
3. 串 n 層就有 $1/4^n$：越靠近 input 的層，gradient 越小，幾乎學不動。

📝 第 2 步的不等式在 α 都是正數時成立；一般情況兩邊取絕對值。

**解法：** 各層用不同的 learning rate（越靠近 input 越大）、加 skip connections。

更完整的說明見 [MLP 筆記](<MLP (multilayer perceptrons) and DNN (deep neural networks).md>)。

---

## 12. Exercises（p.15）｜影片 40:18–41:05

![p.15 Exercises](img/bp/p15.png)

📝 **第一題解答（投影片沒有答案）：把 y' 用 y 表示**

| | y | y'（用 x） | y'（用 y） |
|---|---|---|---|
| a | $\frac1{1+e^{-x}}$ | $\frac{e^{-x}}{(1+e^{-x})^2}$ | $y(1-y)$ |
| b | $\frac{1-e^{-x}}{1+e^{-x}}$ | $\frac{2e^{-x}}{(1+e^{-x})^2}$ | $\frac{1-y^2}2$ |
| c | $\ln(1+e^x)$ | $\frac{e^x}{1+e^x}$ | $1-e^{-y}$ |
| d | $\frac{x}{1+\lvert x\rvert}$ | $\frac1{(1+\lvert x\rvert)^2}$ | $(1-\lvert y\rvert)^2$ |

- **c：** $e^y=1+e^x$，所以 $e^x=e^y-1$， $y'=\dfrac{e^y-1}{e^y}=1-e^{-y}$。
- **d：** $\lvert y\rvert=\dfrac{\lvert x\rvert}{1+\lvert x\rvert}$，所以 $1-\lvert y\rvert=\dfrac1{1+\lvert x\rvert}$，平方就是 $y'$。

📝 **第二題解答：由 sigmoid 推 tanh(x/2)**

1. $\tanh\dfrac x2=\dfrac{1-e^{-x}}{1+e^{-x}}=\dfrac{2-(1+e^{-x})}{1+e^{-x}}=2\sigma(x)-1$
2. 令 $t=2\sigma-1$，則 $t'=2\sigma'=2\sigma(1-\sigma)$
3. 代回 $\sigma=\dfrac{1+t}2$： $t'=2\cdot\dfrac{1+t}2\cdot\dfrac{1-t}2=\dfrac{(1+t)(1-t)}2$，和 p.11 一致。
