# MLP and DNN（多層感知器與深度神經網路）筆記

> 來源：`MLP (multilayer perceptrons) and DNN (deep neural networks).pptx`（共 29 頁）＋ `MLP (multilayer perceptrons) and DNN (deep neural networks).srt`（影片約 52:42）
> 講者：張智星老師｜1104 週課前預習影片

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🔇 | 投影片有，但影片中沒有講解 |
| 📝 | Claude 補充的推導、算例或更正，不是投影片原文 |

> ⚠️ **考試範圍：** 影片中老師沒有說這份會考，只有 p.4 和 p.13 有「Quiz!」標籤。錄影年份影片沒有交代（投影片日期是 2024/11，推測是往年錄的），我也沒找到今年老師明說會考。建議當成期末範圍準備（📝 這是推論）。

---

## 🔴 考點總覽

★★ = 投影片有 Quiz! 標籤，但老師沒有口頭說會考；★ = 沒有標籤，但它是 ★★ 的基礎，或很適合出題

| 優先 | 投影片 | 要會什麼 | 老師原話或依據（影片時間） |
|---|---|---|---|
| ★★ | p.4 🔴 | 寫出 perceptron 的模型和**學習規則 Δw**，並解釋為什麼這樣更新 | 標籤指向 Δw 公式；解說在 8:42–12:48 |
| ★★ | p.13 🔴 | 單層、兩層、三層 MLP 各能產生什麼 decision boundary | 「只有一層的話 你只能切一半」（32:43） |
| ★ | p.23–26 | 手動設計兩種網路的權重來解 XOR | 「同學可以試看看就會對這個MLP有更深一層的瞭解」（52:17） |
| ★ | p.28 | 二次 perceptron 的學習規則，以及可能的邊界形狀 | 「這個同學可以自己試看看」（15:15） |
| ★ | p.21、p.29 | 說明 gradient vanishing；tanh 會不會有同樣問題 | 46:10–51:36 |
| ★ | p.18 | 給資料筆數和 batch size，算每個 epoch 更新幾次 | 39:06–42:12 |
| ★ | p.27 🔇 | 給一個形狀，算最少需要幾個節點 | 影片沒講 |

---

## 1. 建模與神經網路的分類（p.2–3）｜影片 0:00–4:16

- **建模：** 調整模型，讓預測值 y\* 逼近真實值 y（ground truth、oracle）。
  - Structure identification：決定結構，例如多項式的次數。
  - Parameter identification：決定參數，例如多項式的係數。
- **Supervised**（有標準答案）：MLP、DNN、CNN。**Unsupervised**（沒有標準答案）：k-means、Hopfield network。
- **Static**（input 維度固定）：MLP、CNN。**Sequence**（長度不固定）：文字、語音。

---

## 2. 單層 perceptron（p.4）🔴｜影片 4:16–14:32

![p.4 Single-layer perceptrons](img/mlp/p04.png)

- 1960 年由 Widrow 和 Hoff 提出，又叫 **ADALINE**（Adaptive Linear Neuron），是**線性分類器**。
- 例子：用頭髮長度 $x_1$、聲音頻率 $x_2$ 判斷性別。

$$f(x;w)=\text{sgn}(w_0+w_1x_1+w_2x_2)=\begin{cases}1&\text{女}\\-1&\text{男}\end{cases}$$

**學習規則（Quiz）：** y 是標準答案，η 是 learning rate（很小的正數）

$$\Delta w_0=\eta(y-f),\qquad \Delta w_1=\eta x_1(y-f),\qquad \Delta w_2=\eta x_2(y-f)$$

**四種情況：**

| y | f | y − f | 動作 |
|---|---|---|---|
| 1 | 1 | 0 | 分對，不更新 |
| −1 | −1 | 0 | 分對，不更新 |
| 1 | −1 | 2 | 預測太小，要讓加權和變大 |
| −1 | 1 | −2 | 預測太大，要讓加權和變小 |

**為什麼要乘 $x_1$？（10:23–12:27）** 以 $y=1,\ f=-1$ 為例，要讓 $w_0+w_1x_1+w_2x_2$ 變大：

- $x_1>0$ 時， $w_1$ 要變大； $x_1<0$ 時， $w_1$ 要變小。乘上 $x_1$ 剛好讓兩種情況的方向都正確。

📝 **一行證明：** 更新後加權和的變化是 $\eta(y-f)(1+x_1^2+x_2^2)$，括號一定是正的，所以變化方向和 $y-f$ 相同，永遠往正確的方向修正。

📝 **算例（已用 Python 驗算）：** $\eta=0.1$，初始 $w=(w_0,w_1,w_2)=(0.5,-1,1)$，四筆資料： $(2,1)\to1$、 $(1,1)\to-1$、 $(3,2)\to1$、 $(0,1)\to-1$

| 資料 | y | 加權和 | f | 更新後的 w |
|---|---|---|---|---|
| $(2,1)$ | 1 | $0.5-2+1=-0.5$ | −1 | 加 $0.2\times(1,2,1)$ → $(0.7,-0.6,1.2)$ |
| $(1,1)$ | −1 | $1.3$ | 1 | 減 $0.2\times(1,1,1)$ → $(0.5,-0.8,1.0)$ |
| $(3,2)$ | 1 | $0.1$ | 1 | 不變 |
| $(0,1)$ | −1 | $1.5$ | 1 | 減 $0.2\times(1,0,1)$ → $(0.3,-0.8,0.8)$ |

重複跑到第 9 輪時不再更新，得到 $w=(-0.7,0.4,0)$，也就是 $x_1>1.75$ 判為 1。

**收斂性（13:08–14:12）：** 資料**線性可分**時會停下來；不可分時會一直跳動，要靠逐漸變小的 learning rate 讓它收斂。

---

## 3. 從 perceptron 到 MLP（p.5–7）｜影片 15:38–20:22

**為什麼要換掉 signum？** 它在 0 有斷點，不能用 gradient descent；改用平滑的 sigmoid 就可以微分（15:59–16:42）。

![p.7 Activation functions](img/mlp/p07.png)

| 函數 | 公式 | 特性 |
|---|---|---|
| Sigmoid | $\frac1{1+e^{-x}}$ | 範圍 $(0,1)$ |
| Hyper-tangent | $\frac{1-e^{-2x}}{1+e^{-2x}}$ | 範圍 $(-1,1)$ |
| Softsign | $\frac{x}{1+\lvert x\rvert}$ | 範圍 $(-1,1)$ |
| ReLU | $\max(0,x)$ | $x<0$ 時 gradient 是 0 |
| Leaky ReLU | $x<0$ 時改用很小的斜率 | 避免 gradient 變 0 |
| Softplus | $\ln(1+e^x)$ | 平滑版的 ReLU |
| Identity | $x$ | 不建議使用 |

**為什麼不用 identity？** 接再多層都還是線性函數，模型能力受限（18:33）。📝 因為 $W_2(W_1x+b_1)+b_2=(W_2W_1)x+(W_2b_1+b_2)$，等於只有一層。

---

## 4. MLP 的結構（p.8）｜影片 20:22–22:27

- **算層數時不算 input layer**（20:43）。所以「input → 一個 hidden layer → output」是**兩層** MLP。
- Loss 可以用平方誤差。最佳化可以用 gradient-based 方法，也可以用 GA、SA、DSS，但後者慢很多。

---

## 5. XOR 問題（p.9）｜影片 22:27–24:14

![p.9 XOR problem](img/mlp/p09.png)

- 奇數個 1 → 1；偶數個 1 → 0。
- **一條直線無法分開**，所以單層 perceptron 解不了，需要兩層。

📝 **證明單層做不到：** 假設 $w_0+w_1x+w_2y>0$ 代表輸出 1。
- $(1,0),(0,1)$ 要輸出 1： $w_0+w_1>0$、 $w_0+w_2>0$，相加得 $2w_0+w_1+w_2>0$。
- $(0,0),(1,1)$ 要輸出 0： $w_0\le0$、 $w_0+w_1+w_2\le0$，相加得 $2w_0+w_1+w_2\le0$，矛盾。

---

## 6. 各層數的 decision boundary（p.10–13）🔴｜影片 24:14–33:06

![p.13 MLP decision boundaries 總整理](img/mlp/p13.png)

**Quiz 作答範本：**

| 層數 | Decision boundary | 能解 XOR？ |
|---|---|---|
| 單層 | **半平面**（一條直線，高維是超平面） | 不能 |
| 兩層 | **Convex**（凸的）邊界 | 能 |
| 三層 | **任意形狀**，所以是 universal approximator | 能 |

**單層（p.10）：** 一個節點就是切一刀。

![p.10 單層](img/mlp/p10.png)

**兩層（p.11）：** 第一層切出幾個半平面，第二層把它們組合起來。

![p.11 兩層](img/mlp/p11.png)

- 例如兩條線把平面切成四塊，第二層可以選其中一塊（AND），也可以選「除了這塊以外的三塊」。
- **Convex 的意思：** 區域內任兩點連線，整條線都在區域內。
- 老師特別修正說法：convex 的是 **boundary**，區域本身可能是凸形的**外側**，那就不是 convex region（29:56–30:16）。

**三層（p.12）：** 把多個凸區域再做聯集，可以做出任意形狀，中間也可以挖空。

![p.12 三層](img/mlp/p12.png)

- 前提是節點數不能限制（31:19）。
- **三層就夠了，為什麼還要更深？（31:39–32:43）** 加寬是把邊界修得更細；加深是做出更複雜的邊界。高維資料通常很稀疏，需要的是更複雜的邊界，不是更精細的。

📝 **嚴格來說：** 「兩層只能做出凸邊界」是第二層做 AND 時的情況。第二層是加權門檻，有時也能做出凹的形狀（見第 13 節圖 2）；理論上一個夠寬的 hidden layer 也能逼近任意連續函數。**考試照投影片回答「半平面、convex、任意」。**

---

## 7. DNN 與 CNN（p.14–15）｜影片 33:06–34:53

DNN 就是很多層的 MLP。ImageNet 比賽（1000 類）顯示越深的網路錯誤率越低：

| 模型 | 年份 | 層數 | 錯誤率 |
|---|---|---|---|
| AlexNet | 2012 | 8 | 16.4% |
| VGG | 2014 | 19 | 7.3% |
| GoogleNet | 2014 | 22 | 6.7% |

---

## 8. 訓練與 backpropagation（p.16–17）｜影片 34:53–38:46

![p.16 How to train MLPs](img/mlp/p16.png)

$$E(\theta)=\sum_i\left(y_i-f(x_i,\theta)\right)^2,\qquad \nabla E(\theta)=\sum_i-2\left(y_i-f(x_i,\theta)\right)\nabla_\theta f(x_i,\theta)$$

- **DNN 為什麼用 gradient descent，不用 Gauss-Newton 或 Levenberg-Marquardt？** 後兩者需要大小為「參數個數平方」的矩陣，參數上百萬時存不下；gradient descent 也適合用 GPU 平行運算（36:42–37:25）。
- **BP 只負責計算 gradient，不是最佳化方法**（38:26）。推導見 [BP 筆記](<Backpropagation (BP) for adaptive networks.md>)。

---

## 9. Batch size 與 epoch（p.18）｜影片 38:46–42:12

![p.18 Mini-batch](img/mlp/p18.png)

- **Epoch：** 全部訓練資料都跑過一遍。
- **Batch size：** 送進幾筆資料後更新一次參數。

$$\text{每個 epoch 的更新次數}=\left\lceil\frac{\text{資料筆數}}{\text{batch size}}\right\rceil$$

| 1000 筆資料 | 每個 epoch 更新次數 | 特性 |
|---|---|---|
| Batch size = 10 | 100 | 更新快，但方向較亂、不穩定 |
| Batch size = 100 | 10 | 介於中間 |
| Batch size = 1000（full batch） | 1 | 方向正確、穩定，但更新太慢 |

資料量大時通常用 mini-batch，不必等整個 epoch 跑完才看到效果。

---

## 10. Momentum（p.19）｜影片 42:12–44:20

![p.19 Momentum](img/mlp/p19.png)

$$\Delta\theta=-\eta\nabla E(\theta)+\alpha(\Delta\theta)_{prev}$$

- **目的：** 把上一次的更新方向加進來，減少 zigzag 震盪，路徑更平滑、更快接近最低點。
- **能不能跳出 local minima？** 有論文這樣說，但老師不認同：「你能夠跳出來你也很容易跳進去」（43:58），沒有理論或實驗能證明。

---

## 11. Learning rate（p.20）｜影片 44:20–46:10

![p.20 Learning rate](img/mlp/p20.png)

| Learning rate | 結果 |
|---|---|
| 太小 | loss 下降很慢 |
| 太大 | 在最低點兩側震盪 |
| 適中 | 穩定接近最低點 |

**Learning rate scheduling：** 離最低點遠時走大步，接近時走小步，所以 learning rate 要**由大變小**（45:49）。

---

## 12. Gradient vanishing（p.21、p.29）｜影片 46:10–51:36

![p.21 Gradient vanishing](img/mlp/p21.png)

**推導：** $x_{i+1}=\sigma(\alpha_{i+1}x_i+\beta_{i+1})$

1. $y=\sigma(x)$ 的微分是 $y(1-y)$。由算幾不等式 $\sqrt{y(1-y)}\le\dfrac12$，得 $y'\le\dfrac14$。
2. 連鎖律： $\dfrac{\partial x_4}{\partial x_1}=\dfrac{\partial x_2}{\partial x_1}\dfrac{\partial x_3}{\partial x_2}\dfrac{\partial x_4}{\partial x_3}\le\dfrac1{4^3}\alpha_2\alpha_3\alpha_4$
3. 經過 n 層就有 $1/4^n$，所以**越靠近 input 的層，gradient 越小**。

📝 第 2 步假設 α 都是正數；一般情況兩邊取絕對值。

**直覺：** 每一層都把數值壓到 0 和 1 之間，壓了很多次之後，前面的變動對 output 幾乎沒有影響（49:46–50:11）。

**解法：** 越靠近 input 的層用越大的 learning rate（50:52–51:15）；📝 BP p.14 另外列了 skip connections，實務上也常改用 ReLU。

**Exercise 4（p.29）：改用 tanh 還會有 gradient vanishing 嗎？** **會。** 老師在 50:32 直接說明：tanh 也是把值壓在 −1 和 1 之間，一樣會有類似問題。

📝 **補充計算：** $\tanh x$ 的微分是 $1-y^2\le1$，只有在 $x=0$ 時等於 1，其他地方都小於 1，相乘後仍然會變小。 $\tanh(x/2)$ 的上限是 $1/2$。所以 tanh 比 sigmoid 輕微，但問題還在。

---

## 13. Exercises（p.23–28）🔇｜影片 51:56–52:42 只介紹題目

### Exercise 1：手動設計 XOR 的權重（p.23–26）

![p.23 Exercise 1](img/mlp/p23.png)

以下節點用 step function（加權和 > 0 輸出 1，否則 0）。📝 投影片只有圖，**具體權重是我補的**，四筆資料都用 Python 驗證過，答案不唯一。

**Network 1 解法 1：兩個半平面取交集**

![p.24 Solution 1](img/mlp/p24.png)

- $L_1$： $1.5-x-y>0$　 $L_2$： $x+y-0.5>0$　 $L_3$（AND）： $L_1+L_2-1.5>0$

**Network 1 解法 2：兩個半平面取聯集**

![p.25 Solution 2](img/mlp/p25.png)

- $L_1$： $x-y-0.5>0$　 $L_2$： $y-x-0.5>0$　 $L_3$（OR）： $L_1+L_2-0.5>0$

**Network 2：input 直接接到 output（skip connection），只要兩個節點**

![p.26 Solution to Network 2](img/mlp/p26.png)

- $L$： $y-x-0.5>0$　 $P$： $x-y+2L-0.5>0$

| x | y | 解法 1： $L_1,L_2$ | 解法 2： $L_1,L_2$ | Network 2： $L$ | $P$ 的加權和 | 輸出 z |
|---|---|---|---|---|---|---|
| 0 | 0 | 1, 0 | 0, 0 | 0 | −0.5 | 0 |
| 0 | 1 | 1, 1 | 0, 1 | 1 | 0.5 | 1 |
| 1 | 0 | 1, 1 | 1, 0 | 0 | 0.5 | 1 |
| 1 | 1 | 0, 1 | 0, 0 | 0 | −0.5 | 0 |

**為什麼 Network 2 可行？** 加入 L 之後，四個點變成 3 維空間 $(x,y,L)$ 的點， $(0,1)$ 被抬高到 $(0,1,1)$，就可以用一個平面分開。

### Exercise 2：最少要幾個節點（p.27）

![p.27 Exercise 2](img/mlp/p27.png)

📝 **投影片沒有答案，以下是我的推論，不確定老師的標準答案。** 圖 1、圖 2 的右側沒有畫框線，我當作那邊沒有邊界。節點數包含 output 節點。

| | 有框線的邊 | 每條邊一個 hidden 節點，再加 1 個 output | 允許 input 直接接到 output |
|---|---|---|---|
| 圖 1（凸） | 4 | **5** | 4 |
| 圖 2（一個凹角） | 4 | **5** | 4 |
| 圖 3（有缺口） | 7 | **8** | 7 |

- **想法：** 每條不同方向的邊需要一個節點來切，再用一個節點組合。
- **圖 1：** 四個半平面做 AND： $h_1+h_2+h_3+h_4>3.5$。
- **圖 2：** 上邊 A、下邊 D、凹角的兩條邊 B 和 C。區域是 A AND D AND (B OR C)，一個節點就能做到： $2A+2D+B+C>4.5$。
- **圖 3：** 外側三邊 T（上）、R（右）、D（底）必須同時成立，再加上缺口部分「V OR W OR (U AND L)」，其中 V 是缺口的垂直邊右側、W 是缺口下緣斜邊的下側、U 是缺口上緣的上側、L 是左邊的右側： $5(T+R+D)+2V+2W+U+L>16.5$。
- **最後一欄：** 和 Network 2 一樣，讓 output 節點自己負責其中一條邊，可以再省一個節點，但只在 input 範圍有限時成立。題目寫「with possible skip connections」，所以老師的答案**可能是這一欄**。
- 三個圖的兩種做法我都用 Python 在像素格點上驗證過，和投影片的形狀一致。

### Exercise 3：二次 perceptron（p.28）

![p.28 Exercise 3](img/mlp/p28.png)

$$f(x;w)=\text{sgn}(w_0+w_1x_1+w_2x_2+w_3x_1^2+w_4x_2^2+w_5x_1x_2)$$

📝 **投影片更正：** p.28 把 $\Delta w_3$ 和 $\Delta w_4$ 都寫成 $\eta(y-f)$，**少了平方項**。規則是「乘上該權重對應的那一項」，所以正確是：

$$\Delta w_3=\eta x_1^2(y-f),\qquad \Delta w_4=\eta x_2^2(y-f),\qquad \Delta w_5=\eta x_1x_2(y-f)$$

$\Delta w_0,\Delta w_1,\Delta w_2$ 和一次 perceptron 相同。

📝 **可能的 decision boundary：** 二次曲線（圓錐曲線），包括圓、橢圓、拋物線、雙曲線；二次項係數都是 0 或退化時是一條或兩條直線。因為模型對 w 仍然是線性的，所以學習規則的形式不變。

📝 **應用：** 二次 perceptron 單層就能解 XOR，例如 $x_1+x_2-2x_1x_2-0.5>0$：四個點的值是 $-0.5,\ 0.5,\ 0.5,\ -0.5$。
