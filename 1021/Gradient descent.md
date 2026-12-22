# Gradient Descent（梯度下降法）筆記

> 來源：`Gradient descent.pptx`（共 18 頁）＋ `Gradient descent.srt`（影片約 1:01:51）
> 講者：張智星（J.-S. Roger Jang）教授｜10/21 週次課前預習影片（Derivative-based Optimization）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」／「Quiz inside!」或紅字 Quiz 框 |
| 🎤 | 老師在影片中親口說會考、常考或口頭出 Quiz |
| 📝 | 補充的推導、算例、作答範本或更正，不是投影片原文 |

> ⚠️ **錄影年份與考試範圍說明**：本影片為**課前預習影片（往年上課錄影）**，投影片日期欄位原值為 `2025/9/25`。老師在影片中多次提到「quiz 可能會出」（03:52、27:33、32:41）及「可能我們的期中考會考的題目」（54:45–54:47），皆指該次錄影當學期的安排。`1021` 資料夾中皆為課前預習錄影，無本學期課堂實況可供確認實際考試範圍，實際考程請以本學期課堂公告為準；惟依張老師「只要是數學都是容易考的東西」之出題慣例，本單元所有計算與推導考點皆建議熟練準備。

---

## 🔴 考點總覽

★★★ = 投影片有 Quiz 標記且老師親口說會考／常考；★★ = 只有 Quiz 標記，或老師口頭說可能會考／出 Quiz；★ = 無標記，但為其他考點的關鍵基礎。

| 優先 | 投影片 | 要會什麼 | 老師原話（影片時間） |
|---|---|---|---|
| ★★★ | p.2 🔴🎤 | 寫出多變數函數梯度定義 $\nabla f(\mathbf{x})$（行向量）與偏微分計算；點開投影片第二支 YouTube 動畫看裡面的小題目 | 「它裡面有一個出一個小題目，就是我們 quiz 可能會出的題目，所以你這通影片務必點進去看一下」（03:49–03:57） |
| ★★★ | p.3 🔴🎤 | 背熟並計算方向導數 $\nabla_{\vec{u}} f = \nabla f \cdot \vec{u}$（切記 $\lVert\vec{u}\rVert = 1$）；說明斜率最大（同方向）、最小（反方向）與為 $0$（垂直）的條件 | 「所以這個公式很簡單，各位要把它記起來，因為這個公式……quiz 會碰到」（07:58–08:00，逐字稿誤辨識為「規則會噴到」） |
| ★★★ | p.5 🔴🎤 | 寫出 Vanilla GD 更新公式 $\mathbf{x}_{\text{next}} = \mathbf{x}_{\text{now}} - \eta\nabla f(\mathbf{x}_{\text{now}})$、解釋學習率 $\eta$，並區分 Normalized GD 與 Momentum GD | 「這個公式各位要記得，因為你只要有這個概念，就可以做很多事情，我們 quiz 可能也會出現這樣的題目」（27:27–27:35） |
| ★★★ | p.13 🔴🎤 | 條列並解釋 GD 的 3 大特性（不保證全域最佳解、允許有限個不可微分點、依賴起始點與步長）與 4 種常見變形（自適應步長、梯度正規化、動量項、線最小化） | 「這些特性就是我們考試最喜歡考這種東西」（45:31–45:35） |
| ★★★ | p.17 🔴🎤 | ① 說明為何 $f(x)=\lvert x\rvert$ 可用 GD；② 將 $y=\frac{1}{1+e^{-x}}$、 $y=\frac{1-e^{-x}}{1+e^{-x}}$ 之 $y'$ 以 $y$ 表示（ $y(1-y)$ 與 $\frac{1}{2}(1-y^2)$）並解釋 $y=e^{ax}$ 為何可用 $y$ 表示；③ 指出 1D 曲線各駐點（含水平反曲點）的吸引盆 | 「好，我們的 exercise，這就是可能我們的期中考會考的題目」（54:43–54:47）；「再過來看這一題，也常考」（56:03–56:05） |
| ★★ | p.6 🎤 | 對 $f(x)=x^2$ 推出 $x_{\text{next}}=(1-2\eta)x_{\text{now}}$，求收斂至 $0$ 的學習率範圍（ $0 < \eta < 1$）並分析各區間收斂／震盪行為 | 「所以一個很有趣的 quiz 就是：請問在這個 case 裡面， $\eta$ 要介於哪兩個數中間，它才會收斂到 0？」（32:39–32:47） |
| ★★ | p.18 🎤 | 計算 $f(x,y)=\sin(x)e^y$ 在 $(\pi, 0)$ 的梯度 $(-1, 0)$，以及沿 $(3, 4)$ 方向（先正規化！）的方向導數 $-0.6$ | 承接 p.17 期中練習題：「好，現在這個題目各位可以自己去解看看……各位可以稍微算一下就得到結果」（1:01:07–1:01:45） |
| ★ | p.4 | 用多變數鏈鎖律推導方向導數 $\nabla_{\vec{u}} f = \nabla f \cdot \vec{u}$，並用內積與一階泰勒展開證明負梯度是最陡下降方向 | 「它到底為什麼會……directional derivative 為什麼會等於它的 gradient 跟它的方向向量的內積……我們在下一頁我們來講這件事情」（08:44–09:09） |
| ★ | p.7、p.9、p.11、p.12 | 理解 1D／2D 吸引盆與局部／全域極值；證明**為何梯度垂直於等高線**（p.9 提問）；說明 Rosenbrock 香蕉函數為何會走之字形而需要動量項（p.12） | 「它理想上走的路徑永遠會跟等高線垂直」（39:21–39:23）；「所以這就是你為什麼要加 momentum term」（45:07） |

---

## 1. 課程開場：導數為基礎的最佳化（p.1）｜影片 00:00–00:56

> 老師：「梯度下降法的意思就是說它會根據一個算出來的梯度一路往下掉……你要算出目標函數的導函數才能做最佳化……gradient descent 等於是說用導函數來進行最佳化的一個最根本最基本的方法。」（00:13–00:52）

- **Derivative-based Optimization（以導數為基礎的最佳化）**：需計算目標函數（objective function）的導函數（梯度）來尋找最小值或最大值。
- 後續課程會再介紹不需要計算導函數的最佳化方法（derivative-free optimization）。

---

## 2. Gradient 梯度（p.2）🔴🎤｜影片 00:56–04:07

![p.2 Gradient](img/gradient_descent/p02.png)

> 老師：「如果沒有特別說明的話，所有的向量都是一個行向量……它（第二支 YouTube 影片）裡面有一個出一個小題目，就是我們 quiz 可能會出的題目，所以你這通影片務必點進去看一下。」（01:22–01:25、03:49–03:57）

### 定義與公式

對多變數函數 $f(\mathbf{x})$，其中輸入向量預設為**行向量（column vector）** $\mathbf{x} = [x_1, x_2, \dots, x_n]^T$，其**梯度（Gradient）**定義為對各輸入變數分別求偏微分所組成的行向量：

$$\nabla f(\mathbf{x}) = \begin{bmatrix} \dfrac{\partial f(\mathbf{x})}{\partial x_1},\; \dfrac{\partial f(\mathbf{x})}{\partial x_2},\; \dots,\; \dfrac{\partial f(\mathbf{x})}{\partial x_n} \end{bmatrix}^T$$

- **幾何意義**：
  - $\frac{\partial f}{\partial x}$：固定 $y$ 不動，計算沿 $x$ 軸方向的斜率。
  - $\frac{\partial f}{\partial y}$：固定 $x$ 不動，計算沿 $y$ 軸方向的斜率。

### 投影片範例

$$f(x, y) = x^2 + y^2 \implies \nabla f(x, y) = \begin{bmatrix} \dfrac{\partial f}{\partial x} \\[6pt] \dfrac{\partial f}{\partial y} \end{bmatrix} = \begin{bmatrix} 2x \\ 2y \end{bmatrix}$$

### 投影片動畫連結（🔴 `Quiz inside!`）

- Gradients and partial derivatives：`https://www.youtube.com/watch?v=GkB4vW16QHI`
- **Directional derivatives and the gradient**（🔴 `Quiz inside!`）：`https://www.youtube.com/watch?v=TNwHXWApyH4`（老師強調務必點進去看裡面的小題目）

---

## 3. Directional Derivatives 方向導數（p.3）🔴🎤｜影片 04:07–09:06

![p.3 Directional Derivatives](img/gradient_descent/p03.png)

> 老師：「所以這個公式很簡單，各位要把它記起來，因為這個公式……quiz 會碰到。」（07:58–08:00，逐字稿誤辨識為「規則會噴到」）

### 核心概念與公式

- 梯度只給出「沿各座標軸（ $x$ 軸、 $y$ 軸）」的變化率；若想求沿**任意方向**的斜率，即為**方向導數（Directional Derivative）**。
- 設 $\vec{u} = [a, b]^T$ 為**單位方向向量**（必須滿足 $\|\vec{u}\| = \sqrt{a^2 + b^2} = 1$），則 $f(x, y)$ 沿 $\vec{u}$ 方向的方向導數為：

$$\nabla_{\vec{u}} f(x, y) = \begin{bmatrix} \dfrac{\partial f(x, y)}{\partial x},\; \dfrac{\partial f(x, y)}{\partial y} \end{bmatrix} \cdot [a,\; b] = \nabla f(x, y) \cdot \vec{u}$$

- 投影片連結（`Clear explanation!`）：How to derive directional derivatives（`https://www.youtube.com/watch?v=NomUbVmmyro`）。

### 📝 投影片敘述精確修正與必考陷阱

1. **極值方向條件（投影片寫法修正）**：
   - 投影片寫：「`For a give function f(x,y), ∇_u f(x,y) achieves its maximum when u = ∇f(x,y).`」（老師口頭說法為「 $u$ 這個方向跟 gradient 方向一樣」，08:29–08:36）。
   - **📝 嚴謹更正**：因為定義要求 $\vec{u}$ 必須是**單位向量**（ $\|\vec{u}\| = 1$），而 $\nabla f(x, y)$ 的長度一般不等於 $1$，所以嚴格來說應寫為「 $\vec{u}$ 與 $\nabla f(x, y)$ **同方向**」，即：
     $$\vec{u} = \frac{\nabla f(x, y)}{\|\nabla f(x, y)\|} \quad (\text{當 } \nabla f(x, y) \neq \mathbf{0})$$
     此時最大方向導數值為 $\|\nabla f(x, y)\|$。若考題要求寫出「上升最快的單位方向向量」，務必記得將梯度**除以長度正規化**！
2. **非單位向量陷阱**：若題目只給方向向量 $\mathbf{v}$（如 p.18 的 $(3, 4)$），計算方向導數前**一定要先正規化** $\vec{u} = \frac{\mathbf{v}}{\|\mathbf{v}\|}$，否則答案會放大 $\|\mathbf{v}\|$ 倍。

---

## 4. 如何推導方向導數與最陡下降方向（p.4）★｜影片 09:06–24:29

> 老師：「（利用鏈鎖律）所以就會等於 $\nabla f \cdot \vec{u}$……跟它同方向它斜率最大、爬得最快；跟它反方向它斜率最小、掉得最快；跟它垂直的時候，它是一個等高線的概念，在這上面它的斜率等於 0。」（19:22–19:32、22:45–23:01）

（本頁投影片為空白板書頁，老師全程手繪推導，故不另附空白圖。）

### 步驟一：用多變數鏈鎖律（Chain Rule）推導方向導數（09:14–20:49）

欲求曲面 $z = f(x, y)$ 在點 $(x_0, y_0)$ 沿單位向量 $\vec{u} = [a, b]^T$（ $\sqrt{a^2+b^2}=1$）的斜率：

1. **參數化直線**：在 $xy$ 平面上，從 $(x_0, y_0)$ 沿 $\vec{u}$ 方向移動距離 $t$ 的點為：
   $$x(t) = x_0 + a t, \qquad y(t) = y_0 + b t$$
   當 $t = 0$ 時即回到 $(x_0, y_0)$。
2. **定義剖面曲線函數**：將這條直線投影到曲面上，得到單變數函數：
   $$g(t) = f\bigl(x(t),\, y(t)\bigr) = f(x_0 + a t,\, y_0 + b t)$$
3. **套用多變數鏈鎖律對 $t$ 微分**：
   $$g'(t) = \frac{\partial f}{\partial x}\frac{dx}{dt} + \frac{\partial f}{\partial y}\frac{dy}{dt} = \frac{\partial f}{\partial x} \cdot a + \frac{\partial f}{\partial y} \cdot b$$
4. **代入 $t = 0$（即 $(x_0, y_0)$ 處）並改寫成內積**：
   $$\nabla_{\vec{u}} f(x_0, y_0) = g'(0) = \left.\frac{\partial f}{\partial x}\right|_{(x_0, y_0)} a + \left.\frac{\partial f}{\partial y}\right|_{(x_0, y_0)} b = \nabla f(x_0, y_0) \cdot \vec{u}$$

### 步驟二：由內積幾何意義決定三個關鍵方向（20:53–24:27）

令 $\theta$ 為 $\nabla f(\mathbf{x})$ 與單位向量 $\vec{u}$ 的夾角，因為 $\|\vec{u}\| = 1$：

$$\nabla_{\vec{u}} f(\mathbf{x}) = \nabla f(\mathbf{x}) \cdot \vec{u} = \|\nabla f(\mathbf{x})\|\,\|\vec{u}\|\cos\theta = \|\nabla f(\mathbf{x})\|\cos\theta$$

| 夾角 $\theta$ | $\cos\theta$ | 方向向量 $\vec{u}$ | 方向導數值 | 幾何意義 |
|---|---|---|---|---|
| $0^\circ$ | $+1$（最大） | $\vec{u} = +\dfrac{\nabla f}{\lVert\nabla f\rVert}$（同方向） | $+\lVert\nabla f\rVert$ | **最陡上升方向**（爬升最快，Gradient Ascent） |
| $180^\circ$ | $-1$（最小） | $\vec{u} = -\dfrac{\nabla f}{\lVert\nabla f\rVert}$（反方向） | $-\lVert\nabla f\rVert$ | **最陡下降方向**（下降最快，Gradient Descent） |
| $90^\circ$ | $0$ | $\vec{u} \perp \nabla f$（垂直） | $0$ | 高度不變 → 沿**等高線切線**方向移動 |

### 📝 補充推導：由一階泰勒展開直接解釋為何負梯度是最陡下降方向

將可微函數 $f(\mathbf{x})$ 在當前點 $\mathbf{x}$ 往小位移 $\Delta\mathbf{x} = \epsilon \vec{u}$（ $\epsilon > 0$ 極小、 $\|\vec{u}\|=1$）做**一階泰勒展開（First-order Taylor expansion）**：

$$f(\mathbf{x} + \epsilon \vec{u}) = f(\mathbf{x}) + \epsilon\, \nabla f(\mathbf{x})^T \vec{u} + O(\epsilon^2) \approx f(\mathbf{x}) + \epsilon\, \|\nabla f(\mathbf{x})\|\cos\theta$$

目標是讓下一步函數值 $f(\mathbf{x} + \epsilon \vec{u})$ 下降最多，等同於最小化一階變化量 $\epsilon \|\nabla f(\mathbf{x})\|\cos\theta$。由 Cauchy–Schwarz 不等式可知 $\cos\theta \ge -1$，當且僅當 $\cos\theta = -1$（即 $\vec{u} = -\frac{\nabla f(\mathbf{x})}{\|\nabla f(\mathbf{x})\|}$）時下降幅度最大，因此取 $\Delta\mathbf{x} = -\eta \nabla f(\mathbf{x})$（ $\eta > 0$ 足夠小）保證在局部可讓函數值嚴格下降。

---

## 5. Gradient Descent 梯度下降法公式與變形（p.5）🔴🎤｜影片 24:29–30:23

![p.5 Gradient Descent (GD)](img/gradient_descent/p05.png)

> 老師：「這個公式各位要記得，因為你只要有這個概念，就可以做很多事情，我們 quiz 可能也會出現這樣的題目……我的經驗是用 normalized gradient descent 會比較穩定一點……但現在很多 neural net 裡面都直接用 Vanilla 的 gradient descent，就是為了求計算要快。」（27:27–27:35、29:05–29:21）

### 核心概念

- **別名**：Gradient Descent（GD）又稱 **Steepest Descent（SD，最速下降法）**。
- **目標**：以迭代（iterative）方式根據局部梯度最小化目標函數 $f(\mathbf{x})$。
  - 若要**最大化** $f(\mathbf{x})$，可改走梯度上升（Gradient Ascent：加號），或等價地最小化 $-f(\mathbf{x})$。
- **為何必須迭代**：在數學空間中只能看到當前點的局部資訊（local information）；每跨出一步，新位置的梯度方向就會改變，故須重複「算梯度 → 走一小步」。

### 三種更新公式比較

| 版本 | 更新公式 | 特性與優缺點 |
|---|---|---|
| **Vanilla GD**（基本款，🔴🎤） | $\Delta\mathbf{x} = -\eta\nabla f(\mathbf{x})$ 或 $\mathbf{x}_{\text{next}} = \mathbf{x}_{\text{now}} - \eta\nabla f(\mathbf{x}_{\text{now}})$ | 計算最快、類神經網路最常用；但實際步幅取決於 $\eta \cdot \lVert\nabla f\rVert$，陡峭處易跨太大步、平緩處走太慢 |
| **Normalized GD**（正規化版本） | $\Delta\mathbf{x} = -\eta \dfrac{\nabla f(\mathbf{x})}{\lVert\nabla f(\mathbf{x})\rVert}$ | 每步在參數空間移動的距離**固定等於 $\eta$**，較穩定不受梯度大小劇烈波動影響；缺點是需多算梯度長度 $\lVert\nabla f\rVert$（且接近極小值時需縮小 $\eta$ 才不會跨過頭） |
| **GD with Momentum**（動量／慣量版本） | $\Delta\mathbf{x} = -\eta\nabla f(\mathbf{x}) + \alpha (\Delta\mathbf{x})_{\text{prev}}$ | 加入前一步更新量 $(\Delta\mathbf{x})_{\text{prev}}$ 的 $\alpha$ 倍作為慣量，抑制方向劇烈擺盪（減少之字形路徑）、加速沿一致方向前進 |

- **名詞說明**：
  - $\eta$：稱為 **step size（步長）** 或 **learning rate（學習率）**，通常取小正數，避免跨過谷底反而爬上對面山坡。
  - **Vanilla**：源自香草冰淇淋（最基本款）。
  - $\alpha$：動量係數（momentum coefficient），通常取 $0 \le \alpha < 1$（實務常見 $0.5 \sim 0.9$）。

### 📝 補充算例：三種 GD 在二維橢圓谷上的迭代比較（Python 驗算）

考慮狹長二次函數 $f(x, y) = x^2 + 10y^2$（全域最小值在 $(0, 0)$， $f(0,0)=0$），梯度為 $\nabla f(x, y) = [2x,\; 20y]^T$，起始點 $\mathbf{x}_0 = (10, 1)$（初始 $f = 110$， $\nabla f(\mathbf{x}_0) = (20, 20)$）：

1. **Vanilla GD**（ $\eta = 0.08$）：
   - $k=1$： $\mathbf{x}_1 = (10, 1) - 0.08(20, 20) = (8.4,\; -0.6)$， $f = 74.16$（注意 $y$ 已越過 $0$ 開始震盪）
   - $k=2$： $\nabla f(\mathbf{x}_1) = (16.8, -12)$， $\mathbf{x}_2 = (8.4, -0.6) - 0.08(16.8, -12) = (7.056,\; 0.36)$， $f = 51.0831$
   - $k=3$： $\mathbf{x}_3 = (5.9270,\; -0.2160)$， $f = 35.5964$
   - $k=4$： $\mathbf{x}_4 = (4.9787,\; 0.1296)$， $f = 24.9556$
2. **Normalized GD**（ $\eta = 2.0$）：
   - $k=0$： $\|\nabla f(\mathbf{x}_0)\| = \sqrt{20^2 + 20^2} = 20\sqrt{2} \approx 28.2843$
   - $k=1$： $\Delta\mathbf{x}_1 = -2.0 \cdot \frac{(20, 20)}{20\sqrt{2}} = (-\sqrt{2}, -\sqrt{2}) \approx (-1.4142, -1.4142)$，移動距離恰為 $\|\Delta\mathbf{x}_1\| = 2.0 = \eta$；得 $\mathbf{x}_1 \approx (8.5858,\; -0.4142)$， $f \approx 75.4315$。
3. **GD with Momentum**（ $\eta = 0.08,\; \alpha = 0.5$，設初始 $(\Delta\mathbf{x})_0 = (0, 0)$）：
   - $k=1$： $\Delta\mathbf{x}_1 = -0.08(20, 20) + 0 = (-1.6,\; -1.6) \implies \mathbf{x}_1 = (8.4,\; -0.6)$， $f = 74.16$
   - $k=2$： $\Delta\mathbf{x}_2 = -0.08(16.8, -12) + 0.5(-1.6, -1.6) = (-2.144,\; +0.16) \implies \mathbf{x}_2 = (6.256,\; -0.44)$， $f = 41.0735$（可見 $x$ 方向因同號疊加而**加速**， $y$ 方向因異號相消而**抑制震盪**！）
   - $k=3$： $\mathbf{x}_3 = (4.1830,\; 0.3440)$， $f = 18.6812$
   - $k=4$： $\mathbf{x}_4 = (2.4773,\; 0.1856)$， $f = 6.4814$（同樣 4 步，目標函數值比 Vanilla GD 的 $24.96$ 小將近 4 倍！）

---

## 6. 單變數函數範例與步長收斂條件（p.6）🎤｜影片 30:23–33:11

![p.6 Example of Single-Input Functions](img/gradient_descent/p06.png)

> 老師：「你可以看到這是一個等比級數，公比是 $1-2\eta$……所以一個很有趣的 quiz 就是：請問在這個 case 裡面， $\eta$ 要介於哪兩個數中間，它才會收斂到 0？」（32:05–32:47，註：逐字稿於 32:15 將 $\eta$ 誤辨識為 $\theta$）

### 投影片推導（ $n=1$）

當 $n = 1$ 時，GD 簡化為「決定往左走還是往右走」。以 $f(x) = x^2$ 為例：

- 導數： $\nabla f(x) = f'(x) = 2x$
- 更新式：
  $$x_{\text{next}} = x_{\text{now}} - \eta(2 x_{\text{now}}) = (1 - 2\eta) x_{\text{now}}$$
- 遞迴展開成**等比數列**（公比 $r = 1 - 2\eta$）：
  $$x_k = (1 - 2\eta)^k x_0$$

（註：投影片右圖動畫來自 `http://www.onmyphd.com/?p=gradient.descent`，圖中滑桿以符號 $\lambda$ 表示學習率 $\eta$；當 $x_0 = 1, \eta = 0.2$ 時，公比 $0.6$，迭代點依序為 $1 \to 0.6 \to 0.36 \to 0.216 \to 0.1296 \to \dots$，與圖中藍點完全吻合。）

### 📝 口頭 Quiz 標準作答：收斂區間推導與分類（Python 驗算）

欲使任意 $x_0 \neq 0$ 都滿足 $\lim_{k\to\infty} x_k = \lim_{k\to\infty} (1 - 2\eta)^k x_0 = 0$，充要條件為等比數列公比的絕對值小於 $1$：

$$|1 - 2\eta| < 1 \iff -1 < 1 - 2\eta < 1 \iff -2 < -2\eta < 0 \iff \mathbf{0 < \eta < 1}$$

各區間行為總結（以 $x_0 = 1$ 為例）：

| 步長 $\eta$ 區間 | 公比 $r = 1 - 2\eta$ | $x_0, x_1, x_2, x_3, x_4$ 範例 | 收斂行為 |
|---|---|---|---|
| $\eta \le 0$ | $r \ge 1$ | 停住或遠離 $0$ | 不收斂（走反方向或不動） |
| $0 < \eta < 0.5$ | $0 < r < 1$ | $\eta=0.2$: $1,\; 0.6,\; 0.36,\; 0.216,\; 0.1296$ | **單調遞減收斂**至 $0$ |
| $\eta = 0.5$ | $r = 0$ | $\eta=0.5$: $1,\; 0,\; 0,\; 0,\; 0$ | **一步精準到達**最小值 $0$（最優步長） |
| $0.5 < \eta < 1$ | $-1 < r < 0$ | $\eta=0.8$: $1,\; -0.6,\; 0.36,\; -0.216,\; 0.1296$ | **正負震盪但振幅遞減，仍收斂**至 $0$ |
| $\eta = 1$ | $r = -1$ | $\eta=1.0$: $1,\; -1,\; 1,\; -1,\; 1$ | **等幅震盪**，不收斂 |
| $\eta > 1$ | $r < -1$ | $\eta=1.2$: $1,\; -1.4,\; 1.96,\; -2.744,\; 3.8416$ | **震盪發散（爆掉）** |

- **📝 推廣公式（防變化題）**：若考題改成 $f(x) = a x^2 + b x + c$（ $a > 0$），令最小值 $x^* = -\frac{b}{2a}$，則 $x_{\text{next}} - x^* = (1 - 2a\eta)(x_{\text{now}} - x^*)$，收斂條件為 $0 < \eta < \frac{1}{a} = \frac{2}{f''(x)}$；高維正定二次函數 $f(\mathbf{x}) = \frac{1}{2}\mathbf{x}^T H \mathbf{x}$ 則為 $0 < \eta < \frac{2}{\lambda_{\max}(H)}$（其中 $\lambda_{\max}(H)$ 為 Hessian 矩陣最大特徵值）。

---

## 7. 一維吸引盆與局部／全域極值（p.7）★｜影片 33:11–35:53

![p.7 Basin of Attraction in 1D](img/gradient_descent/p07.png)

> 老師：「每一個函數當它的 gradient 等於 0 的時候，它就會有一個叫 basin of attraction…… $A_1$ 跟 $A_2$ 它有沒有 basin of attraction？也有，但它只有一點……通常最希望找到的是 global minima，但是事與願違，其實通常是找不到。」（33:13–33:25、34:15–34:21、35:27–35:29）

- **Basin of Attraction（吸引盆）**：每個零梯度點或區域（ $\nabla f = 0$，即駐點）所對應的初始點集合——只要球（起始點）放在這個區間內，沿梯度下降滾動最終都會收斂到該點。
- **對照 p.7 右圖**：
  - **Local maxima（局部極大值）**： $A_1, A_2, A_3$；其中最大者 $A_2$ 為 **Global maximum（全域極大值）**。
  - **Local minima（局部極小值）**： $B_1, B_2$；其中最小者 $B_1$ 為 **Global minimum（全域極小值）**。
  - **各點吸引盆**：
    - $B_1$ 的吸引盆：開區間 $(x_{A_1},\; x_{A_2})$。
    - $B_2$ 的吸引盆：開區間 $(x_{A_2},\; x_{A_3})$。
    - $A_1, A_2, A_3$ 的吸引盆：皆只有**單一點** $\{x_{A_i}\}$（因為該點導數為 $0$，剛好放上去會停住不動，但只要稍微擾動就會往兩側滾下，屬不穩定平衡點）。
    - 📝 區間 $[a, x_{A_1})$ 與 $(x_{A_3}, b]$ 的點會分別往左右邊界 $a$、 $b$ 滑出，不會進入 $B_1$ 或 $B_2$。

---

## 8. 雙變數碗狀函數範例（p.8）｜影片 35:53–37:37

> 老師：「等高線就是這樣一圈一圈……規點（梯度）最大的方向是往上走，最小的方向是往下走，等於 0 的方向是沿著切線在走，因為在等高線上面斜率都是等於 0。」（36:51–37:35）

- 函數： $z = f(x, y) = x^2 + y^2$，3D 圖形為向上開口的拋物面（碗狀），在 $xy$ 平面的等高線（contour）為以原點為中心的同心圓 $x^2 + y^2 = c$。
- 在等高線任一點 $(x, y)$：
  - 梯度 $\nabla f = [2x, 2y]^T$ 沿半徑**向外**指（最陡上升）。
  - 負梯度 $-\nabla f = [-2x, -2y]^T$ 沿半徑**指向圓心 $(0, 0)$**（最陡下降，垂直於同心圓）。
  - 沿圓的**切線方向**移動，高度不變，方向導數為 $0$。

---

## 9. “Peaks” 函數、梯度垂直等高線與數值微分（p.9–p.10）★｜影片 37:37–42:09

![p.9 “Peaks” Functions (1/2)](img/gradient_descent/p09.png)

> 老師：「它滾的路徑就是 gradient descent，它理想上走的路徑永遠會跟等高線垂直……這是 gradient descent 第一個問題：它不見得會找到 global minima，就根據起始點的位置，它就會走到一個最近的 local minima……（p.10）算 gradient 其實不太容易……另外一個方式就是回到微積分的定義，numerical gradient。」（39:17–39:25、40:07–40:17、41:01–42:07）

### MATLAB “Peaks” 函數（p.9，37:37–40:41）

$$f(x, y) = 3(1-x)^2 e^{-x^2-(y+1)^2} - 10\left(\frac{x}{5} - x^3 - y^5\right)e^{-x^2-y^2} - \frac{1}{3}e^{-(x+1)^2-y^2}$$

- 具 **3 個局部極大值（local maxima）** 與 **3 個局部極小值（local minima）**（動畫程式 `gradientDescentDemo.m`）。
- 即使全域最小值在最深的藍色凹谷，若起始點落在其他山谷的吸引盆內，中間隔著山峰，GD 只會收斂到該區最近的局部極小值。

### 📝 投影片必考觀念問答：Gradients is perpendicular to contours, why?（p.9 對話框）

> **標準作答範本（以方向導數證明）**：
> 設等高線為 $f(x, y) = c$（高度為常數）。沿著等高線切線單位方向 $\vec{u}_{\text{tan}}$ 移動時，函數值 $f(x, y)$ 沒有變化，因此該方向的方向導數必為 $0$：
> $$\nabla_{\vec{u}_{\text{tan}}} f(x, y) = \nabla f(x, y) \cdot \vec{u}_{\text{tan}} = 0$$
> 兩向量內積為 $0$，代表 $\nabla f(x, y) \perp \vec{u}_{\text{tan}}$，亦即**梯度處處垂直於等高線的切線**。因此步長趨近於 $0$ 時，梯度下降路徑每一點都垂直穿越等高線。

### 複雜梯度與計算方法（p.10，40:41–42:09）

投影片 p.10 列出由電腦符號計算所得之 `peaks` 函數偏導數 $\frac{\partial z}{\partial x}$、 $\frac{\partial z}{\partial y}$ 與二階偏導數 $\frac{\partial^2 z}{\partial x^2}$（📝 經 Python SymPy 逐項驗算，p.10 三條式子皆完全正確）。

當目標函數過於複雜、無法手算解析梯度（analytical gradient）時，實務上常用解法：

1. **反向傳播（Backpropagation）**：類神經網路利用鏈鎖律系統化計算大量參數的精確梯度。
2. **數值梯度（Numerical Gradient／有限差分法）**：回到微積分定義，將第 $i$ 個輸入變數微幅擾動一點點 $\epsilon$，看輸出變化多少再相除：
   - 📝 **前向差分（Forward Difference）**：
     $$\frac{\partial f(\mathbf{x})}{\partial x_i} \approx \frac{f(\mathbf{x} + \epsilon \mathbf{e}_i) - f(\mathbf{x})}{\epsilon} \quad (\text{截斷誤差 } O(\epsilon))$$
   - 📝 **中央差分（Central Difference，精度更高）**：
     $$\frac{\partial f(\mathbf{x})}{\partial x_i} \approx \frac{f(\mathbf{x} + \epsilon \mathbf{e}_i) - f(\mathbf{x} - \epsilon \mathbf{e}_i)}{2\epsilon} \quad (\text{截斷誤差 } O(\epsilon^2))$$
   - **限制**：若有 $n$ 個變數（例如 $n = 1000$），每個變數都要分別擾動重算一次 $f$（計算量隨 $n$ 增加），且存在截斷誤差與浮點誤差（實務常拿來做 gradient checking，驗證解析梯度是否寫錯）。
   - 📝 **Python 驗算範例**：對 p.18 的 $f(x,y)=\sin(x)e^y$ 在 $(\pi, 0)$ 取 $\epsilon = 10^{-3}$，前向與中央差分皆得 $(-0.99999983,\; 0.00000000)$，極接近解析梯度 $(-1,\; 0)$。

---

## 10. 二維吸引盆（p.11）★｜影片 42:09–42:49

![p.11 Basin of Attraction in 2D](img/gradient_descent/p11.png)

> 老師：「它可以切分出它的 territory……這有點像我們前面在講的 Voronoi diagram，找 nearest neighbor 看哪一個是離它最近。」（42:27–42:43，逐字稿誤辨識為「vignolli diagram」）

- 2D 空間中，每個**局部極小值（Stable 穩定平衡點）**周圍都形成一塊 2D 吸引盆區域（territory），概念上類似 **Voronoi diagram** 將平面劃分成不同勢力範圍。
- 兩個凹谷之間的山脊／鞍點為 **Unstable（不穩定平衡點）**，決定了吸引盆的分界線。

---

## 11. Rosenbrock 香蕉函數與動量項動機（p.12）★｜影片 42:49–45:21

![p.12 Rosenbrock Function](img/gradient_descent/p12.png)

> 老師：「這個函數有時候有人叫它 Banana function……它會這樣之字形一直繞來繞去，因為它是一個狹長的山谷……所以有人就想說加上一個 momentum term，把前面走的路徑一起加進來……這就是你為什麼要加 momentum term。」（43:01、44:19–44:23、44:41–45:07，逐字稿誤辨識為「Rosin block / Bernaner function」）

### 函數定義與全域極小值

$$f(x, y) = (1 - x)^2 + 100(y - x^2)^2$$

- 因為兩項皆為完全平方（恆 $\ge 0$），同時令兩項為 $0$ 即可直接看出唯一全域最小值：
  $$1 - x = 0 \;\text{且}\; y - x^2 = 0 \implies (x^*, y^*) = (1, 1),\quad f(1, 1) = 0$$
- 其等高線呈現彎曲狹長的香蕉狀峽谷（沿拋物線 $y = x^2$ 延伸），故俗稱 **Banana function**。

### 為何 Vanilla GD 很慢？為何需要 Momentum Term？（Justification for using momentum terms）

- **之字形震盪（Zig-zag）**：峽谷兩壁極陡、谷底卻極平緩。因為梯度永遠垂直於等高線，Vanilla GD 會在峽谷兩側壁面之間來回彈跳，沿谷底前進的分量極小，收斂極度緩慢。
  - 📝 **數學量化（Python SymPy 驗算）**：梯度為 $\nabla f = [-2(1-x) - 400x(y-x^2),\; 200(y-x^2)]^T$；在最小值 $(1,1)$ 處的 Hessian 矩陣為 $H = \begin{bmatrix} 802 & -400 \\ -400 & 200 \end{bmatrix}$，兩特徵值約為 $1001.60$ 與 $0.3994$，**條件數高達 $\kappa \approx 2508$**，正是造成嚴重之字形的根源。
- **Momentum 的作用**：把前一步的更新向量 $\alpha (\Delta\mathbf{x})_{\text{prev}}$ 加進來後，兩壁之間「一左一右」互相反向的橫向分量會**彼此抵消**，而沿著谷底一致向前的分量會**持續疊加**，大幅加快收斂。
  - 📝 **Python 實測對照**：從 $(-1.2, 1.0)$ 出發、固定 $\eta = 0.001$ 迭代 $1000$ 次：
    - Vanilla GD：僅走到 $(0.3273,\; 0.1040)$， $f = 0.453529$。
    - Momentum GD（ $\alpha = 0.9$）：走到 $(0.9950,\; 0.9900)$， $f = 0.000025$（幾乎精準收斂至 $(1, 1)$！）。

---

## 12. Gradient Descent 的特性與變形（p.13）🔴🎤｜影片 45:21–48:41

![p.13 Properties of Gradient Descent](img/gradient_descent/p13.png)

> 老師：「這些特性就是我們考試最喜歡考這種東西。如果有數學讓你寫那當然是最好的，但有時候沒有辦法數學讓你寫，基本觀念要有。」（45:31–45:43）

### 三大特性（Properties，必背 🔴🎤）

1. **不保證到達全域最佳解（No guarantee for reaching global optimum）**
   - `optimum`（複數 `optima`）依問題定義泛指最小值或最大值。
   - GD 僅依賴局部梯度，最終會收斂到起始點所屬吸引盆（basin of attraction）內的局部最佳解，常卡在 local optimum。
2. **適用於可微分的目標函數，且允許存在有限個不可微分點（Feasible for differentiable objective functions, which can have finite number of non-differentiable points）**
   - 少數幾個不可微分的尖點不影響整體使用（例如 p.17 的 $f(x) = |x|$ 在 $x=0$ 不可微分，仍可使用 GD）。
3. **效能高度依賴起始點與步長（Performance heavily dependent on starting point and step size）**
   - **起始點（starting point）**：決定會掉進哪一個極小值的吸引盆。
   - **步長（step size）**：太大會震盪甚至發散，太小則收斂過慢。

### 四種常見變形（Variants，必背 🔴🎤）

1. **自適應步長（Use adaptive step sizes）**：隨迭代過程動態調整 $\eta$（例如前期大步探索、接近極小值時越走越小步，或目標值下降時微幅放大、上升時縮小退回）。
2. **以梯度長度正規化（Normalize the gradient by its length）**： $\Delta\mathbf{x} = -\eta\frac{\nabla f(\mathbf{x})}{\|\nabla f(\mathbf{x})\|}$，控制每步移動距離恆為 $\eta$。
3. **加入動量項減少之字形路徑（Use the momentum term to reduce zig-zag paths）**： $\Delta\mathbf{x} = -\eta\nabla f(\mathbf{x}) + \alpha(\Delta\mathbf{x})_{\text{prev}}$。
4. **每次迭代執行線最小化（Use line minimization at each iteration）**：決定負梯度方向 $\mathbf{d}_k = -\nabla f(\mathbf{x}_k)$ 後，沿該射線切出一條 1D 剖面函數 $\phi(\eta) = f(\mathbf{x}_k + \eta \mathbf{d}_k)$，先找出該線上最低點對應的最佳步長 $\eta_k^* = \arg\min_{\eta > 0} \phi(\eta)$，再一步直接跨到該點。

### 📝 補充推導：精確線搜尋（Exact Line Search）與正交性質（Python 驗算）

- 欲求 $\eta_k^* = \arg\min_{\eta > 0} f\bigl(\mathbf{x}_k - \eta \nabla f(\mathbf{x}_k)\bigr)$，令對 $\eta$ 的導數為 $0$（鏈鎖律）：
  $$\phi'(\eta_k^*) = -\nabla f(\mathbf{x}_{k+1})^T \nabla f(\mathbf{x}_k) = 0 \implies \mathbf{\nabla f(\mathbf{x}_{k+1}) \perp \nabla f(\mathbf{x}_k)}$$
  **重要結論**：使用精確線最小化的最速下降法，**相鄰兩步的移動方向必然互相垂直（ $90^\circ$）**！
- **二次函數閉式公式**：對 $f(\mathbf{x}) = \frac{1}{2}\mathbf{x}^T H \mathbf{x} + \mathbf{b}^T \mathbf{x} + c$（ $H$ 對稱正定），令 $\mathbf{g}_k = \nabla f(\mathbf{x}_k)$，解 $\phi'(\eta)=0$ 得：
  $$\eta_k^* = \frac{\mathbf{g}_k^T \mathbf{g}_k}{\mathbf{g}_k^T H \mathbf{g}_k}$$
- **算例驗算**：沿用第 5 節的 $f(x, y) = x^2 + 10y^2$（ $H = \text{diag}(2, 20)$），從 $\mathbf{x}_0 = (10, 1)$ 出發， $\mathbf{g}_0 = (20, 20)$：
  - $\eta_0^* = \frac{20^2 + 20^2}{2(20^2) + 20(20^2)} = \frac{800}{8800} = \frac{1}{11} \approx 0.090909$
  - $\mathbf{x}_1 = (10, 1) - \frac{1}{11}(20, 20) = \left(\frac{90}{11},\; -\frac{9}{11}\right) \approx (8.1818,\; -0.8182)$， $f(\mathbf{x}_1) = \frac{810}{11} \approx 73.6364$
  - 檢查正交性： $\mathbf{g}_1 = \left(\frac{180}{11},\; -\frac{180}{11}\right)$， $\mathbf{g}_0 \cdot \mathbf{g}_1 = 20\cdot\frac{180}{11} - 20\cdot\frac{180}{11} = 0$（精準垂直！）。
- 一般非二次函數無法直接求 $\phi'(\eta)=0$ 的閉式解，實務會用 **黃金分割搜尋（Golden Section Search）** 或 **回溯線搜尋（Backtracking Line Search）** 近似尋找步長。

---

## 13. 進階梯度最佳化方法比較：GN 與 LM（p.14–p.16）｜影片 48:49–54:43

> 老師：「這邊就稍微複雜一點，只是讓各位知道有這些方法……（共軛梯度）這很多數學我們也跳過去……（LSE）因為時間不夠我們也會跳過去不講……（LM）我這邊都是稍微講一下，因為這個各位可能目前都用不著，讓各位有點概念。」（48:55–48:59、51:09、53:49、54:35–54:41）

### 五種梯度為基礎的最佳化方法總覽（p.14，48:49–52:13）

| 方法 | 核心想法與參數處理方式 | 備註 |
|---|---|---|
| **Gradient Descent (GD)** | 把**所有參數都視為非線性**，僅用一階梯度迭代更新 | 最通用、最簡單，適用任意可微目標函數 |
| **Hybrid Learning (GD + LSE)** | **區分線性與非線性參數**：非線性參數用 GD，線性參數用最小平方法（LSE）直接求閉式解 | 常見於混合架構（如 ANFIS、RBFN） |
| **Conjugate Gradient Descent（共軛梯度法）** | 假設目標函數為**二次函數（quadratic）**，沿共軛方向搜尋避免繞圈 | 對 $n$ 維正定二次函數理論上最多 $n$ 步（2D 為 2 步）直接抵達最低點 |
| **Gauss-Newton (GN) Method** | 在當前點將非線性目標模型**線性化**，把所有參數當作線性參數用 LSE 求解，每走一步重新線性化 | 收斂快，但遠離解或矩陣奇異時易發散 |
| **Levenberg-Marquardt (LM) Method** | 透過阻尼參數 $\lambda$ 在 **GD 與 GN 之間平滑切換** | 兼具穩健性與快速收斂，缺點是矩陣反演計算量較大 |

### Gauss-Newton Method 高斯－牛頓法（p.15，52:13–53:51）

![p.15 Gauss-Newton Method](img/gradient_descent/p15.png)

- **別名（Synonyms）**：Linearization method（線性化法）、Extended Kalman filter (EKF) method。
- **適用情境**：非線性資料擬合（nonlinear data fitting），模型為 $y = f(x, \boldsymbol{\theta})$。
- **線性化概念**：在當前參數 $\boldsymbol{\theta} = \boldsymbol{\theta}_{\text{now}}$ 處做一階泰勒展開（只留線性項）：
  $$y \approx f(x, \boldsymbol{\theta}_{\text{now}}) + a_1(\theta_1 - \theta_{1,\text{now}}) + a_2(\theta_2 - \theta_{2,\text{now}}) + \dots$$
- **LSE 更新公式**：
  $$\boldsymbol{\theta}_{\text{next}} = \boldsymbol{\theta}_{\text{now}} + \eta (A^T A)^{-1} A^T \mathbf{B}$$

- **📝 補齊符號定義與推導**：
  - 設共有 $m$ 筆訓練資料 $(x_i, y_i)$、 $p$ 個參數 $\boldsymbol{\theta} = [\theta_1, \dots, \theta_p]^T$。
  - 矩陣 $A \in \mathbb{R}^{m\times p}$ 為模型的 **Jacobian 矩陣**： $A_{ij} = \left.\frac{\partial f(x_i, \boldsymbol{\theta})}{\partial \theta_j}\right|_{\boldsymbol{\theta}_{\text{now}}}$。
  - 向量 $\mathbf{B} \in \mathbb{R}^m$ 為當前**殘差向量**： $B_i = y_i - f(x_i, \boldsymbol{\theta}_{\text{now}})$。
  - 移項得線性近似方程 $A \Delta\boldsymbol{\theta} \approx \mathbf{B}$（其中 $\Delta\boldsymbol{\theta} = \boldsymbol{\theta} - \boldsymbol{\theta}_{\text{now}}$）。最小化平方誤差 $\frac{1}{2}\|A\Delta\boldsymbol{\theta} - \mathbf{B}\|^2$，令梯度 $A^T(A\Delta\boldsymbol{\theta} - \mathbf{B}) = \mathbf{0}$，即得正規方程解 $\Delta\boldsymbol{\theta} = (A^T A)^{-1} A^T \mathbf{B}$，乘上阻尼步長 $\eta$ 即為投影片公式。

### Levenberg-Marquardt Method（p.16，53:51–54:43）

![p.16 Levenberg-Marquardt Method](img/gradient_descent/p16.png)

- **更新公式**：
  $$\boldsymbol{\theta}_{\text{next}} = \boldsymbol{\theta}_{\text{now}} + \eta (A^T A + \lambda I)^{-1} A^T \mathbf{B}$$
- **$\lambda$ 的效果（重點概念）**：
  - **$\lambda$ 很小（ $\lambda \to 0$）** $\implies$ $\lambda I$ 項可忽略 $\implies$ 趨近 **Gauss-Newton method**（大步快速逼近）。
  - **$\lambda$ 很大（ $\lambda \to \infty$）** $\implies$ 趨近 **Gradient descent**（小步穩健下降）。
- **如何調整 $\lambda$**：
  - **Greedy policy（貪婪策略）**：曲面平緩（誤差成功下降） $\implies$ 調**小** $\lambda$（更像 GN，加速收斂）。
  - **Cautious policy（保守策略）**：曲面凹凸不平（誤差上升或不穩） $\implies$ 調**大** $\lambda$（更像 GD，保守穩健）。

- **📝 補充證明：為何 $\lambda$ 很大時 LM 會退化成 Gradient Descent？（含 Python 驗算）**
  - 定義資料擬合的誤差目標函數 $E(\boldsymbol{\theta}) = \frac{1}{2}\sum_{i=1}^m \bigl(y_i - f(x_i, \boldsymbol{\theta})\bigr)^2 = \frac{1}{2}\|\mathbf{B}\|^2$。
  - 對 $\theta_j$ 求偏導數：
    $$\frac{\partial E}{\partial \theta_j} = -\sum_{i=1}^m \bigl(y_i - f(x_i, \boldsymbol{\theta})\bigr)\frac{\partial f(x_i, \boldsymbol{\theta})}{\partial \theta_j} = -(A^T \mathbf{B})_j \implies \mathbf{A^T \mathbf{B} = -\nabla E(\boldsymbol{\theta}_{\text{now}})}$$
  - 當 $\lambda \gg \|A^T A\|$ 時， $(A^T A + \lambda I)^{-1} \approx \frac{1}{\lambda} I$，代入 LM 公式得：
    $$\boldsymbol{\theta}_{\text{next}} \approx \boldsymbol{\theta}_{\text{now}} + \frac{\eta}{\lambda} A^T \mathbf{B} = \boldsymbol{\theta}_{\text{now}} - \frac{\eta}{\lambda} \nabla E(\boldsymbol{\theta}_{\text{now}})$$
    正好就是學習率為 $\frac{\eta}{\lambda}$ 的 **Vanilla Gradient Descent**！同時加上 $\lambda I$（ $\lambda > 0$）也保證 $A^T A + \lambda I$ 必為正定可逆矩陣，解決 GN 可能奇異的問題。
  - **Python 數值驗證**：以模型 $y = e^{\theta x}$ 擬合兩點 $(1, e^2), (2, e^4)$（真實 $\theta^* = 2$），從 $\theta_{\text{now}} = 1$（ $E = 1125.26$）出發、取 $\eta = 1$：
    - 算得 $A^T A = 225.7817$， $A^T B = 710.3578 = -\nabla E$。
    - 純 GN（ $\lambda = 0$）：跨步過猛至 $\theta_{\text{next}} = 4.1462$，誤差反而暴增至 $E = 7.76 \times 10^6$！
    - 保守策略調大 $\lambda = 1000$： $\Delta\theta = \frac{710.3578}{225.7817 + 1000} = 0.5795$，溫和前進至 $\theta_{\text{next}} = 1.5795$，誤差穩健下降至 $E = 485.28$！

---

## 14. 課後與期中考練習題（1/2）（p.17）🔴🎤｜影片 54:43–1:01:07

![p.17 Exercises (1/2)](img/gradient_descent/p17.png)

> 老師：「好，我們的 exercise，這就是可能我們的期中考會考的題目……（Q1）答案當然是可以，只要你不可微分的點只有少數幾個點，一樣可以做 gradient descent……（Q2）再過來看這一題，也常考……因為常常在類神經網路裡面會用到這個東西……希望把 $y'$ 變成 $y$ 的函數，直接把 $y$ 帶進去就可以。」（54:43–54:47、55:29–55:37、56:03–56:07、1:00:17–1:00:41）

### 題目 1：Can we use GD to find the minimum of $f(x) = |x|$?（54:49–56:01）

- **標準答案**：**可以**。
- **作答要點**：
  - $f(x) = |x|$ 為 V 字形，在 $x > 0$ 處斜率恆為 $+1$（GD 往左走），在 $x < 0$ 處斜率恆為 $-1$（GD 往右走），僅在尖點 $x = 0$ 處不可微分（導數有斷點）。
  - 依 p.13 特性，只要不可微分的點只有**有限少數幾個**，GD 依然可以正常使用；實務上剛好踩到 $x = 0$ 的機率極低，且無論從左右哪側出發都會朝最低點 $x = 0$ 逼近。
- **📝 補充實務細節（加分補充）**：因 $f'(x) = \pm 1$ 大小恆為 $1$ 不會趨近 $0$，若使用**固定步長** $\eta$，當 $|x| < \eta$ 時會在 $0$ 附近左右震盪（除非 $x_0$ 恰為 $\eta$ 的整數倍），因此實務上需搭配**遞減／自適應步長**才會精確收斂到 $0$；若真的踩到 $x = 0$，可令次梯度（subgradient）取 $0$ 停止。

### 題目 2：Sigmoidal 函數的微分以 $y$ 表示 ＋ 紅框 Quiz（常考 ★★★，56:03–1:00:59）

老師先複習三條必背微積分規則（57:03–58:15）：
- 指數微分： $(e^x)' = e^x$
- 鏈鎖律（Chain Rule）： $\bigl(f(g(x))\bigr)' = f'(g(x))\,g'(x)$
- 商的微分法則（Quotient Rule）： $\left(\dfrac{f(x)}{g(x)}\right)' = \dfrac{g(x)f'(x) - f(x)g'(x)}{\bigl(g(x)\bigr)^2}$

#### (a) Logistic Sigmoid： $y = \dfrac{1}{1 + e^{-x}}$（Python SymPy 驗證）

1. **直接微分**（寫成 $(1 + e^{-x})^{-1}$ 用鏈鎖律）：
   $$y' = -1 \cdot (1 + e^{-x})^{-2} \cdot (e^{-x}) \cdot (-1) = \frac{e^{-x}}{(1 + e^{-x})^2}$$
2. **由原式用 $y$ 反解 $e^{-x}$**（老師示範解法，59:09–59:55）：
   $$y(1 + e^{-x}) = 1 \implies 1 + e^{-x} = \frac{1}{y} \implies e^{-x} = \frac{1 - y}{y}$$
3. **代回消去 $e^{-x}$**：
   $$y' = \frac{(1 - y)/y}{(1/y)^2} = \mathbf{y(1 - y)}$$

（註：老師於 1:00:45–1:00:57 口頭給出 $y' = y(1-y)$ 並要同學自己驗證；逐字稿於 1:00:47 將等號右邊的 `y` 誤辨識為 `y'`。）

#### (b) Bipolar Sigmoid： $y = \dfrac{1 - e^{-x}}{1 + e^{-x}}$（📝 完整補完推導，Python SymPy 驗證）

1. **以商的微分法則求導**：
   $$y' = \frac{(1 + e^{-x})(e^{-x}) - (1 - e^{-x})(-e^{-x})}{(1 + e^{-x})^2} = \frac{e^{-x}(1 + e^{-x} + 1 - e^{-x})}{(1 + e^{-x})^2} = \frac{2 e^{-x}}{(1 + e^{-x})^2}$$
2. **由原式用 $y$ 反解 $e^{-x}$**：
   $$y(1 + e^{-x}) = 1 - e^{-x} \implies (1 + y) e^{-x} = 1 - y \implies e^{-x} = \frac{1 - y}{1 + y}$$
   同時 $1 + e^{-x} = 1 + \dfrac{1 - y}{1 + y} = \dfrac{2}{1 + y}$。
3. **代回消去 $e^{-x}$**：
   $$y' = \frac{2 \cdot \dfrac{1 - y}{1 + y}}{\left(\dfrac{2}{1 + y}\right)^2} = \frac{2(1 - y)(1 + y)}{4} = \mathbf{\frac{1}{2}(1 - y^2)}$$

> 📝 **超容易踩的陷阱！** 本題函數是 $\frac{1 - e^{-x}}{1 + e^{-x}} = \tanh\!\left(\frac{x}{2}\right)$，微分結果是 **$\frac{1}{2}(1 - y^2)$**，**不是** $1 - y^2$！唯有標準雙曲正切 $y = \tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}} = \frac{1 - e^{-2x}}{1 + e^{-2x}}$ 的微分才是 $1 - y^2$。

#### (c) 🔴 紅框 Quiz：`The gradient of y = e^{ax} can be expressed in terms of y. Why?`

- **📝 完整作答範本**：
  1. **計算結果**：由指數微分與鏈鎖律得：
     $$y' = \frac{d}{dx}(e^{ax}) = e^{ax} \cdot \frac{d}{dx}(ax) = a e^{ax} = \mathbf{a y}$$
  2. **為什麼（Why）**：自然指數函數 $e^u$ 的導函數仍等於自己（ $(e^u)' = e^u \cdot u'$），因此微分後只多出常數係數 $a$，原本的 $e^{ax}$ 因子被完整保留而直接替換為 $y$。
  3. **延伸與實務意義（為何兩個 Sigmoid 也做得到，且類神經網路很愛用）**：前述兩個 sigmoidal 函數皆是 $e^{-x}$ 的有理函數，微分後只產生 $e^{-x}$，而由原式又可反解出 $e^{-x}$ 與 $y$ 的代數關係，故 $y'$ 均可改寫為 $y$ 的簡單多項式。在類神經網路反向傳播時，前向傳播已經算好輸出值 $y$，直接代入 $y(1-y)$ 或 $\frac{1}{2}(1-y^2)$ 即可求導，**不必重算耗時的指數運算 $\exp$**，大幅加快訓練速度。

### 題目 3：What are the basins of attraction of the following curve?（1:01:01–1:01:05）

老師於影片中僅一句帶過（「這個看一看就出來」），但**此圖刻意包含一個水平反曲點（inflection point）**，為極易考的細節！

📝 **完整解答**：設圖中四個水平切線（ $f'(x) = 0$）駐點的橫座標由左到右依序為 $x_{\text{gmin}}$（global minimum）、 $x_{\text{inf}}$（inflection point）、 $x_{\text{gmax}}$（global maximum）、 $x_{\text{lmin}}$（local minimum），曲線左右端點為 $x_L$ 與 $x_R$：

| 零梯度點（駐點） | 穩定性 | 吸引盆（Basin of Attraction） | 說明 |
|---|---|---|---|
| **Global minimum**（ $x_{\text{gmin}}$） | 穩定 | $[x_L,\; x_{\text{inf}})$ | 左側斜率 $<0$ 往右滾； $(x_{\text{gmin}}, x_{\text{inf}})$ 斜率 $>0$ 往左滾，均收斂至此 |
| **Inflection point**（ $x_{\text{inf}}$，水平反曲點） | 半穩定（一維鞍點） | 嚴格連續梯度流： $[x_{\text{inf}},\; x_{\text{gmax}})$；若考慮離散步長越過／微小擾動：僅 $\{x_{\text{inf}}\}$ | 在 $(x_{\text{inf}}, x_{\text{gmax}})$ 區間斜率 $>0$ 會往左滾，**理論上**到 $x_{\text{inf}}$ 時因 $f'(x_{\text{inf}})=0$ 會停住卡死；但只要受極小向左擾動或有限步長越過 $x_{\text{inf}}$，就會繼續滑入 $x_{\text{gmin}}$ |
| **Global maximum**（ $x_{\text{gmax}}$） | 不穩定 | 僅單一點 $\{x_{\text{gmax}}\}$ | 剛好放在頂點時 $f'=0$ 不動，稍偏左或偏右即滾離 |
| **Local minimum**（ $x_{\text{lmin}}$） | 穩定 | $(x_{\text{gmax}},\; x_R]$ | $(x_{\text{gmax}}, x_{\text{lmin}})$ 斜率 $<0$ 往右滾；右側斜率 $>0$ 往左滾，均收斂至此 |

> 📝 **作答技巧**：考試若問這張圖各駐點的吸引盆，**務必明確寫出水平反曲點 $x_{\text{inf}}$ 的特殊性**——理論上 $[x_{\text{inf}}, x_{\text{gmax}})$ 往左滾會在 $x_{\text{inf}}$ 處梯度歸零而停住，但因屬半穩定點，若有限步長跨過或有擾動則會繼續掉進 global minimum！

---

## 15. 課後與期中考練習題（2/2）（p.18）🎤｜影片 1:01:07–1:01:51

![p.18 Exercises (2/2)](img/gradient_descent/p18.png)

> 老師：「好，現在這個題目各位可以自己去解看看……在 $(\pi, 0)$ 的時候它的 gradient 是多少……在 $(\pi, 0)$ 這一點在這個方向 $(3, 4)$ 的導函數是多少，各位可以稍微算一下就得到結果。」（1:01:07–1:01:45）

本頁兩題為 p.2 與 p.3 的標準計算題範本（📝 以下補完完整解題步驟，經 Python SymPy 驗算與投影片答案完全吻合）：

### 題目 1：求 $f(x, y) = \sin(x) e^y$ 在 $(\pi, 0)$ 的梯度

1. **分別求偏導數**：
   $$\frac{\partial f}{\partial x} = \cos(x) e^y, \qquad \frac{\partial f}{\partial y} = \sin(x) e^y$$
2. **代入點 $(x, y) = (\pi, 0)$**：
   $$\frac{\partial f}{\partial x}(\pi, 0) = \cos(\pi) e^0 = (-1)(1) = -1$$
   $$\frac{\partial f}{\partial y}(\pi, 0) = \sin(\pi) e^0 = (0)(1) = 0$$
3. **答案**： $\nabla f(\pi, 0) = \mathbf{(-1,\; 0)}$（或行向量 $[-1, 0]^T$）。

### 題目 2：求 $f(x, y) = \sin(x) e^y$ 在 $(\pi, 0)$ 沿 $(3, 4)$ 方向的方向導數

1. **先將方向向量正規化為單位向量（⚠️ 最常忘記的關鍵步驟！）**：
   $$\|(3, 4)\| = \sqrt{3^2 + 4^2} = \sqrt{25} = 5 \implies \vec{u} = \frac{(3, 4)}{5} = \left(\frac{3}{5},\; \frac{4}{5}\right) = (0.6,\; 0.8)$$
2. **套用方向導數內積公式**：
   $$\nabla_{\vec{u}} f(\pi, 0) = \nabla f(\pi, 0) \cdot \vec{u} = (-1,\; 0) \cdot (0.6,\; 0.8) = (-1)(0.6) + (0)(0.8) = \mathbf{-0.6}$$
3. **答案**： $\mathbf{-0.6}$（若忘了正規化會錯算成 $-3$，務必當心！）。
