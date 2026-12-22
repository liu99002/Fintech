# Quadratic Classifiers（二次分類器，QC）筆記

> 來源：`quadratic classifiers.pptx`（共 15 頁）＋ `quadratic classifiers.srt`（影片約 32:13）
> 講者：張智星教授（J.-S. Roger Jang，台大資工系 MIR Lab）｜10/14 課前預習影片（往年實體課堂錄影）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🎤 | 老師在影片中親口說會考 |
| ⚪ | 老師明確說不考（此處指多維高斯 PDF 公式不強迫背誦） |
| 🔇 | 投影片有，但影片中沒有講解 |
| 📝 | 補充的推導、驗算過的算例、課後題解答或勘誤，非投影片原文 |

> ⚠️ **錄影性質與考試範圍提醒**：本影片為**往年的實體上課錄影**（片中多次提到「上次小考考過」「今天 Quiz 會考」「今天最後一節會講 cross validation」「這個禮拜的作業」與「期中考」），屬於本學期 10/14 的課前預習影片。影片內的「今天 Quiz」「期中考」皆指**錄影當年**的進度；**本學期實際考試範圍請以今年課堂老師公布為準**。不過依張老師一貫的出題原則（「只要是數學都是容易考的東西」），本單元共標有 **6 個 `Quiz!` 標籤**且數學性極強，建議全部當作核心考點熟讀。

---

## 🔴 考點總覽

★★★ = 有 `Quiz!` 標記且老師親口說會考；★★ = 僅有 `Quiz!` 標記（或老師說可能考）；★ = 無標記，但為其他考點的必備基礎或延伸練習；⚪ = 老師明確說不考。

| 優先 | 投影片 | 要會什麼 | 老師原話（影片時間） |
|---|---|---|---|
| ★★★ | p.4（標籤 1：PDF 公式旁）🔴🎤 | 默寫 1D 高斯 PDF 公式 $f(x; \mu, \sigma^2)$（含前方常數與指數項） | 「這上次我們小考有考過……所以這一題就是期中考你一定還會再碰到它，我保證因為這個東西太重要了，你就把它背起來就對了」（04:08–04:31） |
| ★★ | p.4（標籤 2：MLE 公式旁）🔴 | 寫出 1D 高斯參數 $\hat{\mu}, \hat{\sigma}^2$ 的 MLE 公式（sample mean / sample variance），並知道分母有時用 $n-1$ | 有獨立 `Quiz!` 標籤，與標籤 1 同頁；老師講解公式並補充 $n-1$ 差異（04:43–05:24） |
| ★★★ | p.7（標題旁）🔴🎤 | 完整描述 QC 的 Training stage 與 Test stage 決策式 $\widehat{C} = \arg\max_C \Pr(C)\cdot pdf_C(\mathbf{x})$，**必寫 Prior $\Pr(C)$** 並能解釋原因 | 「喔這個 Quiz，我們今天會考這一題……我們考試的時候你這個千萬不要忘掉，這個叫 prior……記得要把 prior 寫上去才是正確的答案」（08:18、09:32–09:45、13:52–14:28） |
| ★★★ | p.8（子條列旁）🔴🎤 | 回答為何叫「二次分類器」：兩類高斯 PDF 相等所決定的決策邊界為二次曲線／二次超曲面（橢圓、雙曲線、拋物線等），並能自行證明 | 「好，那這也是我們今天 Quiz 會考的，它為什麼叫 quadratic？因為它的 decision boundary 是一條二次曲線……證明並不難，各位可能可以試著證明看看」（15:26–15:58） |
| ★★★ | p.13（標題旁）🔴🎤 | 列舉 QC 的優點（至少 1 項）與缺點（至少 1 項），懂 uni-modal vs bi-modal／multi-modal 差異及 $\Sigma^{-1}$ 可能不存在 | 「我們來看看 quadratic classifier 它的優點跟缺點喔，這是我們今天 Quiz 要考的，你只要寫一個優點一個缺點就可以」（22:11–26:08） |
| ★★★ | p.14（標題旁）🔴🎤 | 說出兩種簡化 QC 的方式（diagonal 與 $\sigma^2 I$）、**三種 $\Sigma$ 對應的 2D 等高線幾何形狀**，以及 diagonal $\Sigma$ 等價於 Naïve Bayes 分類器（與證明） | 「所以這也是我們今天 Quiz 要考的，如果 $\Sigma$ 等於 full，你就會出現一個歪歪扭扭的橢圓形；diagonal……和座標軸互相平行； $\sigma^2 I$……正圓」（30:18–31:56） |
| ★ | p.6 | 看懂 2D 對角與完整共變異數矩陣對應的等高線方向與峰值高度（為 p.14 考點基礎） | 講解 2D 高斯 PDF 山丘形狀與橢圓等高線（07:44–08:07） |
| ★ | p.15 🔇 | 舉出 2D 與 3D 中會使 $\Sigma$ 不可逆而讓 QC 無法使用的資料集例子，並說明修正方法（延續 p.13、p.14） | 影片未講解（32:13 於 p.14 結束） |
| ⚪ | p.5 ⚪ | 多維高斯 PDF 公式 $g(x; \mu, \Sigma)$ **不考背誦**，但須理解 $\det(\Sigma)$、 $\Sigma^{-1}$ 意義與 $\hat{\Sigma}$ 外積維度（為 p.8/p.13/p.14 基礎） | 「那這 equation 我當然考試就不會考，不強迫各位記下來，但是你碰到這個地方，你就知道說這 $\Sigma$ 是一個矩陣……行列式……反矩陣」（06:15–07:35） |

---

## 1. 複習：PDF 建模與分類架構（p.1–p.3）｜影片 00:03–04:08

> 老師：「quadratic 就是二次的意思，所以可以把它翻成中文叫二次分類器……這個 quadratic classifiers 完全 based on PDF modeling。」（00:03–00:15）

### 1.1 PDF Modeling（p.2｜00:15–01:50）

- **目標（Goal）**：針對給定的資料集，找出最能描述這群資料分布的**機率密度函數（PDF, probability density function）**。
- **步驟（Steps）**：
  1. 選定一類帶參數的機率密度函數（parameterized PDF）。
  2. 依據樣本資料，透過**最大概似估計（MLE, maximum likelihood estimate）**找出最佳參數。
- **常見的 PDF 家族**：
  - **多維高斯機率密度函數（Multi-dimensional Gaussian PDF）**：本單元核心。
  - **高斯混合模型（GMM, Gaussian mixture models）**：老師表示本堂課可能不會教到，留待日後機器學習課程（01:32–01:44）。

### 1.2 以 PDF 進行分類的流程（p.3｜01:50–04:08）

- **訓練階段（Training stage）**：利用訓練資料中已知的類別標籤，**對每一個類別（for each class）分別做 PDF modeling**（若有 3 類就建出 3 個 PDF）。
- **測試階段（Test stage）**：對測試資料的每一筆樣本，丟進各類別的 PDF 計算機率密度，挑選機率密度最大者所屬類別（p.7 會進一步補上先驗機率 Prior）。
- **常見的 PDF 分類器**：
  - **Quadratic Classifiers（QC）**：每個類別以單一 $n$ 維（ $d$ 維）高斯 PDF 建模。
  - **GMM Classifier**：每個類別以 GMM PDF 建模。
  - 老師口頭補充（03:50）：若以各維度 **1D 高斯 PDF 的乘積**（逐字稿誤辨識為「成績」）去逼近多維高斯 PDF，就會得到 **Naïve Bayes Classifier**（詳見 p.14）。

---

## 2. 一維高斯 PDF 建模與 MLE（p.4）🔴🔴🎤｜影片 04:08–05:38

![p.4 1D Gaussian PDF Modeling](img/quad_clf/p04.png)

> 老師：「這上次我們小考有考過，那我今天本來還想再考這一題的……所以這一題就是期中考你一定還會再碰到它，我保證因為這個東西太重要了，你就把它背起來就對了。」（04:08–04:31）

本頁有 **2 個獨立的 `Quiz!` 標籤**，分別標在兩個公式框右側：

### 2.1 第一個 `Quiz!` 標籤：1D 高斯 PDF 公式 🔴🎤

$$f(x; \mu, \sigma^2) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}$$

- $x \in \mathbb{R}$：單維度純量輸入特徵。
- $\mu$：平均數（mean），決定鐘形曲線中心位置。
- $\sigma^2$：變異數（variance）， $\sigma > 0$ 為標準差，決定曲線寬窄；前方常數 $\frac{1}{\sigma\sqrt{2\pi}}$ 確保總面積積分 $\int_{-\infty}^{\infty} f(x; \mu, \sigma^2)\,dx = 1$。

### 2.2 第二個 `Quiz!` 標籤： $\mu$ 與 $\sigma^2$ 的 MLE 公式 🔴

給定 $n$ 筆一維訓練樣本 $x_1, x_2, \dots, x_n$，參數之 MLE 為：

$$\hat{\mu} = \frac{1}{n}\sum_{i=1}^{n} x_i \qquad \text{（樣本平均數，sample mean）}$$

$$\hat{\sigma}^2 = \frac{1}{n}\sum_{i=1}^{n} (x_i - \hat{\mu})^2 \qquad \text{（MLE 樣本變異數，sample variance）}$$

- 投影片提醒框：`Sometimes n-1 is used instead of n!`（老師於 05:24 表示在統計上有特別意義，但課堂先不管）。

### 📝 補充：1D 高斯 MLE 完整推導、 $n$ 與 $n-1$ 差異、驗算算例

1. **MLE 推導**：假設樣本 $x_1, \dots, x_n$ 獨立同分布（i.i.d.），概似函數與對數概似函數為：
   $$L(\mu, \sigma^2) = \prod_{i=1}^{n} \frac{1}{\sqrt{2\pi\sigma^2}} \exp\!\left(-\frac{(x_i-\mu)^2}{2\sigma^2}\right)$$
   $$\ell(\mu, \sigma^2) = \ln L(\mu, \sigma^2) = -\frac{n}{2}\ln(2\pi) - \frac{n}{2}\ln(\sigma^2) - \frac{1}{2\sigma^2}\sum_{i=1}^{n}(x_i - \mu)^2$$
   - 對 $\mu$ 偏微分並令為 $0$：
     $$\frac{\partial \ell}{\partial \mu} = \frac{1}{\sigma^2}\sum_{i=1}^{n}(x_i - \mu) = 0 \implies \hat{\mu} = \frac{1}{n}\sum_{i=1}^{n} x_i$$
   - 令 $v = \sigma^2$，對 $v$ 偏微分並令為 $0$：
     $$\frac{\partial \ell}{\partial v} = -\frac{n}{2v} + \frac{1}{2v^2}\sum_{i=1}^{n}(x_i - \hat{\mu})^2 = 0 \implies \hat{\sigma}^2 = \frac{1}{n}\sum_{i=1}^{n}(x_i - \hat{\mu})^2$$
2. **為何有時除以 $n-1$（Bessel 校正）？**
   - 計算離差平方和時，以樣本平均 $\hat{\mu}$ 取代未知母體平均 $\mu$，消耗了 1 個自由度，導致 MLE 估計量的期望值為 $\mathbb{E}[\hat{\sigma}^2_{\text{MLE}}] = \frac{n-1}{n}\sigma^2 < \sigma^2$（屬**有偏估計量**，樣本數小時會低估變異數）。
   - 將分母改為 $n-1$ 可得**無偏樣本變異數** $s^2 = \frac{1}{n-1}\sum_{i=1}^n (x_i - \hat{\mu})^2$，滿足 $\mathbb{E}[s^2] = \sigma^2$。當 $n$ 很大時兩者趨於一致。
3. **數值算例（經 Python 驗算）**：設某類別 1D 樣本為 $\{2, 4, 4, 6, 9\}$（ $n = 5$）：
   - $\hat{\mu} = \frac{2+4+4+6+9}{5} = 5.0$
   - 離差平方和： $(-3)^2 + (-1)^2 + (-1)^2 + 1^2 + 4^2 = 9 + 1 + 1 + 1 + 16 = 28$
   - MLE 變異數： $\hat{\sigma}^2 = \frac{28}{5} = 5.6$（ $\hat{\sigma} \approx 2.3664$）；若採無偏估計則 $s^2 = \frac{28}{4} = 7.0$（ $s \approx 2.6458$）。
   - 測試點 $x = 6$ 的機率密度值： $f(6; 5, 5.6) = \frac{1}{\sqrt{5.6}\sqrt{2\pi}} e^{-\frac{(6-5)^2}{2 \times 5.6}} \approx 0.1542$。

---

## 3. 高維高斯 PDF 建模與共變異數矩陣（p.5）⚪｜影片 05:38–07:44

![p.5 D-dim. Gaussian PDF Modeling](img/quad_clf/p05.png)

> 老師：「那這 equation 我當然考試就不會考，不強迫各位記下來，但是你碰到這個地方，你就知道說這 $\Sigma$（原音口誤講成 $\mu$）是一個矩陣喔……這個是行列式……這裡又出現矩陣的反矩陣。」（06:15–06:34）

### 3.1 $d$ 維高斯 PDF 公式 ⚪（不考背誦，但須懂結構）

$$g(\mathbf{x}; \boldsymbol{\mu}, \Sigma) = \frac{1}{(2\pi)^{d/2}\det(\Sigma)^{1/2}} e^{-\frac{1}{2}(\mathbf{x}-\boldsymbol{\mu})^T \Sigma^{-1}(\mathbf{x}-\boldsymbol{\mu})}$$

- 投影片將行列式記為 $\lvert\Sigma\rvert$（在此特別留意 $\lvert\Sigma\rvert = \det(\Sigma)$ 是矩陣行列式而非純量絕對值），且標題用大寫 $D$、公式用小寫 $d$；老師也口頭提醒 $\mathbf{x}, \boldsymbol{\mu}$ 皆為 $d \times 1$ 行向量（05:53）。
- **核心幾何量**：指數中的 $(\mathbf{x}-\boldsymbol{\mu})^T \Sigma^{-1}(\mathbf{x}-\boldsymbol{\mu})$ 即為**馬氏距離平方（squared Mahalanobis distance）**，考慮了各維度變異數與特徵間的相關性。

### 3.2 $\boldsymbol{\mu}$ 與 $\Sigma$ 的 MLE 公式與維度檢查

給定 $n$ 筆 $d$ 維行向量樣本 $\mathbf{x}_1, \dots, \mathbf{x}_n \in \mathbb{R}^{d \times 1}$：

$$\hat{\boldsymbol{\mu}} = \frac{1}{n}\sum_{i=1}^{n} \mathbf{x}_i \in \mathbb{R}^{d \times 1}$$

$$\hat{\Sigma} = \frac{1}{n}\sum_{i=1}^{n} (\mathbf{x}_i - \hat{\boldsymbol{\mu}})(\mathbf{x}_i - \hat{\boldsymbol{\mu}})^T \in \mathbb{R}^{d \times d}$$

- **維度重點（06:54–07:35）**： $(\mathbf{x}_i - \hat{\boldsymbol{\mu}})$ 是 $d \times 1$ 行向量，其轉置 $(\mathbf{x}_i - \hat{\boldsymbol{\mu}})^T$ 是 $1 \times d$ 列向量，兩者做**外積**得到 $d \times d$ 對稱矩陣，全部加總後乘以 $\frac{1}{n}$（無偏版則乘以 $\frac{1}{n-1}$）。
- 📝 **口誤勘誤**：06:15 老師口誤把矩陣 $\Sigma$ 說成「這 $\mu$ 是一個矩陣」，正確應為共變異數矩陣 $\Sigma$（ $\boldsymbol{\mu}$ 是 $d\times 1$ 平均向量）。
- 📝 **與 1D 的一致性**：當 $d = 1$ 時， $\Sigma = [\sigma^2]$， $\det(\Sigma)^{1/2} = \sigma$， $\Sigma^{-1} = 1/\sigma^2$，公式立刻還原成 p.4 的 1D 高斯 PDF。

### 📝 補充：2D 高斯 MLE 手算算例（經 Python 驗算）

設某類別有 4 筆 2D 訓練點： $\mathbf{x}_1=\begin{bmatrix}1\\2\end{bmatrix},\ \mathbf{x}_2=\begin{bmatrix}3\\4\end{bmatrix},\ \mathbf{x}_3=\begin{bmatrix}5\\4\end{bmatrix},\ \mathbf{x}_4=\begin{bmatrix}3\\6\end{bmatrix}$。

1. **樣本平均向量**： $\hat{\boldsymbol{\mu}} = \frac{1}{4}\begin{bmatrix}1+3+5+3 \\ 2+4+4+6\end{bmatrix} = \begin{bmatrix}3\\4\end{bmatrix}$。
2. **去中心化向量** $\mathbf{d}_i = \mathbf{x}_i - \hat{\boldsymbol{\mu}}$： $\begin{bmatrix}-2\\-2\end{bmatrix},\ \begin{bmatrix}0\\0\end{bmatrix},\ \begin{bmatrix}2\\0\end{bmatrix},\ \begin{bmatrix}0\\2\end{bmatrix}$。
3. **MLE 共變異數矩陣**：
   $$\hat{\Sigma} = \frac{1}{4}\left(\begin{bmatrix}4&4\\4&4\end{bmatrix} + \begin{bmatrix}0&0\\0&0\end{bmatrix} + \begin{bmatrix}4&0\\0&0\end{bmatrix} + \begin{bmatrix}0&0\\0&4\end{bmatrix}\right) = \frac{1}{4}\begin{bmatrix}8&4\\4&8\end{bmatrix} = \begin{bmatrix}2&1\\1&2\end{bmatrix}$$
4. **求 $\det(\hat{\Sigma})$ 與 $\hat{\Sigma}^{-1}$**： $\det(\hat{\Sigma}) = 2\times 2 - 1\times 1 = 3$， $\hat{\Sigma}^{-1} = \frac{1}{3}\begin{bmatrix}2&-1\\-1&2\end{bmatrix}$。
5. **計算測試點 $\mathbf{x} = [4, 5]^T$ 的 PDF**： $\mathbf{x}-\hat{\boldsymbol{\mu}} = [1, 1]^T$，馬氏距離平方為 $[1, 1]\frac{1}{3}\begin{bmatrix}2&-1\\-1&2\end{bmatrix}\begin{bmatrix}1\\1\end{bmatrix} = \frac{2}{3}$，故：
   $$g(\mathbf{x}; \hat{\boldsymbol{\mu}}, \hat{\Sigma}) = \frac{1}{2\pi\sqrt{3}} e^{-\frac{1}{2}\cdot\frac{2}{3}} = \frac{e^{-1/3}}{2\pi\sqrt{3}} \approx 0.06584$$

---

## 4. 二維高斯 PDF 與等高線幾何意義（p.6）★｜影片 07:44–08:18

![p.6 2D Gaussian PDF](img/quad_clf/p06.png)

> 老師：「把它的這個 2-dim'l Gaussian PDF 把它畫出來，就得到一個山丘的形狀……等高線是一圈、一圈、一圈，那你從中間砍一個高度下來，它就是一個橢圓形。」（07:55–08:07）

本頁以 $\boldsymbol{\mu} = [0, 0]^T$ 的二元常態分布（bivariate normal distribution）對比兩種共變異數矩陣，直接對應 p.14 的考點：

| 共變異數矩陣 $\Sigma$ | 矩陣型態 | 📝 行列式與中心峰值 $g(\mathbf{0})$ | 等高線幾何形狀 |
|---|---|---|---|
| $\begin{bmatrix}3 & 0 \\ 0 & 10\end{bmatrix}$ | 對角矩陣（diagonal）， $x, y$ 不相關 | $\det(\Sigma) = 30$， $g(\mathbf{0}) = \frac{1}{2\pi\sqrt{30}} \approx 0.0291$ | **軸對齊橢圓**：因 $\sigma_y^2 = 10 > \sigma_x^2 = 3$，長軸平行 $y$ 軸、短軸平行 $x$ 軸 |
| $\begin{bmatrix}9 & 3 \\ 3 & 4\end{bmatrix}$ | 完整矩陣（full）， $\operatorname{Cov}(x,y)=3 > 0$ 正相關 | $\det(\Sigma) = 27$， $g(\mathbf{0}) = \frac{1}{2\pi\sqrt{27}} \approx 0.0306$ | **斜向橢圓**：長短軸由 $\Sigma$ 的特徵向量決定，整體向右上（正斜率方向）傾斜 |

📝 **特徵值驗算**：第二個矩陣的特徵值為 $\lambda_1 \approx 10.405$、 $\lambda_2 \approx 2.595$，長軸半徑比例為 $\sqrt{\lambda_1} \approx 3.226$、短軸半徑比例為 $\sqrt{\lambda_2} \approx 1.611$，主軸方向沿 $(0.906, 0.424)^T$（約 $25.1^\circ$ 仰角），與投影片右下方等高線圖完全一致。

---

## 5. QC 的訓練與測試階段：別忘記先驗機率 Prior（p.7）🔴🎤｜影片 08:18–14:33

![p.7 Training and Test Stages of QC](img/quad_clf/p07.png)

> 老師：「喔這個 Quiz，我們今天會考這一題……這點有特別注意喔，我們考試的時候你這個千萬不要忘掉，這個叫 prior……記得要把 prior 寫上去才是正確的答案。」（08:18、09:32–09:45、13:52）

本頁 `Quiz!` 標籤位在**標題右側**（整頁皆為必考核心）。

### 5.1 作答範本：QC 的兩個階段

1. **Training stage（訓練階段）**：
   - 利用訓練資料，透過 **MLE** 分別估計每一個類別 $C$ 的高斯機率密度函數參數 $(\hat{\boldsymbol{\mu}}_C, \hat{\Sigma}_C)$，並由訓練樣本比例估計各類先驗機率 $\Pr(C) = \frac{n_C}{N}$。
2. **Test stage（測試階段）**：
   - 對一筆新樣本 $\mathbf{x}$，**將類別先驗機率（class prior）納入考量**，指派至使「先驗機率 $\times$ 機率密度」最大之類別：
     $$\widehat{C} = \arg\max_{C} \Pr(C) \cdot pdf_C(\mathbf{x})$$
   - 其中 **$\Pr(C)$ 為 Prior（先驗機率）**，代表原始訓練資料中類別 $C$ 的樣本數量比例。

### 5.2 為什麼一定要乘上 Prior？（09:55–14:28）

- **純 PDF 的盲點**：估計 $\hat{\boldsymbol{\mu}}$ 與 $\hat{\Sigma}$ 時都除以該類別的樣本數 $n_C$（且每個 PDF 總積分恆為 $1$），因此 **PDF 完全不反映各類別的資料數量多寡**。
- **老師舉例（禿頭 vs 沒禿頭）**：
  - 假設全校沒禿頭有 $10,000$ 人、禿頭只有 $10$ 人，若只看頭髮顏色的 PDF 比較，會忽略「隨機抓一個人幾乎不可能是禿頭（ $\frac{10}{10010}$）」的事實。
  - 乘上 Prior（比例約 $1 : 0.001$）後，稀少類別的加權 PDF 高度被壓低為原來的千分之一，**決策邊界會往稀少類別一側移動**，除非特徵非常極端才判為稀少類別。
- **何時可忽略 Prior？** 當各類別樣本數大致相等（例如男 1000 人、女 1000 人）， $\Pr(C)$ 相同，乘不乘不影響 $\arg\max$；但**類別不平衡時一定要乘**，且**考試寫通式一定要寫出 $\Pr(C)$**。

### 📝 補充：貝氏 MAP 推導與 Prior 偏移算例（經 Python 驗算）

1. **數學依據（MAP 決策規則）**：由貝氏定理，後驗機率為：
   $$\Pr(C \mid \mathbf{x}) = \frac{\Pr(C)\, p(\mathbf{x} \mid C)}{p(\mathbf{x})} \propto \Pr(C) \cdot pdf_C(\mathbf{x})$$
   因為分母 $p(\mathbf{x})$ 與類別 $C$ 無關，最大化後驗機率（MAP）完全等價於投影片的公式。
2. **Prior 影響決策邊界的 1D 算例**：
   - 設 $C_1$（沒禿頭）： $\mu_1 = 0,\ \sigma_1 = 1,\ n_1 = 10000$； $C_2$（禿頭）： $\mu_2 = 2,\ \sigma_2 = 1,\ n_2 = 10$。
   - **不考慮 Prior**：令 $f_1(x) = f_2(x)$，決策邊界在兩平均值正中央 $x^* = \frac{0+2}{2} = 1.0$。
   - **納入 Prior**：令 $\Pr(C_1) f_1(x) = \Pr(C_2) f_2(x)$，兩邊取 $\ln$ 整理得：
     $$x^* = \frac{\mu_1 + \mu_2}{2} + \frac{\sigma^2}{\mu_2 - \mu_1}\ln\frac{\Pr(C_1)}{\Pr(C_2)} = 1 + \frac{1}{2}\ln(1000) \approx 1 + 3.4539 = 4.4539$$
   - 決策邊界從 $1.0$ 大幅往稀少類（ $C_2$，中心在 $2$）方向移動至 $4.4539$，驗證了老師畫的圖形直覺！

---

## 6. QC 的核心特性：二次決策邊界證明與退化特例（p.8）🔴🎤｜影片 14:33–15:58

![p.8 Characteristics of QC](img/quad_clf/p08.png)

> 老師：「好，那這也是我們今天 Quiz 會考的，它為什麼叫 quadratic？因為它的 decision boundary 是一條二次曲線，不管是二度空間中它是二次曲線，到三度空間中、四度空間中它通通是二次曲線（曲面），可能是一個橢球，或是一個雙曲面之類的東西，或是一個拋物面之類的東西。」（15:35–15:58）

本頁 `Quiz!` 標籤位在**子條列右側**（對應「為何叫 QC」與「如何證明」）。

### 6.1 簡答題作答範本

- **為何稱為 Quadratic Classifier？**
  - 若每個類別皆以高斯 PDF 建模，則任意兩類別之間的決策邊界（滿足 $\Pr(C_1)\,pdf_{C_1}(\mathbf{x}) = \Pr(C_2)\,pdf_{C_2}(\mathbf{x})$ 的點集合）必為一個**二次方程式**所定義的曲面：在 2D 中是**二次曲線（圓錐曲線，如橢圓、雙曲線、拋物線、圓或直線）**，在 3D 及高維空間中則是**二次超曲面（橢球、雙曲面、拋物面等）**，因此稱為二次分類器。

### 📝 補充：完整數學證明（老師於 15:26 跳過，建議熟記推導邏輯）

#### (1) 二次判別函數（QDA）推導

設兩類別 $C_1, C_2$ 的參數分別為 $(\boldsymbol{\mu}_1, \Sigma_1, \pi_1)$ 與 $(\boldsymbol{\mu}_2, \Sigma_2, \pi_2)$，其中 $\pi_c = \Pr(C_c)$。決策邊界滿足：

$$\pi_1 g(\mathbf{x}; \boldsymbol{\mu}_1, \Sigma_1) = \pi_2 g(\mathbf{x}; \boldsymbol{\mu}_2, \Sigma_2)$$

因為 $\ln(\cdot)$ 為嚴格遞增函數，兩邊同取自然對數，定義類別 $c$ 的**對數判別函數（quadratic discriminant function）**：

$$\delta_c(\mathbf{x}) = \ln \pi_c + \ln g(\mathbf{x}; \boldsymbol{\mu}_c, \Sigma_c) = -\frac{1}{2}(\mathbf{x}-\boldsymbol{\mu}_c)^T \Sigma_c^{-1}(\mathbf{x}-\boldsymbol{\mu}_c) - \frac{1}{2}\ln\det(\Sigma_c) + \ln \pi_c - \frac{d}{2}\ln(2\pi)$$

將二次型展開 $(\mathbf{x}-\boldsymbol{\mu}_c)^T \Sigma_c^{-1}(\mathbf{x}-\boldsymbol{\mu}_c) = \mathbf{x}^T \Sigma_c^{-1}\mathbf{x} - 2\boldsymbol{\mu}_c^T \Sigma_c^{-1}\mathbf{x} + \boldsymbol{\mu}_c^T \Sigma_c^{-1}\boldsymbol{\mu}_c$（利用 $\Sigma_c^{-1}$ 的對稱性），令 $\delta_1(\mathbf{x}) - \delta_2(\mathbf{x}) = 0$ 並消去兩邊共同的 $-\frac{d}{2}\ln(2\pi)$，即得**一般二次方程式**：

$$\mathbf{x}^T \mathbf{A} \mathbf{x} + \mathbf{b}^T \mathbf{x} + c_0 = 0$$

其中各項係數為：
- **二次項矩陣**： $\mathbf{A} = -\frac{1}{2}\left(\Sigma_1^{-1} - \Sigma_2^{-1}\right)$（ $d\times d$ 對稱矩陣）
- **一次項向量**： $\mathbf{b} = \Sigma_1^{-1}\boldsymbol{\mu}_1 - \Sigma_2^{-1}\boldsymbol{\mu}_2$（ $d\times 1$ 向量）
- **常數項**： $c_0 = -\frac{1}{2}\left(\boldsymbol{\mu}_1^T \Sigma_1^{-1}\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2^T \Sigma_2^{-1}\boldsymbol{\mu}_2\right) - \frac{1}{2}\ln\frac{\det(\Sigma_1)}{\det(\Sigma_2)} + \ln\frac{\pi_1}{\pi_2}$

由於此方程對 $\mathbf{x}$ 的最高次數為 $2$，故決策邊界必為二次曲線（2D）或二次超曲面（ $d \ge 3$）。 $\blacksquare$

#### (2) 兩大重要退化特例（LDA 與最小歐氏距離分類器）

1. **共變異數矩陣相同（ $\Sigma_1 = \Sigma_2 = \Sigma$） $\implies$ 線性判別分析（LDA）**：
   - 此時 $\mathbf{A} = -\frac{1}{2}(\Sigma^{-1} - \Sigma^{-1}) = \mathbf{0}$，二次項完全消去！
   - 決策邊界退化為**線性超平面（2D 為直線）**：
     $$(\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2)^T \Sigma^{-1}\mathbf{x} - \frac{1}{2}\left(\boldsymbol{\mu}_1^T\Sigma^{-1}\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2^T\Sigma^{-1}\boldsymbol{\mu}_2\right) + \ln\frac{\pi_1}{\pi_2} = 0$$
2. **共變異數為相同倍數單位矩陣（ $\Sigma_1 = \Sigma_2 = \sigma^2 I$）且先驗機率相等（ $\pi_1 = \pi_2$） $\implies$ 最小歐氏距離分類器（Nearest Centroid）**：
   - 判別函數簡化為 $\delta_c(\mathbf{x}) = -\frac{1}{2\sigma^2}\lVert\mathbf{x} - \boldsymbol{\mu}_c\rVert^2 + \text{const}$。
   - 最大化 $\delta_c(\mathbf{x})$ 等價於**挑選歐氏距離 $\lVert\mathbf{x} - \boldsymbol{\mu}_c\rVert$ 最小的類別中心**，決策邊界為兩均值 $\boldsymbol{\mu}_1, \boldsymbol{\mu}_2$ 連線的**中垂線（垂直平分超平面）**：
     $$(\boldsymbol{\mu}_1 - \boldsymbol{\mu}_2)^T \left(\mathbf{x} - \frac{\boldsymbol{\mu}_1 + \boldsymbol{\mu}_2}{2}\right) = 0$$

#### (3) 2D 各種二次決策邊界數值範例（全部經 Python 驗算 $\delta_1(\mathbf{x}) - \delta_2(\mathbf{x}) = 0$）

以下範例皆設等先驗機率 $\pi_1 = \pi_2 = 0.5$：

| 邊界形狀 | $\mathbf{A}$ 特徵值條件 | 參數設定 $(\boldsymbol{\mu}_1, \Sigma_1)$ vs $(\boldsymbol{\mu}_2, \Sigma_2)$ | 展開後決策邊界方程式 |
|---|---|---|---|
| **橢圓** | 兩特徵值同號（ $\det(\mathbf{A}) > 0$） | $\boldsymbol{\mu}_1=\boldsymbol{\mu}_2=[0,0]^T$， $\Sigma_1=\operatorname{diag}(1,2)$， $\Sigma_2=\operatorname{diag}(2,8)$ | $\frac{x_1^2}{6\ln 2} + \frac{x_2^2}{8\ln 2} = 1$ |
| **雙曲線** | 兩特徵值異號（ $\det(\mathbf{A}) < 0$） | $\boldsymbol{\mu}_1=\boldsymbol{\mu}_2=[0,0]^T$， $\Sigma_1=\operatorname{diag}(1,4)$， $\Sigma_2=\operatorname{diag}(4,2)$ | $3x_1^2 - x_2^2 = 4\ln 2$ |
| **拋物線** | 一個特徵值為 $0$、一個非 $0$ | $\boldsymbol{\mu}_1=[0,0]^T, \Sigma_1=\operatorname{diag}(1,1)$； $\boldsymbol{\mu}_2=[0,2]^T, \Sigma_2=\operatorname{diag}(2,1)$ | $x_2 = -\frac{1}{8}x_1^2 + 1 + \frac{1}{4}\ln 2$ |
| **直線（LDA）** | $\mathbf{A} = \mathbf{0}$（ $\Sigma_1 = \Sigma_2$） | $\boldsymbol{\mu}_1=[0,0]^T, \boldsymbol{\mu}_2=[2,0]^T$， $\Sigma_1=\Sigma_2=\begin{bmatrix}2&1\\1&2\end{bmatrix}$ | $2x_1 - x_2 = 2$（通過中點 $(1,0)$，斜率受 $\Sigma$ 傾斜影響） |
| **中垂線（最小距離）** | $\mathbf{A} = \mathbf{0}$ 且 $\Sigma_1 = \Sigma_2 = \sigma^2 I$ | $\boldsymbol{\mu}_1=[0,0]^T, \boldsymbol{\mu}_2=[4,2]^T$， $\Sigma_1=\Sigma_2=2I$ | $2x_1 + x_2 = 5$（通過中點 $(2,1)$ 且垂直於向量 $[4,2]^T$） |

---

## 7. 實例演示：Gender 與 Iris 資料集（p.9–p.12）｜影片 15:58–22:11

### 7.1 Gender 資料集（p.9–p.10｜15:58–18:34）

![p.10 QC on Gender Dataset (2/2)](img/quad_clf/p10.png)

- **資料說明**：以 2D 特徵（ $x$ 軸身高 height、 $y$ 軸體重 weight）區分 `female`（藍點）與 `male`（紅點），QC 訓練辨識率可達 **90% 以上**（17:03）。
- **視覺化結果**：男女各自建出的 2D 高斯 PDF 等高線皆為斜向橢圓（因身高體重正相關）；右圖決策邊界為一條平緩彎曲的二次曲線。
- **高維提醒（18:05–18:23）**：2D 可以直觀看到資料與邊界，但進入 4D、5D 以上高維空間時無法繪圖，如同「瞎子摸象」，很難直接察覺模型錯誤並修正。
- **MATLAB 流程（MIR Lab Machine Learning Toolbox）**：`ds=prData('gender');` $\to$ `[qcPrm, logLike, recogRate, hitIndex]=qcTrain(ds);` $\to$ `qcPlot(ds, qcPrm, '2dPdf');` / `qcPlot(ds, qcPrm, 'decBoundary');`。

### 7.2 Iris 鳶尾花資料集（p.11–p.12｜18:34–22:11）

![p.11 QC on Iris Dataset (1/2)](img/quad_clf/p11.png)

![p.12 QC on Iris Dataset (2/2)](img/quad_clf/p12.png)

- **資料說明**：為方便 2D 視覺化，程式碼 `ds.input = ds.input(3:4, :);` 僅截取 Iris 4 個特徵中的**最後兩維**，共 3 類（Setosa 藍、Versicolour 紅、Virginica 綠）。
- **單峰特性（Uni-modal，18:48–19:10）**：三個類別各自集中於單一區域、機率密度只有一個最高點向外遞減，非常適合用 QC 建模。
- **決策邊界與誤判點（19:19–22:02）**：
  - 紅區（Versicolour）與綠區（Virginica）間清楚呈現拋物／橢圓弧形的二次曲線邊界。
  - 圖上共標記 3 個誤判點（`x`）：其中 2 個是落在紅區的綠點；**另有 1 個看似在綠區內的綠點也被打 `x`**（約在 $(48, 18)$ 附近）。老師說明這並非程式 bug，而是因為只截取了最後兩維，剛好有**一朵紅花與一朵綠花在這兩維的特徵值完全重疊**（紅點被壓在綠點下方而被誤判到綠區）；若使用全部 4 維就有機會將兩者分開。
- 📝 **投影片圖表小勘誤**：p.11 與 p.12 的程式碼寫 `ds.input = ds.input(3:4, :);`（實際截取第 3、4 維，即 **petal length** 與 **petal width**，單位 mm，範圍 10–69 與 1–25），但程式未同步更新 `ds.inputName`，導致圖片座標軸仍誤印為前兩維名稱 `sepal length` 與 `sepal width`。複習讀圖時知道實際畫的是花瓣長寬即可。

---

## 8. QC 的優點與缺點（p.13）🔴🎤｜影片 22:11–27:39

![p.13 Strength and Weakness of QC](img/quad_clf/p13.png)

> 老師：「好，我們來看看 quadratic classifier 它的優點跟缺點喔，這是我們今天 Quiz 要考的，你只要寫一個優點一個缺點就可以。」（22:11）

本頁 `Quiz!` 標籤位在**標題右側**。

### 8.1 優點與缺點整理（考題可直接選寫）

| 類別 | 投影片條列重點 | 老師講解與背誦要點 |
|---|---|---|
| **優點（Strength）** | 1. **Easy computation when the dimension $d$ is small** | 當維度 $d$ 很小時（如 2D）， $\Sigma$ 僅 $2\times 2$，估計參數與求反矩陣非常快（22:21）。 |
| | 2. **Fast method for computing leave-one-out cross validation (LOOCV)** | 存在快速演算法可計算留一交叉驗證（不用每次重頭反矩陣），後續 cross validation 單元會介紹（22:39）。 |
| **缺點（Weakness）** | 1. **QC cannot handle bi-modal (or multi-modal) data** | 單一高斯只有一個峰值；若同類別有 2 個以上聚集中心（bi-modal / multi-modal），算出的平均值會掉到兩團之間沒資料的空白處，模型完全錯誤（23:57–26:08）。 |
| | 2. **The covariance matrix ($d\times d$) is big when $d$ is medium-large**（原文拼為 `median large`） | 維度一大（例如 $d=100$），共變異數矩陣達 $100\times 100$，參數量呈 $O(d^2)$ 成長、計算量大且需要大量樣本（23:05–23:20）。 |
| | 3. **The inverse of the covariance matrix may not exist** | 在高維且訓練樣本不足（或特徵線性相依）時， $\Sigma$ 成為奇異矩陣、反矩陣 $\Sigma^{-1}$ 不存在，導致無法計算高斯 PDF（23:20–23:50）。 |

### 8.2 Uni-modal vs Multi-modal 與修正想法（24:20–27:33）

- **左圖（`Uni-modal!`）**：4 個類別各自呈單一團狀聚集，均值位於資料中心，適合 QC。
- **右圖（`Multi-modal!`）**：2 個類別中，紅色有 2 團、藍色有 3 團，對藍色單獨擬合一個高斯會把均值算到中央紅點區，完全失效。
- **老師口頭補充的修正法（26:17–27:33，錄影當年作業）**：
  - 先對同一個 multi-modal 類別跑 **k-means** 分群（例如將藍色分成 3 群），再對每一子群分別做單一高斯 PDF modeling；測試時屬於同一類別的所有子 PDF **取最大值**（實務上亦可用 GMM 取代）。

---

## 9. 修正方案：簡化版 QC 與參數量比較（p.14）🔴🎤｜影片 27:39–32:13

![p.14 Fix: Simplified Versions of QC](img/quad_clf/p14.png)

> 老師：「所以這也是我們今天 Quiz 要考的，就是在你在做 PDF modeling 的時候，如果 $\Sigma$ 等於 full，你就會出現一個歪歪扭扭的橢圓形；如果 $\Sigma$ 等於 diagonal，只有主對角線有值，你就會出現一個橢圓，但它的 x 軸 y 軸都會和座標軸的 x 軸 y 軸互相平行……如果最後只剩下一個 $\sigma^2$ 乘上一個 identity matrix……你畫出來的等高線就會變成一個正圓。」（30:18–31:13）

本頁 `Quiz!` 標籤位在**標題右側**。左下角框強調：`This is necessary when Σ of full covariance is not invertible.`（當完整共變異數矩陣不可逆時，簡化 $\Sigma$ 是必要手段）。

### 9.1 三種共變異數矩陣型態與 2D 等高線形狀（必考對照表）

| $\Sigma$ 型態 | 矩陣形式（2D 範例） | 2D 等高線幾何形狀 | 單類 $\Sigma$ 獨立參數量（ $d$ 維） | 備註／等價分類器 |
|---|---|---|---|---|
| **$\Sigma : \text{full}$**（完整矩陣） | $\begin{bmatrix}9 & 3 \\ 3 & 4\end{bmatrix}$ | **斜向（歪歪扭扭）的橢圓**，長短軸不必然平行座標軸 | $\frac{d(d+1)}{2}$ | 標準 QC（QDA） |
| **$\Sigma : \text{diagonal}$**（對角矩陣） | $\begin{bmatrix}2 & 0 \\ 0 & 6\end{bmatrix}$ | **軸對齊的橢圓**，長軸與短軸分別平行於 $x, y$ 座標軸 | $d$ | **等價於 Gaussian Naïve Bayes 分類器**（31:29–31:56） |
| **$\Sigma = \sigma^2 I$**（常數乘單位矩陣） | $\begin{bmatrix}2 & 0 \\ 0 & 2\end{bmatrix}$ | **正圓**（高維為超球面），各方向變異數完全相同 | $1$ | 各向同性高斯；若各類共享同一 $\sigma^2$ 且等 Prior，退化為最小歐氏距離分類器 |

> 📝 **細節釐清（參數量）**：老師在 29:28–29:43 舉 2D 範例時口語講成「原先這邊可變的參數是 $2\times 2$，到 diagonal 變 2 個，到 $\sigma^2 I$ 只有 1 個」。精確來說，因為共變異數矩陣是**對稱矩陣**（ $\Sigma_{ij} = \Sigma_{ji}$）， $2\times 2$ 矩陣雖有 4 個格子，但獨立可調參數是 $\frac{2(2+1)}{2} = 3$ 個（ $\sigma_1^2, \sigma_2^2, \sigma_{12}$）。考試寫 $d$ 維公式請用嚴格的 $\frac{d(d+1)}{2}$。

### 📝 補充：證明「Diagonal $\Sigma$ 等價於 Gaussian Naïve Bayes」（投影片 `proof?`）

設共變異數矩陣為對角矩陣 $\Sigma = \operatorname{diag}(\sigma_1^2, \sigma_2^2, \dots, \sigma_d^2)$，且 $\sigma_j > 0$。則：
1. 行列式： $\det(\Sigma) = \prod_{j=1}^{d} \sigma_j^2 \implies \det(\Sigma)^{1/2} = \prod_{j=1}^{d} \sigma_j$。
2. 反矩陣： $\Sigma^{-1} = \operatorname{diag}\!\left(\frac{1}{\sigma_1^2}, \dots, \frac{1}{\sigma_d^2}\right)$。
3. 二次型： $(\mathbf{x}-\boldsymbol{\mu})^T \Sigma^{-1}(\mathbf{x}-\boldsymbol{\mu}) = \sum_{j=1}^{d}\left(\frac{x_j - \mu_j}{\sigma_j}\right)^2$。

代回 $d$ 維高斯 PDF 公式：

$$g(\mathbf{x}; \boldsymbol{\mu}, \Sigma) = \frac{1}{(2\pi)^{d/2}\prod_{j=1}^d \sigma_j} \exp\!\left(-\frac{1}{2}\sum_{j=1}^{d}\left(\frac{x_j - \mu_j}{\sigma_j}\right)^2\right) = \prod_{j=1}^{d} \left[\frac{1}{\sigma_j\sqrt{2\pi}} e^{-\frac{1}{2}\left(\frac{x_j - \mu_j}{\sigma_j}\right)^2}\right] = \prod_{j=1}^{d} f(x_j; \mu_j, \sigma_j^2)$$

上式顯示在給定類別 $C$ 下，聯合機率密度完全分解為各維度 1D 高斯 PDF 的乘積（ $p(\mathbf{x} \mid C) = \prod_{j=1}^{d} p(x_j \mid C)$），這正是 **Gaussian Naïve Bayes 分類器**的核心假設（各特徵在給定類別下條件獨立）。 $\blacksquare$

- **Python 數值驗證**：取 $\mathbf{x} = [1.5, -0.5, 2.0]^T$、 $\boldsymbol{\mu} = [1.0, 0.0, 1.0]^T$、 $\Sigma = \operatorname{diag}(2.0, 4.0, 0.5)$，直接算 3D 高斯得 $0.0106338520$，算三個 1D 高斯乘積亦得 $0.0106338520$（誤差 $1.73\times 10^{-18}$）。

### 📝 補充：QDA vs LDA vs Gaussian Naïve Bayes vs Isotropic QC 參數量完整比較（經 Python 驗算）

假設有 $K$ 個類別、特徵維度為 $d$。每個模型都包含： $K$ 個平均向量（共 $Kd$ 個參數）、共變異數參數，以及 $K-1$ 個獨立先驗機率參數（因 $\sum_{c=1}^{K}\pi_c = 1$）：

| 模型 | 共變異數假設 | 決策邊界 | 單純共變異數參數量 | 總參數量（含均值與 $K-1$ 先驗） | $K=3, d=4$ 總數 | $K=3, d=10$ 總數 | $K=3, d=100$ 總數 |
|---|---|---|---|---|---|---|---|
| **QDA（完整 QC）** | 每類獨立 full $\Sigma_c$ | 二次超曲面 | $K\cdot\frac{d(d+1)}{2}$ | $Kd + \frac{Kd(d+1)}{2} + (K-1)$ | $44$ | $197$ | $15,452$ |
| **LDA** | 全類別共享 full $\Sigma$ | 線性超平面 | $\frac{d(d+1)}{2}$ | $Kd + \frac{d(d+1)}{2} + (K-1)$ | $24$ | $87$ | $5,352$ |
| **Gaussian Naïve Bayes** | 每類獨立 diagonal $\Sigma_c$ | 二次超曲面（軸對齊） | $Kd$ | $2Kd + (K-1)$ | $26$ | $62$ | $602$ |
| **Isotropic QC** | 每類獨立 $\sigma_c^2 I$ | 超球面（若共享 $\sigma^2$ 則為超平面） | $K$ | $Kd + K + (K-1)$ | $17$ | $35$ | $305$ |

- **觀察**：當 $d = 100, K = 3$ 時，完整 QDA 高達 **$15,452$ 個參數**（單共變異數就佔 $15,150$ 個），若每類樣本數不足 $100$ 筆就會直接奇異無法求逆；改為 Naïve Bayes 後驟降至 **$602$ 個參數**（約減少 $96\%$），大幅提升數值穩定性與抗過擬合能力。

---

## 10. 課後練習：使 QC 失效的資料集與修正法（p.15）🔇｜影片未講解

![p.15 Exercise: Infeasible Datasets for QC](img/quad_clf/p15.png)

> 影片在 32:13 講完 p.14 後即結束，本頁沒有講解。以下為依公式提示與課程內容整理的完整參考解答（📝）。

**題目**：*What types of datasets will make QC not usable? Can you give some examples in 2D and 3D? And how to fix it?*

### 📝 完整參考解答與驗證算例

由投影片下方公式 $g(\mathbf{x}; \boldsymbol{\mu}, \Sigma) = \frac{1}{(2\pi)^{d/2}\det(\Sigma)^{1/2}} e^{-\frac{1}{2}(\mathbf{x}-\boldsymbol{\mu})^T \Sigma^{-1}(\mathbf{x}-\boldsymbol{\mu})}$ 可知，QC 要能正常運算，每個類別的 $\hat{\Sigma}$ 必須**可逆（非奇異，即 $\det(\hat{\Sigma}) > 0$ 且 $\operatorname{rank}(\hat{\Sigma}) = d$）**。只要某類別的 $\hat{\Sigma}$ 為**奇異矩陣（singular matrix， $\det(\hat{\Sigma}) = 0$）**，QC 就會直接無法計算（分母為 $0$ 且 $\Sigma^{-1}$ 不存在）。

#### 1. 會讓 QC 無法使用的資料集類型

1. **單一類別樣本數過少（ $n_c \le d$）**：
   - 因 $n_c$ 筆去中心化向量滿足 $\sum_{i=1}^{n_c}(\mathbf{x}_i - \hat{\boldsymbol{\mu}}) = \mathbf{0}$，其所張成子空間維度至多 $n_c - 1$，故 $\operatorname{rank}(\hat{\Sigma}) \le n_c - 1$。只要 $n_c \le d$，必然 $\operatorname{rank}(\hat{\Sigma}) < d \implies \det(\hat{\Sigma}) = 0$。
2. **特徵完全線性相依（多重共線性）或資料落在低維子空間**：
   - 即使樣本數 $n_c > d$，只要某類別所有樣本都落在比 $d$ 低維的子空間（或某個特徵在該類別內為常數、變異數為 $0$，或某特徵是其他特徵的線性組合）， $\hat{\Sigma}$ 仍必然奇異。
3. **（補充：分類效能失效型）Bi-modal / Multi-modal 資料**（p.13）：雖能算出 $\hat{\Sigma}^{-1}$，但單一高斯均值落在空白處，分類結果嚴重錯誤。

#### 2. 2D 與 3D 具體例子（皆經 Python 驗算）

- **2D 例子 A（樣本數不足， $n = 2 \le d = 2$）**：
  - 某類別只有兩點 $(1, 2), (3, 6)$。
  - $\hat{\boldsymbol{\mu}} = [2, 4]^T$， $\hat{\Sigma} = \begin{bmatrix}1 & 2 \\ 2 & 4\end{bmatrix}$， $\det(\hat{\Sigma}) = 1\times 4 - 2\times 2 = 0$， $\operatorname{rank}(\hat{\Sigma}) = 1 < 2$，不可逆！
- **2D 例子 B（所有點共線， $n = 4 > d = 2$ 仍奇異）**：
  - 某類別樣本落在直線 $y = 2x + 1$ 上： $(1, 3), (2, 5), (3, 7), (4, 9)$（或所有點 $y$ 座標皆為常數，如 $y \equiv 5$）。
  - $\hat{\Sigma} = \begin{bmatrix}1.25 & 2.5 \\ 2.5 & 5.0\end{bmatrix}$， $\det(\hat{\Sigma}) = 1.25 \times 5.0 - 2.5^2 = 0$， $\operatorname{rank}(\hat{\Sigma}) = 1 < 2$，不可逆！
- **3D 例子（所有點共面， $n = 5 > d = 3$ 仍奇異）**：
  - 某類別 5 筆樣本全落在平面 $z = x + y$ 上： $(0,0,0), (1,0,1), (0,1,1), (2,1,3), (1,3,4)$（或者全共線、或者只有 $n \le 3$ 個點）。
  - $\hat{\Sigma} = \begin{bmatrix}0.56 & 0.20 & 0.76 \\ 0.20 & 1.20 & 1.40 \\ 0.76 & 1.40 & 2.16\end{bmatrix}$（第 3 列 $=$ 第 1 列 $+$ 第 2 列）， $\det(\hat{\Sigma}) = 0$， $\operatorname{rank}(\hat{\Sigma}) = 2 < 3$，不可逆！

#### 3. 修正方法（How to fix it?）

1. **簡化共變異數矩陣（對應 p.14）**：
   - 改為對角矩陣 $\Sigma : \text{diagonal}$（如上述 2D 例子 B 改取對角得 $\operatorname{diag}(1.25, 5.0)$， $\det = 6.25 > 0$ 立即可逆！但若某維本身是常數、變異數為 $0$，對角矩陣仍不可逆，須改用下法）。
   - 或改為各向同性 $\Sigma = \sigma^2 I$（只要各維變異數不全為 $0$ 即可逆）。
2. **對角線正則化（Regularization / Shrinkage）**：
   - 在對角線加上微小正數： $\tilde{\Sigma} = \hat{\Sigma} + \lambda I$（ $\lambda > 0$）。如上述 3D 共面例子加上 $0.1 I$ 後， $\det(\tilde{\Sigma}) \approx 0.2298 > 0$、 $\operatorname{rank} = 3$，保證正定可逆。
3. **特徵降維／特徵選取（PCA / Feature Selection）**：
   - 移除常數特徵或完全共線的特徵，或先以 PCA 投影到非零特徵值對應的主成分子空間再做 QC。
4. **類別共享共變異數矩陣（改用 LDA）**：
   - 合併所有類別樣本共同估計一個共享 $\Sigma$（只要總樣本數大於 $d + K$ 且資料非全共面即可逆）。
5. **增加訓練樣本數**（或針對 multi-modal 資料，依 p.13 先做 k-means 分群／改用 GMM）。
