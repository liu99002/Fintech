# Performance Indices for Regression（迴歸效能指標）筆記

> 來源：`Performance indices for regression.pptx`（共 9 頁）＋ `Performance indices for regression.srt`（影片約 23:41）
> 講者：張智星教授（J.-S. Roger Jang）｜10/14 週次課前預習教材（迴歸效能評估單元）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔇 | 投影片有，但影片中沒有逐頁講解 |
| 📝 | Claude 補充的推導、算例、考點推測或就地更正，不是投影片原文 |

> ⚠️ **錄影時間與版本說明**：本影片全程未提及錄影年份，且目前投影片封面日期為 `2025/10/24`，其內容**晚於影片錄製時間**——影片中老師在講解 MAPE 範圍時發現錯誤並表示「後續再修改一下」（12:15–12:39），以及在結尾表示「後續會在投影片加上一個比較表」（22:24–22:48），這兩處修改均已反映在現行投影片的 p.5 與 p.8 中。實際考試範圍仍以當學期課堂公告為準。

---

## 考試相關

1. **投影片標記**：全部 9 頁（含圖表逐頁確認）**均無** `Quiz!` 或其他考試標記。
2. **影片口頭說明**：23:41 逐字稿全程**未提及** Quiz、期中考、期末考或任何出題指示。
3. 📝 **最可能考的部分推測**（依張老師「只要是數學都是容易考的東西，如果是那些觀念題反而不容易考」之出題原則，11/11 課堂原話）：

| 推測機率 | 對應投影片 | 最可能考的題型與重點 |
|---|---|---|
| 高 📝 | p.3–p.7 | **手算五大指標**：給定 $n$ 筆 $(x_i, y_i)$ 與擬合直線 $\hat{y}_i$，依序計算 MSE、RMSE、MAE、MAPE、 $R^2$（含 RSS、TSS、 $\mu_y$）與 MTSE（點到直線垂直距離） |
| 高 📝 | p.8 | **五大指標性質比較表填空**：值域（Range）、望大／望小（ $\nearrow$／ $\searrow$）、可微性（Differentiable vs. Piecewise）、尺度相依性（Scale-dependent vs. Scale-independent） |
| 中高 📝 | p.6 | **$R^2$ 的數值解讀與何時為負**： $R^2 = 1, 0, <0$ 的意義，以及為何訓練集（含截距 OLS）通常 $R^2 \in [0, 1]$、但測試集可能出現 $R^2 < 0$ |
| 中 📝 | p.3–p.5 | **離群值與適用場景判斷**：RMSE vs. MAE 對 outlier 敏感度差異；MAPE 在 $y_i = 0$ 或趨近 $0$ 時無定義／不穩定（如氣溫 vs. 股價指數） |
| 中 📝 | p.3、p.7 | **OLS vs. TLS（MTSE）差異**：垂直於 $x$ 軸（平行 $y$ 軸）殘差 vs. 垂直於直線 $L$ 最短距離；接近垂直線時為何 TLS 較穩健，且其常用解法為 PCA |

---

## 1. 課程簡介與大綱（p.1–p.2）｜影片 00:00–01:19

### 迴歸（Regression）與分類（Classification）的差異（p.1，00:11–00:36）

> 老師：「分類問題是要分成有限的幾類；Regression 就要產生一個數值，這個數值可以是任意值，比如說可能是小數點以下三位等等。」（00:22–00:29）

- **Classification（分類）**：輸出為有限個離散類別。
- **Regression（迴歸）**：輸出為連續實數值，需要專用的連續誤差／配適度效能指標（Performance Indices）。

### 本單元涵蓋指標（p.2，00:38–01:19）

1. **RMSE**：Root Mean Squared Error（均方根誤差，最常用）
2. **MAE**：Mean Absolute Error（平均絕對誤差）
3. **MAPE**：Mean Absolute Percentage Error（平均絕對百分比誤差）
4. **R Squared（ $R^2$）**：Coefficient of Determination（判定係數）
5. **MTSE**：Mean Total Squared Error（平均總平方誤差，與 RMSE 相似但殘差定義不同）

📝 **就地註明**：p.2 的 Outline 僅列出 4 項（漏列 **R Squared**），但實際內文在 p.6 完整講解了 $R^2$，p.8 比較表亦包含全部 5 項指標。

---

## 2. Root Mean Squared Error（RMSE，均方根誤差）（p.3）｜影片 01:24–07:24

![p.3 Root Mean Squared Error (RMSE)](img/perf_reg/p03.png)

### 公式定義（02:03–04:00）

設資料點為 $(x_i, y_i)$（ $i = 1, \dots, n$），模型預測值為 $\hat{y}_i$：

- **第 $i$ 點的殘差（Residual）**：
  $$r_i = \hat{y}_i - y_i$$
  - 幾何上為資料點到迴歸直線**平行於 $y$ 軸的垂直有號誤差**（圖中橘色垂直線段）。
- **均方誤差（MSE, Mean Squared Error）**：
  $$\text{MSE} = \frac{1}{n}\sum_{i=1}^{n}(\hat{y}_i - y_i)^2$$
- **均方根誤差（RMSE, Root MSE）**：
  $$\text{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(\hat{y}_i - y_i)^2} = \sqrt{\text{MSE}}$$

> 老師：「平方對人來講是比較沒有感覺，通常我們如果希望把它 map 回原先的 scale，就是把它再開平方，所以這叫 Root MSE（RMSE）……對 MSE 進行最佳化，讓它的誤差量為最小，那等於也就會對 RMSE 進行最佳化。」（03:32–04:00）

📝 **符號與可微性提醒**：
- 統計教科書常見殘差寫法為 $e_i = y_i - \hat{y}_i$，本投影片統一寫作 $\hat{y}_i - y_i$。因 MSE／RMSE 有平方（MAE／MAPE 有絕對值），正負號不影響指標值；但若題目要求寫出「有號殘差」，請依投影片採 $\hat{y}_i - y_i$。
- $\text{RMSE} = \sqrt{\text{MSE}}$ 是 $\text{MSE} \ge 0$ 的嚴格遞增函數，故 $\arg\min \text{RMSE} = \arg\min \text{MSE}$。嚴格來說 $\sqrt{u}$ 在 $u=0$（完全配適）處導數不存在，但實務最佳化一律直接最小化平滑可微的 **MSE**，因此投影片與比較表將 RMSE 標記為 `Differentiable: Yes`。

### 重要特性（04:12–07:24）

- **對大誤差施加重罰（Heavy penalty on large errors） $\Rightarrow$ 對離群值不穩健（Not robust for outliers）**：
  - 因誤差經過平方，大誤差會被急劇放大，整條迴歸線會被離群值嚴重拉偏。
  - 老師舉例（04:45–05:36）：醫院記錄體溫時將 $36.3^\circ\text{C}$ 漏點小數點誤記為 $363^\circ\text{C}$（需靠 domain know-how 移除），或將 $36^\circ\text{C}$ 誤記為 $39^\circ\text{C}$（較難察覺，仍會拉偏迴歸線）。
- **最小化 MSE 的方法**：**LS（Least Squares）** 或 **OLS（Ordinary Least Squares，普通最小平方法）**。
  - 線性模型：對參數微分並令其為 $0$，可直接解閉式解（normal equations，06:18–06:27）。
  - 非線性模型：利用**梯度下降法（Gradient Descent）**迭代最佳化（06:29–06:38）。
- **可微分（Differentiable for optimization）**：平方項平滑，利於以微分進行最佳化。
- **尺度相依（Scale-dependent）**：單位與原目標值 $y$ 相同（RMSE 與 $y$ 同單位；MSE 為 $y$ 單位的平方），**無法用來比較不同尺度或單位的預測問題**（如預測身高 cm vs. 預測體重 kg，07:05–07:21）。
- **值域與方向**： $[0, \infty)$，**望小（ $\searrow$，越小越好）**。

📝 **口誤註明**：老師於 03:22 口誤將 MSE 念成「Root Mean Square Error 叫 MSE」，並於 06:43 口誤稱 RMSE 為「Scale Independent」，皆隨即於 03:42 與 07:16 自行更正；作答請以投影片為準（MSE＝均方誤差、RMSE＝均方根誤差、兩者皆為 **Scale-dependent**）。

📝 **推導補充（單變數 OLS 閉式解與常數模型最佳解）**：
1. **常數模型 $\hat{y}_i = c$ 最小化 MSE**：
   $$\frac{d}{dc}\left[\frac{1}{n}\sum_{i=1}^{n}(c - y_i)^2\right] = \frac{2}{n}\sum_{i=1}^{n}(c - y_i) = 0 \implies c^* = \frac{1}{n}\sum_{i=1}^{n}y_i = \bar{y}$$
   亦即最小化 MSE 的最佳常數預測值為**算術平均數 $\bar{y}$**（極易受離群值拉動）。
2. **單變數線性迴歸 $\hat{y}_i = m x_i + b$ 最小化 MSE**：令對 $b$ 與 $m$ 的偏微分皆為 $0$：
   $$\frac{\partial \text{MSE}}{\partial b} = \frac{2}{n}\sum_{i=1}^{n}(m x_i + b - y_i) = 0 \implies b = \bar{y} - m\bar{x}$$
   $$\frac{\partial \text{MSE}}{\partial m} = \frac{2}{n}\sum_{i=1}^{n} x_i(m x_i + b - y_i) = 0 \implies m = \frac{\sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n}(x_i - \bar{x})^2}$$

---

## 3. Mean Absolute Error（MAE，平均絕對誤差）（p.4）｜影片 07:30–09:45

![p.4 Mean Absolute Error (MAE)](img/perf_reg/p04.png)

### 公式定義（07:31–07:47）

$$\text{MAE} = \frac{1}{n}\sum_{i=1}^{n}\lvert \hat{y}_i - y_i \rvert$$

### 重要特性（07:50–09:45）

- **更容易解讀（Easier to interpret）**：直接代表平均絕對誤差量且與 $y$ 同單位（如預測身高平均誤差 3 公分，直觀好懂，07:52–08:04）。
- **對離群值更穩健（More robust to outliers）**：未對誤差取平方，離群值雖仍會造成少許偏移，但遠不如 MSE／RMSE 劇烈（08:04–08:15）。
- **分段可微（Piecewisely differentiable）**：
  - 以 $y = \lvert x \rvert$ 為例（08:35–09:07），在 $x > 0$（導數 $+1$）與 $x < 0$（導數 $-1$）皆可微，唯獨在尖點 $x = 0$ 處不可微。
  - 仍可用梯度下降（或次梯度法）進行最佳化，但難以像 OLS 一樣「令微分等於 $0$」直接推導閉式解（09:11–09:26）。
- **尺度相依（Scale-dependent）**：無法跨單位／跨尺度比較（如身高 vs. 體重）。
  - 📝 **口誤更正**：影片 09:29 老師口誤說成「Scale Independent」，但下一句緊接著解釋「預測人的身高和預測人的體重，兩件事情沒辦法拿過來相比」（09:31–09:34），且投影片 p.4 與 p.8 均明確寫為 **`Scale-dependent`**，考試請務必答 **Scale-dependent**！
- **值域與方向**： $[0, \infty)$，**望小（ $\searrow$）**。

📝 **推導與算例補充（為何 MAE 抗離群值？與 RMSE 的數學關係）**：
1. **常數模型 $\hat{y}_i = c$ 最小化 MAE**：
   $$\frac{d}{dc}\sum_{i=1}^{n}\lvert c - y_i \rvert = \sum_{y_i < c}(+1) + \sum_{y_i > c}(-1) = 0$$
   當小於 $c$ 與大於 $c$ 的資料筆數相等時達最小值，故最佳解 $c^*$ 為**中位數（Median）**。
2. **離群值數值比較（以老師體溫案例驗證）**：
   - 設 5 筆體溫記錄（含 1 筆誤記離群值）： $y = [36, 36, 36.5, 37, 363]$。
   - 最小化 MSE 的常數預測為平均數 $\bar{y} = 101.70^\circ\text{C}$（嚴重失真）；最小化 MAE 的常數預測為中位數 $36.50^\circ\text{C}$（完全不受 $363$ 影響）。
   - 若比較誤差向量：正常誤差 $[1, -1, 1, -1, 0]$ 之 $\text{RMSE} = \sqrt{0.8} \approx 0.8944$、 $\text{MAE} = 0.8000$；將最後一筆改為離群誤差 $10$（ $[1, -1, 1, -1, 10]$）後：
     - $\text{MSE} = \frac{1+1+1+1+100}{5} = 20.8$， $\text{RMSE} = \sqrt{20.8} \approx 4.5607$（暴增為 **5.10 倍**）；
     - $\text{MAE} = \frac{1+1+1+1+10}{5} = 2.8000$（僅增為 **3.50 倍**）。
3. **不等式關係（柯西-施瓦茨不等式）**：恆有 $\text{MAE} \le \text{RMSE} \le \sqrt{n}\,\text{MAE}$；等號 $\text{MAE} = \text{RMSE}$ 僅在所有 $\lvert \hat{y}_i - y_i \rvert$ 完全相等時成立。誤差越不均勻（存在大離群誤差）， $\text{RMSE}$ 超出 $\text{MAE}$ 越多。

---

## 4. Mean Absolute Percentage Error（MAPE，平均絕對百分比誤差）（p.5）｜影片 09:49–14:09

![p.5 Mean Absolute Percentage Error (MAPE)](img/perf_reg/p05.png)

### 公式定義（09:51–10:16）

$$\text{MAPE} = \frac{1}{n}\sum_{i=1}^{n}\left\lvert \frac{\hat{y}_i - y_i}{y_i} \right\rvert$$

📝 **格式提醒**：部分教科書會再乘上 $100\%$ 以百分比表示（如 $12\%$）；張老師投影片 p.5 與 p.8 **未乘 $100\%$**，直接輸出比例值（如 $0.12$）。作答時請依投影片公式計算，必要時可同時註明百分比（例如 `0.12（即 12%）`）。

### 重要特性（10:21–14:09）

- **目標值為 $0$ 時無定義（Undefined when target is zero）**：
  - 當任一 $y_i = 0$，分母為 $0$，MAPE 爆掉（無定義／趨近無窮大，11:48–11:56）。
  - **目標值趨近 $0$ 時極度不穩定（Unstable when target is close to zero）**：微小誤差除以極小的 $y_i$ 仍會產生極大數值（12:00–12:05）。
  - **老師的實務案例（12:47–13:21）**：
    - **不適合**：預測**合歡山氣溫**（氣溫可能降至 $0^\circ\text{C}$ 或接近 $0$）。
    - **適合**：預測**股票指數**（恆為正數且不會掉到 $0$）。
- **分段可微（Piecewisely differentiable）**：含絕對值，在 $\hat{y}_i = y_i$ 處不可微（13:28–13:38）。
- **尺度無關（Scale-independent）**：分子分母同單位相消，為無單位的相對比例，**可用於比較不同尺度／單位的預測問題**（如身高 vs. 體重，13:40–14:02）。
- **值域與方向**： $[0, \infty)$，**望小（ $\searrow$）**。
  - $\text{MAPE} = 0$：Perfect fit（每一筆皆滿足 $\hat{y}_i = y_i$，11:06–11:15）。
  - $\text{MAPE} = 1$（即 $100\%$）：例如 zero model（ $\hat{y}_i = 0$）或預測值皆為真實值兩倍（ $\hat{y}_i = 2y_i$，11:17–11:38）。
  - **無上界**：當預測誤差大於真實值（或 $y_i$ 極小）時，MAPE 可大於 $1$ 甚至趨近 $\infty$。

📝 **影片勘誤就地註明**：錄影時老師原投影片誤寫 MAPE 範圍為 $[0, 1]$ 且誤把 0 與 1 的意義顛倒；老師先於 10:57 更正 $0$ 才是 perfect fit，再於 12:15–12:39 自行發現並更正：「最小值是 0……最大值可以很大，不是介於 0 和 1 中間」，現行投影片（p.5、p.8）已修正為 **`[0, ∞)`**。

📝 **延伸補充（尺度不變性的細微限制）**：
- MAPE 滿足**乘法尺度不變性**（ $y_i \to c y_i, \hat{y}_i \to c\hat{y}_i$， $c > 0$，例如公分換公尺或台幣換美金，MAPE 不變），但**不滿足平移不變性**（ $y_i \to y_i + b$，例如攝氏換克氏溫標，MAPE 會改變）。
- 若要避開 $y_i = 0$ 造成除以零或高估／低估不對稱問題，實務文獻中常見改良版 **SMAPE**（Symmetric MAPE）： $\frac{1}{n}\sum_{i=1}^{n}\frac{\lvert \hat{y}_i - y_i \rvert}{(\lvert y_i \rvert + \lvert \hat{y}_i \rvert)/2}$（非本投影片內容，僅作延伸認識）。

---

## 5. R Squared（ $R^2$，判定係數）（p.6）｜影片 14:13–18:13

![p.6 R Squared (Coefficient of Determination)](img/perf_reg/p06.png)

### 公式定義（14:16–15:16）

$$R^2 = 1 - \frac{\text{RSS}}{\text{TSS}} = 1 - \frac{\sum_{i=1}^{n}(\hat{y}_i - y_i)^2}{\sum_{i=1}^{n}(\mu_y - y_i)^2}$$

- **$\text{RSS}$（Residual Sum of Squares，殘差平方和）**： $\sum_{i=1}^{n}(\hat{y}_i - y_i)^2 = n \cdot \text{MSE}$，代表**擬合模型（fitted model）所造成的誤差平方和**（圖中紅線對應誤差）。
- **$\text{TSS}$（Total Sum of Squares，總平方和）**： $\sum_{i=1}^{n}(\mu_y - y_i)^2$，其中 $\mu_y = \frac{1}{n}\sum_{i=1}^{n}y_i$ 為目標值平均數，代表**簡單平均模型（simple mean model，永遠猜平均值 $\mu_y$，圖中綠線）所造成的誤差平方和**。

### 重要特性與數值解讀（15:20–18:13）

- **值域與意義**：**通常介於 $[0, 1]$，但可能為負數**（Usually between $0$ and $1$, but could be negative）：
  - **$R^2 = 1$** $\Rightarrow$ **Perfect fit**（ $\text{RSS} = 0$，所有點都落在預測線上）。
  - **$R^2 = 0$** $\Rightarrow$ **As good as a simple mean model**（ $\text{RSS} = \text{TSS}$，表現和永遠只預測平均值 $\mu_y$ 的最笨模型一樣）。
  - **$R^2 < 0$（Negative）** $\Rightarrow$ **Worse than a simple mean model**（ $\text{RSS} > \text{TSS}$，預測比直接猜平均值還差）。
- **為何會出現負的 $R^2$？**（16:43–17:16，高機率觀念考題！）
  - > 老師：「通常在訓練資料裡面是不可能發生，因為你最差的情況就是預測它是等於 $\mu_y$，這個叫 simple mean model……但是在測試資料的時候，你就很難保證它一定不發生。」（16:46–17:01）
  - **考題作答範本 📝**：在訓練資料上，只要迴歸模型包含常數項（截距）並以最小化 RSS（OLS）配適，模型最差也能退化為常數模型 $\hat{y}_i = \mu_y$，故必有 $\text{RSS} \le \text{TSS}$，保證 $0 \le R^2 \le 1$；但在**測試資料**上（或模型不含截距、非線性模型、過度配適／外推錯誤），模型預測誤差 $\text{RSS}$ 可能大於以測試集均值計算的 $\text{TSS}$，此時 $R^2 = 1 - \frac{\text{RSS}}{\text{TSS}} < 0$。
- **常見領域**：統計學（statistics）與計量經濟學（econometrics）（17:18–17:21）。
- **尺度無關且可微（Scale-independent, differentiable）**：分子分母皆為平方誤差，單位相消（且同時具備乘法與平移不變性）；對預測值平滑可微（17:24–17:28）。
- **方向性**：**望大（ $\nearrow$，越大越好）**——與前面誤差類指標（RMSE、MAE、MAPE、MTSE 皆為望小 $\searrow$）相反（17:31–18:13）。

📝 **推導與算例補充（ $R^2$ 性質、負 $R^2$ 算例與 Adjusted $R^2$）**：
1. **為何含截距的 OLS 在訓練集上保證 $0 \le R^2 \le 1$？**
   將總離差拆解為 $(y_i - \mu_y) = (y_i - \hat{y}_i) + (\hat{y}_i - \mu_y)$ 並平方加總：
   $$\sum_{i=1}^{n}(y_i - \mu_y)^2 = \sum_{i=1}^{n}(y_i - \hat{y}_i)^2 + \sum_{i=1}^{n}(\hat{y}_i - \mu_y)^2 + 2\sum_{i=1}^{n}(y_i - \hat{y}_i)(\hat{y}_i - \mu_y)$$
   由含截距 OLS 的正規方程式（ $\sum(y_i - \hat{y}_i) = 0$ 且殘差與 $\hat{y}_i$ 正交 $\sum(y_i - \hat{y}_i)\hat{y}_i = 0$），交叉項恆為 $0$，得經典平方和分解：
   $$\text{TSS} = \text{RSS} + \text{ESS}, \quad \text{其中 } \text{ESS} = \sum_{i=1}^{n}(\hat{y}_i - \mu_y)^2 \ge 0$$
   因此 $R^2 = 1 - \frac{\text{RSS}}{\text{TSS}} = \frac{\text{ESS}}{\text{TSS}} \in [0, 1]$，且此時 $R^2$ 恰好等於 $y$ 與 $\hat{y}$ 的皮爾森相關係數平方 $r_{y, \hat{y}}^2$。
2. **測試集出現負 $R^2$ 的驗算算例**：
   - 設測試集 $y = [2, 4, 6, 8]$，平均值 $\mu_y = 5$，則 $\text{TSS} = (5-2)^2 + (5-4)^2 + (5-6)^2 + (5-8)^2 = 9 + 1 + 1 + 9 = 20$。
   - 若某偏差模型的預測值為 $\hat{y} = [6, 6, 4, 4]$（趨勢與真實值相反），則殘差 $\hat{y}_i - y_i = [4, 2, -2, -4]$， $\text{RSS} = 16 + 4 + 4 + 16 = 40$。
   - 算得 $R^2 = 1 - \frac{40}{20} = 1 - 2 = -1 < 0$，表示該模型在測試集上比直接猜平均值 $5$ 還差。
3. **延伸概念（Adjusted $R^2$，調整後判定係數）**：在多變數訓練集加入任何無關特徵都不會使 $\text{RSS}$ 增加，導致 $R^2$ 單調不減；統計實務會使用 $R_{\text{adj}}^2 = 1 - \frac{\text{RSS}/(n - p - 1)}{\text{TSS}/(n - 1)}$（ $p$ 為特徵數）對模型複雜度進行懲罰（本公式非投影片內容，僅供補充）。

---

## 6. Mean Total Squared Error（MTSE，平均總平方誤差）（p.7）｜影片 18:18–22:18

![p.7 Mean Total Squared Error (MTSE)](img/perf_reg/p07.png)

> 📝 **投影片插圖就地更正**：p.7 右側配圖直接沿用了 p.3–p.5 的舊圖，圖中橘色誤差線段**仍畫成平行於 $y$ 軸的垂直線**；實際上 MTSE 定義的 $r_i$ 應為各藍點到紅線 $L$ 的**垂直於直線 $L$ 的最短距離（正交投影線段）**（與老師在 19:00–19:16 的口頭說明一致）。若考試要求作圖比較 OLS 與 TLS，請務必將 TLS 的誤差線畫成**垂直於直線 $L$**！

### 公式定義（18:24–19:52）

- **動機**：OLS 僅量測平行於 $y$ 軸的誤差，對 $x$ 與 $y$ 並不對稱；MTSE 改採各點到模型直線 $L$ 的**歐氏最短（垂直）距離**，不偏向 $x$ 或 $y$ 軸（18:49–19:16）。
- **第 $i$ 點的殘差（Residual）**：
  $$r_i = \text{shortest distance of } (x_i, y_i) \text{ to } L$$
- **平均總平方誤差（MTSE）**：
  $$\text{MTSE} = \frac{1}{n}\sum_{i=1}^{n} r_i^2$$

📝 **點到直線距離公式補充（老師於 19:28–19:39 口頭提及「國中學過的公式」但未寫出）**：
- 若直線寫作一般式 $L: ax + by + c = 0$：
  $$r_i = \frac{\lvert a x_i + b y_i + c \rvert}{\sqrt{a^2 + b^2}}, \qquad r_i^2 = \frac{(a x_i + b y_i + c)^2}{a^2 + b^2}$$
- 若直線寫作斜截式 $y = mx + k$（即 $mx - y + k = 0$）：
  $$r_i = \frac{\lvert m x_i - y_i + k \rvert}{\sqrt{m^2 + 1}}, \qquad r_i^2 = \frac{(m x_i - y_i + k)^2}{m^2 + 1} = \frac{(\hat{y}_i - y_i)^2}{m^2 + 1}$$
  由上式可見：對同一條直線 $y = mx + k$，恆有 $\text{MTSE} = \frac{\text{MSE}}{m^2 + 1}$；且因為平方消除了絕對值（分母 $m^2 + 1 \ge 1 > 0$），**MTSE 對參數處處平滑可微**。

### 重要特性（19:57–22:18）

- **主要應用於線性幾何擬合（line / plane / hyperplane fit）**：
  - 適用於二維直線、三維平面、高維超平面；**較不用於多項式擬合（polynomial fitting）**，因求「點到曲線最短距離」的解析式非常複雜、不易計算（19:57–20:59）。
- **對接近垂直的直線 $L$ 更穩健（More robust for vertical $L$）**：
  - 當資料點分布接近垂直方向時，直線斜率微幅變動就會讓 OLS 的 $y$ 軸垂直距離劇烈放大、極為敏感；而 MTSE 計算的是點到直線的垂直最短距離，因此非常穩定（21:04–21:44）。
- **最小化 MTSE 的方法**：**TLS（Total Least Squares，總最小平方法）**。
  - **典型解法**：**PCA（Principal Component Analysis，主成分分析）**（21:49–22:18）。老師提醒：雖 MTSE 本身可微，但用 PCA 求解時不需做梯度迭代，而是直接用主成分／特徵分解的思路一次求解。
- **尺度相依且可微（Scale-dependent, differentiable）**；值域 $[0, \infty)$，**望小（ $\searrow$）**。
  - 📝 **補充**：MTSE 比 OLS 更依賴尺度——OLS 若僅縮放 $x$ 的單位，預測值 $\hat{y}$ 不變；但 TLS 同時計入 $x$ 與 $y$ 兩軸的幾何正交距離，改變 $x$ 或 $y$ 任一軸的單位都會改變垂直方向與最佳擬合線。

📝 **推導與算例補充（為何 PCA 能解 TLS？OLS vs. TLS 數值對照）**：
1. **PCA 解 TLS 的完整推導**：
   將資料點寫成向量 $\mathbf{z}_i = (x_i, y_i)^\top$，直線表為單位法向量形式 $\mathbf{w}^\top \mathbf{z} + c = 0$（限制 $\lVert \mathbf{w} \rVert_2 = 1$），則點到直線距離平方即為 $r_i^2 = (\mathbf{w}^\top \mathbf{z}_i + c)^2$。欲解：
   $$\min_{\lVert \mathbf{w} \rVert_2 = 1,\, c}\ \frac{1}{n}\sum_{i=1}^{n}(\mathbf{w}^\top \mathbf{z}_i + c)^2$$
   - 對 $c$ 偏微並令為 $0$： $\frac{2}{n}\sum_{i=1}^{n}(\mathbf{w}^\top \mathbf{z}_i + c) = 0 \implies c^* = -\mathbf{w}^\top \bar{\mathbf{z}}$（最佳直線必通過資料質心 $\bar{\mathbf{z}} = (\bar{x}, \bar{y})^\top$）。
   - 代回目標函數，令共變異數矩陣 $\mathbf{S} = \frac{1}{n}\sum_{i=1}^{n}(\mathbf{z}_i - \bar{\mathbf{z}})(\mathbf{z}_i - \bar{\mathbf{z}})^\top$，問題化為：
     $$\min_{\lVert \mathbf{w} \rVert_2 = 1}\ \mathbf{w}^\top \mathbf{S} \mathbf{w}$$
   - 由瑞利商（Rayleigh quotient）性質，最佳法向量 $\mathbf{w}^*$ 即為 $\mathbf{S}$ 的**最小特徵值 $\lambda_{\min}$ 對應的特徵向量**，直線方向即為**最大特徵值 $\lambda_{\max}$ 對應的第一主成分（PC1）**，且最小 MTSE 恰好等於 $\lambda_{\min}$！
2. **手算對照算例（4 點 OLS vs. TLS）**：
   設 4 筆資料點為 $(1, 1), (2, 4), (4, 2), (5, 5)$，質心 $(\bar{x}, \bar{y}) = (3, 3)$，去中心化座標為 $(-2,-2), (-1,1), (1,-1), (2,2)$。
   - 共變異數矩陣：
     $$\mathbf{S} = \frac{1}{4}\begin{bmatrix} 4+1+1+4 & 4-1-1+4 \\ 4-1-1+4 & 4+1+1+4 \end{bmatrix} = \begin{bmatrix} 2.5 & 1.5 \\ 1.5 & 2.5 \end{bmatrix}$$
   - **OLS 解**：斜率 $m_{\text{OLS}} = \frac{S_{xy}}{S_{xx}} = \frac{1.5}{2.5} = 0.6$，截距 $b_{\text{OLS}} = 3 - 0.6(3) = 1.2$，得 $\hat{y} = 0.6x + 1.2$。
     - $\text{MSE}_{\text{OLS}} = 1.6000$， $\text{MTSE}_{\text{OLS}} = \frac{1.6}{0.6^2 + 1} = \frac{20}{17} \approx 1.1765$。
   - **TLS（PCA）解**： $\mathbf{S}$ 的特徵值為 $\lambda_1 = 2.5 + 1.5 = 4$（特徵向量 $\frac{1}{\sqrt{2}}(1, 1)^\top$）、 $\lambda_2 = 2.5 - 1.5 = 1$（法向量 $\frac{1}{\sqrt{2}}(1, -1)^\top$）。
     - 最佳 TLS 直線過 $(3, 3)$ 且法向量 $(1, -1)$，即 $x - y = 0$（ $y = x$）。
     - $\text{MTSE}_{\text{TLS}} = \frac{1}{4}\left(0 + \frac{4}{2} + \frac{4}{2} + 0\right) = 1.0000 = \lambda_{\min}$（優於 OLS 的 $1.1765$）；但若改算垂直誤差則 $\text{MSE}_{\text{TLS}} = 2.0000$（大於 OLS 的 $1.6000$）。
3. **接近垂直直線的穩健性驗證**：
   設 4 筆近乎垂直的點 $(1.00, 0), (1.01, 1), (0.99, 2), (1.00, 3)$：
   - **OLS** 算得 $\hat{y} = -50x + 51.5$（斜率高達 $-50$，且只要將 $1.01$ 與 $0.99$ 互換，斜率就劇烈翻轉為 $+50$！）， $\text{MSE} = 1.125$。
   - **TLS（PCA）** 第一主成分方向向量為 $(-0.0020, 1.0000)^\top$，近乎精準貼合垂直線 $x = 1$， $\text{MTSE} = 0.000045$，表現極度穩定。

---

## 7. Comparison Table（綜合比較表）（p.8）🔇｜影片未講解（22:24–22:48 預告補增）

![p.8 Comparison Table](img/perf_reg/p08.png)

> 老師於結尾預告：「我可能後續會在這裡、投影片的那邊加上一個表，把這幾個 Performance Index 全部列出來，說明哪些是 Totally Differentiable、哪些是 Piecewise Differentiable、哪些是 Scale Independent、哪些是 Scale Dependent、哪些是望大、哪些是望小，讓各位一目瞭然。」（22:25–22:48）

### 五大迴歸指標總比較表（依 p.8 原表整理）

| 效能指標與公式 | 值域（Range） | 方向（ $\searrow$ 望小／ $\nearrow$ 望大） | 可微性（Differentiable） | 尺度（Scale） |
|---|---|---|---|---|
| $\text{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(\hat{y}_i - y_i)^2}$ | $[0, \infty)$ | $\searrow$（望小） | Yes | Dependent |
| $\text{MAE} = \frac{1}{n}\sum_{i=1}^{n}\lvert \hat{y}_i - y_i \rvert$ | $[0, \infty)$ | $\searrow$（望小） | Piecewise | Dependent |
| $\text{MAPE} = \frac{1}{n}\sum_{i=1}^{n}\left\lvert \frac{\hat{y}_i - y_i}{y_i} \right\rvert$ | $[0, \infty)$ | $\searrow$（望小） | Piecewise | Independent |
| $\text{MTSE} = \frac{1}{n}\sum_{i=1}^{n} r_i^2$（ $r_i$：點到模型最短距離） | $[0, \infty)$ | $\searrow$（望小） | Yes | Dependent |
| $R^2 = 1 - \frac{\text{RSS}}{\text{TSS}} = 1 - \frac{\sum_{i=1}^{n}(\hat{y}_i - y_i)^2}{\sum_{i=1}^{n}(\mu_y - y_i)^2}$ | Usually $[0, 1]$, but could be negative | $\nearrow$（望大） | Yes | Independent |

📝 **快速記憶口訣**：
- **望大（ $\nearrow$）**：只有 **$R^2$**；其餘 4 個誤差指標全部**望小（ $\searrow$）**。
- **Piecewise 可微**：凡公式帶**絕對值**的皆是（**MAE、MAPE**）；帶**平方**的皆標 **Yes**（**RMSE、MTSE、 $R^2$**）。
- **Scale-independent（可跨單位比較）**：凡分子分母有**相除消去單位**的皆是（**MAPE、 $R^2$**）；其餘 3 個皆為 **Scale-dependent**。

### 📝 完整手算綜合算例（同一資料集一次驗算全部 5 個指標）

**題目**：給定 5 筆訓練資料 $(x_i, y_i)$： $(1, 5), (2, 10), (3, 10), (4, 20), (5, 20)$，其 OLS 線性迴歸模型為 $L: \hat{y} = 4x + 1$。請求出 MSE、RMSE、MAE、MAPE、 $R^2$，以及點到直線 $L$ 的 MTSE。

**步驟 1：驗算 OLS 直線與逐點表格**

- 平均值： $\bar{x} = 3$， $\mu_y = \bar{y} = \frac{5+10+10+20+20}{5} = 13$。
- 確認 OLS 係數： $S_{xx} = (-2)^2+(-1)^2+0^2+1^2+2^2 = 10$， $S_{xy} = (-2)(-8)+(-1)(-3)+0+(1)(7)+(2)(7) = 40$ $\implies m = \frac{40}{10} = 4$， $b = 13 - 4(3) = 1$（故 $\hat{y} = 4x + 1$ 確為 OLS 解）。

| $i$ | $x_i$ | $y_i$ | $\hat{y}_i = 4x_i+1$ | 殘差 $\hat{y}_i - y_i$ | $(\hat{y}_i - y_i)^2$ | $\lvert \hat{y}_i - y_i \rvert$ | $\left\lvert \frac{\hat{y}_i - y_i}{y_i} \right\rvert$ | $(\mu_y - y_i)^2$ |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 5 | 5 | $0$ | $0$ | $0$ | $0/5 = 0.00$ | $(13-5)^2 = 64$ |
| 2 | 2 | 10 | 9 | $-1$ | $1$ | $1$ | $1/10 = 0.10$ | $(13-10)^2 = 9$ |
| 3 | 3 | 10 | 13 | $+3$ | $9$ | $3$ | $3/10 = 0.30$ | $(13-10)^2 = 9$ |
| 4 | 4 | 20 | 17 | $-3$ | $9$ | $3$ | $3/20 = 0.15$ | $(13-20)^2 = 49$ |
| 5 | 5 | 20 | 21 | $+1$ | $1$ | $1$ | $1/20 = 0.05$ | $(13-20)^2 = 49$ |
| **加總** | — | $65$ | $65$ | $0$ | $\text{RSS} = 20$ | $8$ | $0.60$ | $\text{TSS} = 180$ |

**步驟 2：代入五大指標公式**

1. **MSE 與 RMSE**：
   $$\text{MSE} = \frac{20}{5} = 4, \qquad \text{RMSE} = \sqrt{4} = 2$$
2. **MAE**：
   $$\text{MAE} = \frac{8}{5} = 1.6$$
   （可見 $\text{RMSE} = 2 > \text{MAE} = 1.6$，因較大誤差 $\pm 3$ 在平方下權重較重。）
3. **MAPE**：
   $$\text{MAPE} = \frac{0.60}{5} = 0.12 \quad (\text{即 } 12\%)$$
4. **$R^2$**：
   $$R^2 = 1 - \frac{\text{RSS}}{\text{TSS}} = 1 - \frac{20}{180} = 1 - \frac{1}{9} = \frac{8}{9} \approx 0.8889$$
   （檢核： $\text{ESS} = \sum(\hat{y}_i - 13)^2 = 64+16+0+16+64 = 160$，確實滿足 $\text{ESS} + \text{RSS} = 160 + 20 = 180 = \text{TSS}$，且 $R^2 = \frac{160}{180} = \frac{8}{9}$。）
5. **MTSE（以直線 $L: 4x - y + 1 = 0$ 計算）**：
   每點到直線 $L$ 的距離平方為 $r_i^2 = \frac{(4x_i - y_i + 1)^2}{4^2 + (-1)^2} = \frac{(\hat{y}_i - y_i)^2}{17}$，故：
   $$\text{MTSE} = \frac{1}{5}\sum_{i=1}^{5} r_i^2 = \frac{\text{MSE}}{17} = \frac{4}{17} \approx 0.2353$$
6. **尺度不變性檢核**：若將所有 $y_i$ 與 $\hat{y}_i$ 同乘 $10$ 倍，則 $\text{RMSE} \to 20$、 $\text{MAE} \to 16$（隨尺度放大 $10$ 倍），而 $\text{MAPE} = 0.12$ 與 $R^2 = \frac{8}{9}$ **維持完全不變**。

---

## 8. 參考資料與課堂總結（p.9）｜影片 22:24–23:41

- **參考文章**：*A Comprehensive Overview of Regression Evaluation Metrics*（NVIDIA Developer Blog）
  - `https://developer.nvidia.com/blog/a-comprehensive-overview-of-regression-evaluation-metrics/`
- **課堂總結（22:53–23:41）**：
  - 迴歸誤差指標不只這五種，實務上沒有單一指標適用於所有情境。
  - 若使用梯度下降法（Gradient Descent），只要目標效能指標**可微分（或分段可微）**就能進行最佳化；實務的核心在於**依應用需求挑選或自行設計合適的效能指標並對其最佳化**。
