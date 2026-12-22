# Matrix Formulas（矩陣基本公式）筆記

> 來源：`Basic Matrix Formulas.ppt`（共 11 頁）＋ `Basic Matrix Formulas.srt`（影片約 30:03）
> 講者：張智星教授｜0916 週的 pre-class reading（課前預習影片）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🎤 | 老師在影片中親口說會考 |
| ⚪ | 老師說不考 |
| 📝 | Claude 補充的推導、算例或更正，不是投影片原文 |

> ⚠️ 課前預習影片是**往年的上課錄影**。影片裡的「今天 Quiz 一定會考」指的是當年的隨堂 Quiz。
> 今年的考試範圍以上課時老師的說法為準；這個資料夾裡沒有今年上課的錄影，所以這裡只能依投影片標籤和影片內容排優先順序。
> 老師的出題原則：「只要是數學都是容易考的東西，如果是那些觀念題反而不容易考。」（11/11 上課）

---

## 🔴 考點總覽

★★★ = 有 Quiz 標籤，而且老師親口說會考；★★ = 只有 Quiz 標籤；★ = 沒有標籤，但是後面考點的基礎；⚪ = 老師說不考。

| 優先 | 投影片 | 要會什麼 | 老師原話（影片時間） |
|---|---|---|---|
| ★★★ | p.10 🔴🎤 | 六個常用梯度公式，尤其 $\nabla(\mathbf{x}^T A\mathbf{x}+\mathbf{b}^T\mathbf{x}+c)=2A\mathbf{x}+\mathbf{b}$ | 「今天我們 Quiz 要考的，就會從這裡出來，今天一定會考」（25:21–25:26）；「這就是今天最重要的事情，各位 quiz 這一頁」（29:04–29:08） |
| ★★★ | p.5 🔴🎤 | 梯度的定義； $\nabla(\mathbf{c}^T\mathbf{x})=\mathbf{c}$ | 「這就是我們 quiz 開始，從這裡開始囉。一方面考梯度的定義，給你一個 f(x) 求它的梯度，再給你一些簡單的函數，請問它的梯度是多少」（14:07–14:20） |
| ★★ | p.6–8 🔴 | 給一個二次式，寫出對稱矩陣 $A$（例： $x^2+6xy+9y^2$） | 「給你任何一個二次式，你會不會把 A 寫出來」（19:14–19:18） |
| ★★ | p.9 🔴 | $\nabla(\mathbf{x}^TA\mathbf{x})=2A\mathbf{x}$（對稱）或 $(A+A^T)\mathbf{x}$（不對稱） | 「如果你忘記了……你想一想這不是 AX 平方嗎，答案就是 2AX」（24:21–24:26） |
| ⚪ | p.6 上半 | 二次式的雙重 Σ 展開式 | 「這個複雜各位不用去管它，我們 quiz 不會考這種東西，我們 quiz 要考觀念為主」（16:12–16:15） |
| ★ | p.2–4 | 轉置／反矩陣的順序對調、block form 運算、 $A\mathbf{x}$ 是行向量的線性組合 | 沒有 Quiz 標籤；老師說 $A\mathbf{x}$ 是行向量的線性組合「這是最重要的概念」（09:07–09:11） |

**一句話記住整份投影片：** 把向量公式「降回純量」來猜答案。 $\mathbf{c}^T\mathbf{x}\leftrightarrow cx$、 $\mathbf{x}^TA\mathbf{x}\leftrightarrow ax^2$，微分就是 $c$ 和 $2ax$（29:10–29:21）。

---

## 1. 轉置與反矩陣（p.2）｜影片 00:51–04:39

![p.2 Transpose and Inverse](img/matrix/p02.png)

| 公式 | 重點 |
|---|---|
| $(AB)^T=B^TA^T$、 $(ABC)^T=C^TB^TA^T$ | 把 T 放進括號，順序要顛倒 |
| $\mathbf{a}^T\mathbf{b}=\mathbf{b}^T\mathbf{a}$ | 兩邊都是純量，純量轉置等於自己 |
| $\lVert\mathbf{x}\rVert^2=\mathbf{x}^T\mathbf{x}$ | 每個元素的平方和 |
| $(AB)^{-1}=B^{-1}A^{-1}$、 $(ABC)^{-1}=C^{-1}B^{-1}A^{-1}$ | 前提： $A,B,C$ 都是**可逆的方陣** |

- **符號慣例：** 粗體小寫是向量，大寫是矩陣；**沒特別說明的向量都是行向量**（02:01–02:19）。
- **反矩陣公式的前提**（04:10–04:39）：若 $A$ 是 $n\times m$、 $B$ 是 $m\times n$， $AB$ 是方陣也可能可逆，但 $B^{-1}$ 根本不存在，公式就不能用。

📝 **$\mathbf{a}^T\mathbf{b}=\mathbf{b}^T\mathbf{a}$ 的一行證明：** $\mathbf{a}^T\mathbf{b}$ 是 $1\times1$，所以 $\mathbf{a}^T\mathbf{b}=(\mathbf{a}^T\mathbf{b})^T=\mathbf{b}^T(\mathbf{a}^T)^T=\mathbf{b}^T\mathbf{a}$。

## 2. Block form（p.3–4）｜影片 04:45–09:45

![p.3 Block Form (1/2)](img/matrix/p03.png)

- 矩陣可以**任意**切成小塊（block），每塊可能是一個數、向量或矩陣。
- 兩種最常用的切法：
  - 切成**行向量**： $A=[\mathbf{a}_1\ \cdots\ \mathbf{a}_n]$。
  - 切成**列向量**：每列寫成 $\mathbf{b}_i^T$，加 T 是因為向量預設是直的，橫的要轉置（05:55–06:07）。

![p.4 Block Form (2/2)](img/matrix/p04.png)

**運算規則：把每個 block 當成一個元素，照一般矩陣規則算。**

- **轉置：** 大矩陣先轉置（ $A_{12}$ 和 $A_{21}$ 換位置），裡面每個 block 也要再轉置：

$$A^T=\begin{bmatrix}A_{11}^T & A_{21}^T\\ A_{12}^T & A_{22}^T\end{bmatrix}$$

- **相乘：** $AB$ 的左上角 $=A_{11}B_{11}+A_{12}B_{21}$，其他位置同理。前提是切法要讓每一組 block 都能相乘（08:13–08:28）。
- **$A\mathbf{x}$ 是行向量的線性組合**（09:03–09:11，老師說「這是最重要的概念」）：

$$A\mathbf{x}=[\mathbf{a}_1\ \mathbf{a}_2\ \mathbf{a}_3]\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=x_1\mathbf{a}_1+x_2\mathbf{a}_2+x_3\mathbf{a}_3$$

📝 **算例**（已用 Python 驗算）： $A=\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix}$、 $\mathbf{x}=[1,2,-1]^T$

$$A\mathbf{x}=1\begin{bmatrix}1\\4\\7\end{bmatrix}+2\begin{bmatrix}2\\5\\8\end{bmatrix}-1\begin{bmatrix}3\\6\\9\end{bmatrix}=\begin{bmatrix}2\\8\\14\end{bmatrix}$$

## 3. 梯度（p.5）🔴🎤｜影片 09:48–14:32

![p.5 Gradient of a Function](img/matrix/p05.png)

> 老師：「這就是我們 quiz 開始，從這裡開始囉。一方面考梯度的定義，給你一個 f(x) 求它的梯度，再給你一些簡單的函數，請問它的梯度是多少。」（14:07–14:20）

**定義：** $f(\mathbf{x})$ 是 $n$ 個變數的純量函數，梯度是對每個變數分別偏微分排成的**行向量**：

$$\nabla f(\mathbf{x})=\begin{bmatrix}\partial f/\partial x_1\\ \vdots\\ \partial f/\partial x_n\end{bmatrix},\qquad \mathbf{x}=\begin{bmatrix}x_1\\ \vdots\\ x_n\end{bmatrix}$$

- **幾何意義**（10:50–11:33）：對 $x$ 偏微分，就是固定 $y$ 時在 $x$ 方向的斜率；對 $y$ 偏微分同理。
- **為什麼重要**（11:41–11:51）：DNN 的最佳化完全靠梯度。

**例子：** $f(\mathbf{x})=\mathbf{c}^T\mathbf{x}=\mathbf{x}^T\mathbf{c}=c_1x_1+\cdots+c_nx_n$

$$\frac{\partial f}{\partial x_i}=c_i\quad\Rightarrow\quad\nabla f(\mathbf{x})=\mathbf{c}$$

對照純量： $y=cx\Rightarrow y'=c$。矩陣裡不能直接寫 $\mathbf{c}\mathbf{x}$，一定要寫成 $\mathbf{c}^T\mathbf{x}$ 或 $\mathbf{x}^T\mathbf{c}$ 才能乘。

## 4. 二次式與對稱矩陣（p.6–8）🔴｜影片 14:44–22:32

![p.6 Quadratic Form (1)](img/matrix/p06.png)

**二次式（quadratic form）：** $\mathbf{x}^TA\mathbf{x}$

- **先確認維度**（15:14–15:49）： $(1\times n)(n\times n)(n\times1)=1\times1$，所以結果是**純量**。
- 展開式 $\sum_i a_{ii}x_i^2+\sum_i\sum_{j\ne i}a_{ij}x_ix_j$：⚪ 老師說「quiz 不會考這種東西」（16:14）。
- **$A$ 可以假設是對稱的**，因為

$$\mathbf{x}^TA\mathbf{x}=\mathbf{x}^T\frac{A+A^T}{2}\mathbf{x}$$

📝 **證明：** $\mathbf{x}^TA^T\mathbf{x}$ 是純量，所以 $\mathbf{x}^TA^T\mathbf{x}=(\mathbf{x}^TA^T\mathbf{x})^T=\mathbf{x}^TA\mathbf{x}$。兩者平均還是 $\mathbf{x}^TA\mathbf{x}$。另外 $\left(\frac{A+A^T}{2}\right)^T=\frac{A^T+A}{2}$，所以它確實對稱。

![p.7 Quadratic Form (2)](img/matrix/p07.png)

**兩個變數**， $\mathbf{x}=[x,y]^T$：

$$\mathbf{x}^TA\mathbf{x}=a_{11}x^2+(a_{12}+a_{21})xy+a_{22}y^2$$

- 平方項的係數在**主對角線**。
- $xy$ 的係數是 $a_{12}+a_{21}$。只要和相同，二次式就相同，所以 $A$ 不唯一。
- 要求 $A$ 對稱時，就把交叉項係數**平分**到兩個位置，這樣 $A$ 就唯一了。

**老師的例子**（19:19–19:51）： $x^2+6xy+9y^2$

$$A=\begin{bmatrix}1&3\\3&9\end{bmatrix}\ \text{（對稱，唯一）}$$

📝 不要求對稱時， $\begin{bmatrix}1&0\\6&9\end{bmatrix}$、 $\begin{bmatrix}1&5\\1&9\end{bmatrix}$ 也都會展開成同一個二次式（已用 Python 驗算）。

![p.8 Quadratic Form (3)](img/matrix/p08.png)

**三個變數**， $\mathbf{x}=[x,y,z]^T$，用暴力法乘開：

$$a_{11}x^2+a_{22}y^2+a_{33}z^2+(a_{12}+a_{21})xy+(a_{13}+a_{31})xz+(a_{23}+a_{32})yz$$

**作答步驟（二次式 → 對稱 $A$）：**

1. 平方項係數放主對角線： $x^2\to a_{11}$、 $y^2\to a_{22}$、 $z^2\to a_{33}$。
2. 交叉項係數除以 2，對稱地放兩邊： $xy\to a_{12}=a_{21}$、 $xz\to a_{13}=a_{31}$、 $yz\to a_{23}=a_{32}$。

📝 **練習**（已用 Python 驗算）： $x^2+2y^2+3z^2+4xy-2xz+6yz$

$$A=\begin{bmatrix}1&2&-1\\2&2&3\\-1&3&3\end{bmatrix}$$

## 5. 二次式的梯度（p.9）🔴｜影片 22:38–25:13

![p.9 Gradient of a Quadratic Form](img/matrix/p09.png)

$$\nabla(\mathbf{x}^TA\mathbf{x})=\begin{cases}2A\mathbf{x}, & A\text{ 對稱}\\(A+A^T)\mathbf{x}, & \text{其他情況}\end{cases}$$

- **為什麼要學：** 很多問題的目標函數是二次式，微分後令它等於 0 就能解出答案（22:44–22:53）。
- **記法：** 純量 $y=ax^2\Rightarrow y'=2ax$，向量版就是 $2A\mathbf{x}$（23:19–23:34）。
- **不對稱時：** 把 $A$ 換成 $\frac{A+A^T}{2}$，再套 $2A\mathbf{x}$，就得到 $(A+A^T)\mathbf{x}$（23:55–24:14）。
- 投影片下半是三個變數的完整推導：對 $x,y,z$ 分別微分，整理成 $(A+A^T)\mathbf{x}$。老師說「看一下瞭解就可以」（24:51–24:54）。

📝 **用練習題驗證**：上一節的 $A$ 代入， $2A\mathbf{x}=[2x+4y-2z,\ 4x+4y+6z,\ -2x+6y+6z]^T$，和直接對 $x^2+2y^2+3z^2+4xy-2xz+6yz$ 逐項偏微分的結果相同（已用 Python 驗算）。

## 6. 常用梯度公式（p.10）🔴🎤｜影片 25:17–29:21

![p.10 Common Formulas](img/matrix/p10.png)

> 老師：「今天我們 Quiz 要考的，就會從這裡出來，今天一定會考。」（25:21–25:26）
> 老師：「這就是今天最重要的事情。各位 quiz 這一頁，如果你真的忘了，就是再回到它的純量的形式來進行微分。」（29:04–29:14）

前提： $A$ 對稱，全部都對 $\mathbf{x}$ 微分；沒寫的 $A,\mathbf{b},\mathbf{c}$ 都當常數（26:59–27:04）。

| 公式 | 結果 | 對應的純量版本 | 怎麼想 |
|---|---|---|---|
| $\nabla(\mathbf{x}^T\mathbf{c})=\nabla(\mathbf{c}^T\mathbf{x})$ | $\mathbf{c}$ | $(cx)'=c$ | 梯度是行向量，所以答案是 $\mathbf{c}$，不是 $\mathbf{c}^T$（25:50–26:01） |
| $\nabla(\mathbf{x}^T\mathbf{x})$ | $2\mathbf{x}$ | $(x^2)'=2x$ | 就是 $A=I$ 的二次式 |
| $\nabla(\mathbf{x}^TA\mathbf{c})$ | $A\mathbf{c}$ | — | $A\mathbf{c}$ 是常數向量，等於第一式的 $\mathbf{x}^T(A\mathbf{c})$（26:19–26:57） |
| $\nabla(\mathbf{c}^TA\mathbf{x})$ | $A^T\mathbf{c}$ | — | $\mathbf{c}^TA=(A^T\mathbf{c})^T$，等於第一式的 $(A^T\mathbf{c})^T\mathbf{x}$（27:14–27:41） |
| $\nabla(\mathbf{x}^TA\mathbf{x})$ | $2A\mathbf{x}$ | $(ax^2)'=2ax$ | 見第 5 節 |
| $\nabla(\mathbf{x}^TA\mathbf{x}+\mathbf{b}^T\mathbf{x}+c)$ | $2A\mathbf{x}+\mathbf{b}$ | $(ax^2+bx+c)'=2ax+b$ | 逐項取梯度再相加，常數微分為 0（28:12–28:34） |

📝 **兩個小提醒：**
- 26:15 老師說 $\mathbf{x}^T\mathbf{x}$ 微分是「2AX」，是口誤。投影片寫的 $2\mathbf{x}$ 才對。
- 最後一式的 $c$ 在投影片上是粗體，但 $\mathbf{x}^TA\mathbf{x}$ 和 $\mathbf{b}^T\mathbf{x}$ 都是純量，所以 $c$ 也必須是**純量常數**。老師說的也是「C 常數微分得到 0」（28:31）。
- 因為 $A$ 對稱，第四式的 $A^T\mathbf{c}$ 也等於 $A\mathbf{c}$；不對稱時要寫 $A^T\mathbf{c}$。

📝 **綜合算例**（已用 Python 驗算）： $f(x,y)=2x^2+4xy-y^2+3x-5y+7$，求梯度和梯度為 0 的點。

1. 寫成矩陣形式： $A=\begin{bmatrix}2&2\\2&-1\end{bmatrix}$（ $4xy$ 平分成 2 和 2）、 $\mathbf{b}=\begin{bmatrix}3\\-5\end{bmatrix}$、 $c=7$。
2. 套公式：

$$\nabla f=2A\mathbf{x}+\mathbf{b}=\begin{bmatrix}4x+4y+3\\4x-2y-5\end{bmatrix}$$

   和逐項偏微分的結果相同。
3. 令梯度為 0： $2A\mathbf{x}=-\mathbf{b}\Rightarrow\mathbf{x}=-(2A)^{-1}\mathbf{b}=\left[\tfrac{7}{12},\ -\tfrac{4}{3}\right]^T$。

## 7. 參考資料（p.11）｜影片 29:27–30:03

- 這份只是「冰山一角」，更多公式可查 **The Matrix Cookbook**（投影片上有連結）。
