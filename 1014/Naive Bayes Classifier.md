# Naïve Bayes Classifiers（單純貝氏分類器，NBC）筆記

> 來源：`Naive Bayes Classifier.pptx`（共 13 頁）＋ `Naive Bayes Classifier.srt`（影片約 21:44）
> 講者：張智星教授（J.-S. Roger Jang）｜10/14 課前預習影片（往年錄影）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| ⚪ | 往年錄影中老師稱「今天不考」（僅代表當年當堂小考） |
| 🔇 | 投影片有，但影片中沒有講解 |
| 📝 | 補充的推導、算例、更正或說明，不是投影片原文 |

> ⚠️ **錄影年份與考試範圍提醒**：
> 1. 本影片為**往年課前預習錄影**（片中提及第一次作業使用 MATLAB Machine Learning Toolbox，`09:52–10:02`）。老師在 p.3（`04:57–05:02`）與 p.8（`21:22`）所說的「今天沒有考／今天不考」皆指**當年當堂小考**，不代表本學期期中／期末不考；且老師兩次都緊接著強調「不過你還是要知道」（`05:05`）、「其實也是很重要，各位需要了解」（`21:31–21:36`）。
> 2. 本週資料夾（`1014`）皆為課前預習影片，沒有本學期實體上課錄影可確認最終考試範圍，建議將所有 `Quiz!` 標籤頁（p.3、p.8、p.9）及數學推導練習（p.11–p.13）都納入複習，實際範圍請以本學期課堂公告為準。
> 3. **影片只講到 p.8 即結束（`21:44`）**，投影片後半段的 **p.9（含 `Quiz!` 標籤）與 p.10–p.13 練習題**均未講解（標記 `🔇`），筆記已依投影片題目補齊完整推導與驗算算例。

---

## 🔴 考點總覽

`★★★` = 有 `Quiz!` 標籤且老師親口說會考（本份無）；`★★` = 有 `Quiz!` 標籤（含影片未講解之 `🔇` 頁，以及往年錄影稱「當年當堂不考」但老師強調重要之頁）；`★` = 無 `Quiz!` 標籤，但為考點推導基礎或課後數學練習題。

| 優先 | 投影片 | 要會什麼 | 老師原話（影片時間） |
|---|---|---|---|
| ★★ | p.9 🔴🔇 | 說明 NBC 是 QC 的特例；推導為何 NBC 決策邊界為二次曲線、如何比 QC 簡單（對角共變異數矩陣、無交叉項、參數從 $O(d^2)$ 降至 $O(d)$）；並理解存在快速 LOOCV 方法 | 影片未講解（於 p.8 結束，`21:44`）；含 `Quiz!` 標籤，且符合老師「數學容易考」原則 |
| ★★ | p.3 🔴⚪ | 寫出訓練階段（各維度以 1D Gaussian MLE 求 PDF、類別 PDF 為各維度連乘、實務取對數相加防下溢）與測試階段（乘上類別事前機率 $\Pr(C)$ 取 $\arg\max$）的公式與步驟 | 「我這邊又寫一個 quiz，抱歉，今天沒有考……不過你還是要知道……要做 training 要怎麼做、做 test 要怎麼做」（`04:57–05:09`，註：指當年當堂小考） |
| ★★ | p.8 🔴⚪ | 列出 NBC 優點（訓練與測試效率高、比 QC 穩健）與缺點（無法處理雙峰／多峰資料、決策邊界不如 QC 複雜），能畫出失敗案例（如同心圓或 XOR 分布） | 「quiz，但是今天不考，因為還有其他更好考的東西，但是我寫這邊不考，其實也是很重要……表示說還是相當重要，各位需要了解」（`21:17–21:36`，註：指當年當堂小考） |
| ★ | p.2 | 說明 NBC 三大假設（特徵獨立、樣本獨立、每維特徵由一維參數化 PDF 如 1D Gaussian 描述）與兩大特性 | 「一旦講到 independent……就可以把它連乘起來」「每一個維度……都由一個 1D Gaussian distribution 來控管」（`01:08–01:46`） |
| ★ | p.4–p.5 | 解釋由 1D 投影 PDF 相乘形成的 2D PDF 等高線必為**與座標軸平行的橢圓**，以及為何特徵高度相關（如身高與體重）時 NBC 邊界不夠理想 | 「畫出來的等高線都會是一個橢圓形，而且橢圓形的橫軸和縱軸都會和座標軸的 X 軸和 Y 軸……平行」（`13:28–14:45`） |
| ★ | p.11–p.12 🔇 | 給定 1D 與 2D 兩類別高斯 PDF，令 $P(C_1)f_1 = P(C_2)f_2$ 推導決策邊界方程式，驗證其為二次方程式、2D 無 $xy$ 交叉項，並指出 1D 的「合理決策邊界」 | 影片未講解（`21:44` 結束）；投影片課後數學練習，直接呼應 p.9「Why quadratic? / How simpler?」 |
| ★ | p.10、p.13 🔇 | 列舉使 NBC 不可用或失效的資料集型態（p.10），並推導原版 NBC 與快速法計算 LOOCV 的時間複雜度（p.13） | 影片未講解（`21:44` 結束）；投影片課後練習，呼應 p.8 缺點與 p.9 快速 LOOCV |

---

## 1. 單元簡介與名詞由來（p.1）｜影片 00:00–00:47

> 老師：「Naïve 不是一個好詞喔……你說這個人非常 naïve 事實上是在罵他，意思是這個人白目、什麼都搞不清楚……如果要說一個人天真無邪，不要用 naïve，要用 innocent。在這邊表達的意思就是用一個很簡單的方式就可以來進行分類。」（`00:12–00:39`）

- **全名**：Naïve Bayes Classifiers（簡稱 **NBC**，中文常譯「單純貝氏分類器」或「樸素貝氏分類器」）。
- **詞源**：*Naïve* 源自法文（帶有雙點符號 ï），在此指分類器做了一個非常「單純、直覺、簡化」的假設來完成分類（`00:43–00:47`）。

---

## 2. 核心假設與特性（p.2）｜影片 00:53–02:08

> 老師：「一旦講到 independent，它的意思就是說一旦是有機率的概念在裡面的話，它就可以把它連乘起來，就這個意思而已。」（`01:08–01:14`）
> 老師：「有些 assumption 雖然它違反這個 assumption，但是差一點也無所謂，一樣可以使用。」（`02:08`）

### 三大假設（Assumptions）

1. **特徵之間統計獨立（Statistical independency between features）**（`01:00–01:18`）
   - 聯合機率密度可以直接拆成各維度邊際機率密度的連乘。
   - 📝 **補充（精確說法）**：嚴格來說是**給定類別 $C$ 下的條件獨立（conditional independence）**，即 $p(x_1, x_2, \dots, x_d \mid C) = \prod_{j=1}^{d} p(x_j \mid C)$，而非不分類別的無條件獨立。
2. **樣本之間統計獨立（Statistical independency between samples）**（`01:20–01:28`）
   - 各筆訓練資料彼此獨立（i.i.d.），因此多筆樣本同時發生的聯合機率（即概似函數）可直接連乘，這是後續以 MLE 估計參數的數學基礎。
3. **每個特徵由各自的一維參數化 PDF 控制（Each feature governed by a feature-wise parameterized PDF, usually a 1D Gaussian）**（`01:32–01:46`）
   - 本課程討論的 NBC 為連續特徵的 **Gaussian Naive Bayes**，對每個類別 $C$ 的每一維特徵 $x_j$ 各配適一個一維常態分布 $\mathcal{N}(\mu_{j,C}, \sigma_{j,C}^2)$。

### 兩大特性（Characteristics）

- **Simple and easy（簡單直覺）**：計算與實作容易，這正是稱為 *naïve* 的原因（`01:50`）。
- **Highly successful in real-world applications regardless of the strong assumptions**：即使實務資料往往不完全滿足獨立假設，NBC 依然常有相當好的表現（`01:58–02:08`）。

---

## 3. 訓練與測試階段（p.3）🔴⚪｜影片 02:14–05:11

![p.3 Training and Test Stages of NBC](img/naive_bayes/p03.png)

> 老師：「先把資料投影到第一維找出它的 PDF，再投影到第二維找出 PDF，整體的 PDF 就會等於第一維的 PDF 乘上第二維的 PDF……最後要找進來一點屬於哪一類，就是算出它的 PDF，再乘上它的 prior。」（`02:55–03:43`）
> 老師：「我這邊又寫一個 quiz，抱歉，今天沒有考，直接跟你講今天沒有考這個東西，不過你還是要知道，就是資料進來，你要做 training 要怎麼做、做 test 要怎麼做。」（`04:57–05:09`）

### 投影片核心步驟與公式（直接作答範本）

1. **訓練階段（Training stage）**：辨識每個類別 $C$ 的機率密度函數 $\text{pdf}_C(\mathbf{x})$
   - 對每個類別 $C$ 與每個特徵維度 $j \in \{1, \dots, d\}$，將該類別資料投影到第 $j$ 維，利用**最大概似估計（MLE for 1D Gaussians）**估計一維高斯分布參數 $(\mu_{j,C}, \sigma_{j,C}^2)$。
   - 類別 $C$ 的整體 $d$ 維 PDF 為各維度一維特徵 PDF 的連乘積：
     $$\text{pdf}_C(\mathbf{x}) = \text{pdf}_{1,C}(x_1) \cdot \text{pdf}_{2,C}(x_2) \cdots \text{pdf}_{d,C}(x_d) = \prod_{j=1}^{d} \text{pdf}_{j,C}(x_j)$$
   - **投影片對話框提醒**：`In practice, we take log and sum...`（實務上會先取對數再相加，影片未口頭展開，見下方 📝 說明）。
   - 同時依訓練集各類別樣本比例估計類別事前機率 $\Pr(C)$。

2. **測試階段（Test stage）**：將測試樣本 $\mathbf{x}$ 指派至「事前機率 × 類別 PDF」最大的類別
   $$\widehat{C} = \arg\max_C \; \Pr(C) \cdot \text{pdf}_C(\mathbf{x})$$
   - **什麼是事前機率（Prior, $\Pr(C)$）？** 在還沒看到任何特徵資料之前，根據過去經驗或訓練集各類樣本比例，就知道事件發生的機率（`03:47–04:38`）。
   - **老師口述範例（預測地震，`03:55–04:29`）**：假設平均約 100 天發生一次有感地震，則 $\Pr(\text{Yes}) = 1\%$、 $\Pr(\text{No}) = 99\%$。因為各類別的 PDF 積分都為 $1$，並未包含各類別原本出現頻率的資訊，所以分類時必須乘上 prior 一起考量。

### 📝 補充推導：貝氏定理、1D Gaussian MLE 與 Log-Sum 技巧

1. **為何是最大化 $\Pr(C) \cdot \text{pdf}_C(\mathbf{x})$？（由貝氏定理推導）**
   給定測試樣本 $\mathbf{x} = (x_1, \dots, x_d)^T$，依貝氏定理（Bayes' theorem），其屬於類別 $C$ 的事後機率（posterior）為：
   $$P(C \mid \mathbf{x}) = \frac{\Pr(C)\, p(\mathbf{x} \mid C)}{p(\mathbf{x})}$$
   因分母 $p(\mathbf{x}) = \sum_k \Pr(C_k)\, p(\mathbf{x} \mid C_k) > 0$ 與待選類別 $C$ 無關，故最大事後機率（MAP）準則等價於：
   $$\widehat{C} = \arg\max_C P(C \mid \mathbf{x}) = \arg\max_C \Pr(C)\, p(\mathbf{x} \mid C)$$
   再代入條件獨立假設 $p(\mathbf{x} \mid C) = \text{pdf}_C(\mathbf{x}) = \prod_{j=1}^d \text{pdf}_{j,C}(x_j)$，即得投影片公式。

2. **一維高斯分布的 MLE 推導（MLE for 1D Gaussians）**
   設類別 $C$ 共有 $n_C$ 筆訓練樣本，第 $j$ 維特徵值為 $x_j^{(1)}, \dots, x_j^{(n_C)}$，且總訓練樣本數為 $N$。一維高斯 PDF 為：
   $$\text{pdf}_{j,C}(x) = \frac{1}{\sqrt{2\pi}\,\sigma_{j,C}} \exp\!\left(-\frac{(x - \mu_{j,C})^2}{2\sigma_{j,C}^2}\right)$$
   由樣本獨立假設，對數概似函數（log-likelihood）為：
   $$\ell(\mu, \sigma^2) = \sum_{i=1}^{n_C} \ln \text{pdf}_{j,C}\!\left(x_j^{(i)}\right) = -\frac{n_C}{2}\ln(2\pi) - \frac{n_C}{2}\ln(\sigma^2) - \frac{1}{2\sigma^2}\sum_{i=1}^{n_C}\left(x_j^{(i)} - \mu\right)^2$$
   分別對 $\mu$ 與 $\sigma^2$ 偏微分並令為 $0$：
   $$\frac{\partial \ell}{\partial \mu} = \frac{1}{\sigma^2}\sum_{i=1}^{n_C}\left(x_j^{(i)} - \mu\right) = 0 \implies \hat{\mu}_{j,C} = \frac{1}{n_C}\sum_{i=1}^{n_C} x_j^{(i)}$$
   $$\frac{\partial \ell}{\partial (\sigma^2)} = -\frac{n_C}{2\sigma^2} + \frac{1}{2(\sigma^2)^2}\sum_{i=1}^{n_C}\left(x_j^{(i)} - \mu\right)^2 = 0 \implies \hat{\sigma}_{j,C}^2 = \frac{1}{n_C}\sum_{i=1}^{n_C}\left(x_j^{(i)} - \hat{\mu}_{j,C}\right)^2$$
   而類別事前機率之 MLE 為 $\widehat{\Pr}(C) = \frac{n_C}{N}$。
   （註：MLE 的變異數分母為 $n_C$；若用樣本無偏變異數估計量，分母為 $n_C - 1$，樣本數大時差異極小，考試寫 MLE 公式時請寫分母 $n_C$。）

3. **為何實務上要「取 log 再相加」（In practice, we take log and sum...）？**
   - **防止數值下溢（numerical underflow）**：當維度 $d$ 很大時，許多小於 $1$ 的 PDF 值連乘會快速趨近 $0$，超出浮點數最小精度而全變 $0$，導致無法比大小。
   - **簡化運算且不改變極大值位置**：因 $\ln(\cdot)$ 為嚴格遞增函數，取對數後將連乘轉為連加，並可消去所有類別共有的常數 $-\frac{d}{2}\ln(2\pi)$：
     $$\widehat{C} = \arg\max_C \left[ \ln \Pr(C) + \sum_{j=1}^{d} \ln \text{pdf}_{j,C}(x_j) \right] = \arg\max_C \left[ \ln \Pr(C) - \sum_{j=1}^{d} \left( \ln \sigma_{j,C} + \frac{(x_j - \mu_{j,C})^2}{2\sigma_{j,C}^2} \right) \right]$$

4. **補充註記（與離散型 NBC / Laplace smoothing 的區別）**
   - 本課程的 NBC 針對**連續數值特徵**（Gaussian NBC），不會出現離散型文字分類中某詞計數為 $0$ 而需使用 Laplace smoothing 的問題；但連續型 NBC 若某類在某維度的變異數 $\hat{\sigma}_{j,C}^2 = 0$，會發生除以零（詳見第 10 節）。

### 📝 補充算例：2 類、2 維 Gaussian NBC 完整手算與事前機率翻轉示範

> 假設有 2 個類別（ $C_1$ 女性、 $C_2$ 男性），每類各有 5 筆訓練資料，特徵為 `(身高 cm, 體重 kg)`：
> - $C_1$（女性）： $(154,48), (158,52), (160,54), (162,56), (166,60)$
> - $C_2$（男性）： $(166,63), (172,69), (175,72), (178,75), (184,81)$
>
> 請用 NBC 預測測試樣本 $\mathbf{x} = (166, 60)$ 在 (a) 事前機率相等 $(0.5, 0.5)$，以及 (b) 事前機率不均 $(0.1, 0.9)$ 時分別屬於哪一類？

**Step 1：訓練階段（以 1D Gaussian MLE 求各類各維度平均與變異數，分母 $n_C = 5$）**
- $C_1$（女性）：
  - 身高： $\hat{\mu}_{1,1} = 160$， $\hat{\sigma}_{1,1}^2 = \frac{(-6)^2+(-2)^2+0^2+2^2+6^2}{5} = \frac{80}{5} = 16 \implies \hat{\sigma}_{1,1} = 4$
  - 體重： $\hat{\mu}_{2,1} = 54$， $\hat{\sigma}_{2,1}^2 = \frac{(-6)^2+(-2)^2+0^2+2^2+6^2}{5} = 16 \implies \hat{\sigma}_{2,1} = 4$
- $C_2$（男性）：
  - 身高： $\hat{\mu}_{1,2} = 175$， $\hat{\sigma}_{1,2}^2 = \frac{(-9)^2+(-3)^2+0^2+3^2+9^2}{5} = \frac{180}{5} = 36 \implies \hat{\sigma}_{1,2} = 6$
  - 體重： $\hat{\mu}_{2,2} = 72$， $\hat{\sigma}_{2,2}^2 = \frac{(-9)^2+(-3)^2+0^2+3^2+9^2}{5} = 36 \implies \hat{\sigma}_{2,2} = 6$

**Step 2：計算測試樣本 $\mathbf{x} = (166, 60)$ 在各類的 1D PDF 與聯合 2D PDF**
- 屬於 $C_1$（標準化分數 $z_1 = \frac{166-160}{4} = 1.5,\; z_2 = \frac{60-54}{4} = 1.5$）：
  - $\text{pdf}_{1,1}(166) = \frac{1}{\sqrt{2\pi}\cdot 4} e^{-\frac{1}{2}(1.5)^2} \approx 0.032379$
  - $\text{pdf}_{2,1}(60) = \frac{1}{\sqrt{2\pi}\cdot 4} e^{-\frac{1}{2}(1.5)^2} \approx 0.032379$
  - $\text{pdf}_{C_1}(\mathbf{x}) = 0.032379 \times 0.032379 \approx 1.0484 \times 10^{-3}$， $\ln \text{pdf}_{C_1}(\mathbf{x}) \approx -6.8605$
- 屬於 $C_2$（標準化分數 $z_1 = \frac{166-175}{6} = -1.5,\; z_2 = \frac{60-72}{6} = -2.0$）：
  - $\text{pdf}_{1,2}(166) = \frac{1}{\sqrt{2\pi}\cdot 6} e^{-\frac{1}{2}(-1.5)^2} \approx 0.021586$
  - $\text{pdf}_{2,2}(60) = \frac{1}{\sqrt{2\pi}\cdot 6} e^{-\frac{1}{2}(-2.0)^2} \approx 0.008998$
  - $\text{pdf}_{C_2}(\mathbf{x}) = 0.021586 \times 0.008998 \approx 1.9424 \times 10^{-4}$， $\ln \text{pdf}_{C_2}(\mathbf{x}) \approx -8.5464$

**Step 3：乘上事前機率（或取對數相加）進行決策**

| 情境 | 事前機率 $(\Pr(C_1), \Pr(C_2))$ | $C_1$ 分數（ $\Pr \cdot \text{pdf}$ ／ $\ln$ 值） | $C_2$ 分數（ $\Pr \cdot \text{pdf}$ ／ $\ln$ 值） | 分類結果 |
|---|---|---|---|---|
| (a) 均等事前機率 | $(0.5,\; 0.5)$ | $5.242 \times 10^{-4}$ ／ $-7.5536$ | $9.712 \times 10^{-5}$ ／ $-9.2395$ | **$C_1$（女性）** |
| (b) 偏斜事前機率 | $(0.1,\; 0.9)$ | $1.048 \times 10^{-4}$ ／ $-9.1631$ | $1.748 \times 10^{-4}$ ／ $-8.6518$ | **$C_2$（男性）** |

- 驗證重點：同一筆測試資料 $\mathbf{x} = (166, 60)$，雖然 $\text{pdf}_{C_1}(\mathbf{x}) > \text{pdf}_{C_2}(\mathbf{x})$（約 5.4 倍），但當事前機率嚴重傾斜至 $1:9$ 時，分類結果就會翻轉為 $C_2$——這正是老師強調測試階段不可漏寫 $\Pr(C)$ 的原因。

---

## 4. 範例一：Gender 資料集 1D PDF 與 MATLAB 實作（p.4）｜影片 05:17–12:54

![p.4 NBC for Gender Dataset (1/2)](img/naive_bayes/p04.png)

> 老師：「注意到在這裡不是機率值……它的是機率密度，算出來都是機率密度，機率密度越高表示它越容易屬於這一類。」（`07:47–07:58`）

### 資料與投影概念（`05:17–09:23`）

- **資料集（Gender dataset）**：共 10,000 筆外國人身高（height, cm）與體重（weight, kg）資料，男生（紅色）與女生（藍色）各 5,000 筆（`05:27–05:56`）。
- **重疊現象**：兩類點雲明顯重疊（有些男生較矮瘦、有些女生較高壯），因此需要機率模型協助分類（`05:58–06:05`）。
- **各維投影求 1D PDF**：
  - 分別把女生（class 1）與男生（class 2）的點投影到 X 軸（height）與 Y 軸（weight），各配適一條 1D Gaussian PDF，共得 4 條一維曲線（右圖）。
  - 任給一點 $(x, y)$，將其在該類別 X 軸與 Y 軸的機率密度相乘即得 2D 類別 PDF；因男女樣本各 5,000 人（事前機率相等），直接比較兩類 PDF 大小即可分類（`09:00–09:23`）。
- **右圖底部的散點說明（`12:21–12:54`）**：為了顯示各區間資料點的密集程度，繪圖時在 X 軸放真實特徵值，Y 軸則在底部小區間（如 $[0, 0.006]$）隨機拉開（jitter），避免全部點重疊在同一條水平線上看不出疏密。

### MATLAB Machine Learning Toolbox 程式碼說明（`09:30–12:16`）

```matlab
ds=prData('gender');
figure; dsScatterPlot(ds);
[nbcPrm, logLike, recogRate, hitIndex]=nbcTrain(ds);
figure; nbcPlot(ds, nbcPrm, '1dPdf');
```

- `ds`（dataset 結構，需先將老師網頁的 Machine Learning Toolbox 加入 MATLAB search path，`09:35–09:49`）：
  - `ds.input`： $2 \times 10000$ 矩陣，**每一個直行（column）代表一筆資料點**（`11:01–11:13`）。
  - `ds.output`： $1 \times 10000$ 向量，元素為 `1` 或 `2`，代表類別編號（`11:16–11:22`）。
- `nbcTrain(ds)` 四個輸出（`11:28–12:01`）：
  - `nbcPrm`：訓練辨識出來的 NBC 模型參數（各類別各維平均、標準差與事前機率）。
  - `logLike`：每筆資料的對數概似值（log-likelihood）。
  - `recogRate`：訓練集重新代回測試的辨識率（recognition rate）。
  - `hitIndex`：分類正確的資料索引（不在其中的即為分錯的點）。

---

## 5. 範例一：Gender 資料集 2D PDF、等高線與決策邊界（p.5）｜影片 12:57–15:57

![p.5 NBC for Gender Dataset (2/2)](img/naive_bayes/p05.png)

> 老師：「特別要注意的是，因為我們是由 X 軸有一個 PDF、Y 軸有一個 PDF 把它乘起來，所以畫出來的等高線都會是一個橢圓形，而且橢圓形的橫軸和縱軸都會和座標軸的 X 軸和 Y 軸平行。」（`13:28–13:51`）
> 老師：「你會發覺它切的其實不是很理想，它就這樣一刀把你切開來……如果以我來看的話，應該是比較像斜的嘛……但是就是因為它的 model 有它的局限。」（`14:13–14:42`）

### 核心幾何現象

1. **2D PDF 與軸對齊橢圓等高線（`12:57–14:05`）**
   - 將 X 軸與 Y 軸的 1D PDF 相乘後，可在 3D 空間畫出各類的鐘形曲面（左上圖），切出等高線（左下圖）則呈現橢圓形。
   - **關鍵性質**：因為獨立假設排除了特徵間的共變異數（無 $xy$ 交叉項），**等高線橢圓的長軸與短軸必然分別平行於 X 軸與 Y 軸**，絕不會傾斜！
2. **決策邊界與模型限制（`14:09–14:45`）**
   - 右圖顯示 NBC 切出的 **Quadratic decision boundary（二次決策邊界）**，是從左上往右下微彎的一條曲線。
   - **為何在 Gender 資料集切得不理想？** 因為身高與體重呈高度正相關，紅點（男）與藍點（女）沿著左下到右上斜向分佈；人類直覺會沿著兩群交界斜切（左下到右上），但 NBC 假設身高與體重獨立、無法表達斜向相關性，導致決策邊界幾乎垂直於資料延伸方向切開，分類效果不如能建模共變異數的分類器（如 QC）。
3. **高維空間的盲點（`15:20–15:57`）**
   - 2D 空間可以畫圖看出分類器好不好，但實務上若加入髮長、體脂率等 10 個特徵，每個人是 10 維空間中的一點，完全無法視覺化，必須依賴交叉驗證等定量評估與嘗試比較（trial and error）來挑選模型。

---

## 6. 範例二：Iris 鳶尾花資料集 1D PDF（p.6）｜影片 16:01–17:50

![p.6 NBC for Iris Dataset (1/2)](img/naive_bayes/p06.png)

> 老師：「鳶尾花我們的資料集合是有 150 朵的鳶尾花，每一朵抓四個 feature，然後又分成三類……我知道後面兩個比較有鑑別力，所以我們只看後面兩個……這樣才能夠把圖畫出來。」（`16:17–16:54`）

- **資料集**：經典 Iris 資料集，共 **150 筆**樣本、**4 維**特徵、**3 個類別**（Setosa 藍、Versicolor 紅、Virginica 綠，各 50 筆）。
- **特徵選取**：程式碼透過 `ds.input=ds.input(3:4, :);` 只保留鑑別力較高的後兩維特徵以便二維視覺化（`16:29–16:54`）。
- **1D PDF 配適**：將三類樣本各自投影到兩個座標軸，共配適出 $3 \times 2 = 6$ 條 1D Gaussian PDF（顏色一一對應：藍對藍、紅對紅、綠對綠，`17:06–17:34`）。
- 📝 **投影片圖表標示小誤（不影響 NBC 原理，讀圖時留意）**：
  - 程式碼 `ds.input=ds.input(3:4, :);` 實際擷取的是第 3、4 維特徵（**花瓣長度 petal length** 約 10–69 mm 與 **花瓣寬度 petal width** 約 1–25 mm），但未同步更新 `ds.inputName`，所以圖上 X/Y 軸仍印成前兩維名稱 `sepal length` 與 `sepal width`（p.7 與 p.9 亦同）。
  - 右側 6 張 1D PDF 子圖的 Y 軸標籤也因繪圖程式索引寫錯，左欄三類都印成 `(Setosa)`、右欄三類都印成 `(Versicolour)`；實際由上到下分別對應 class 1（藍）、class 2（紅）、class 3（綠）。

---

## 7. 範例二：Iris 鳶尾花資料集 2D PDF 與決策邊界（p.7）｜影片 17:53–19:24

![p.7 NBC for Iris Dataset (2/2)](img/naive_bayes/p07.png)

> 老師：「這點是綠色，但是在綠色範圍裡面，它卻被打一個 X，這是為什麼呢？是因為它有兩點，紅色和綠色剛好疊在一起，裡面有一點紅色被埋在綠色下面，所以它打 X 是跟你講說那一點分錯。」（`18:54–19:14`）

- **3 類 2D PDF 與等高線（上半部圖）**：將各類兩維的 1D PDF 相乘得三座 3D 鐘形曲面，其等高線同樣皆為**軸對齊橢圓**（`17:53–18:28`）。
- **決策邊界與誤分類點（下半部圖，`18:30–19:24`）**：
  - 標題標示 `6 error points denoted by "x".`（150 筆中分錯 6 筆，訓練集辨識率為 $\frac{150-6}{150} = 96.0\%$）。
  - 決策邊界為明顯的**二次曲線**（Quadratic decision boundary），將平面分為藍、紅、綠三個區域。
  - **特殊觀察**：圖中看似在綠色區域內也有一個綠色點被標 `x`，並非該綠點分錯，而是該座標同時有一筆紅點與一筆綠點完全重疊，壓在下方的紅點落在綠色區域而被判錯。
  - 程式碼透過 `ds.hitIndex=hitIndex;` 把正確索引塞回 `ds`，`nbcPlot(..., 'decBoundary')` 就會自動在錯誤點畫上 `x`。

---

## 8. NBC 的優點與缺點（p.8）🔴⚪｜影片 19:29–21:44

![p.8 Strength and Weakness of NBC](img/naive_bayes/p08.png)

> 老師：「優點：計算得很快……它比較 robust，robust than QC（quadratic classifier）……缺點，這是最大的一個缺點：如果資料不是集中在一起，而是散開在兩個地方，那你就死掉了，你就分不出來。」（`19:35–20:12`）
> 老師：「quiz，但是今天不考，因為還有其他更好考的東西，但是我寫這邊不考，其實也是很重要，我才會列出來，表示說還是相當重要，各位需要了解。」（`21:17–21:36`）

### 優點（Strength）

1. **訓練與測試效率極高（Efficient in training and test）**（`19:35–19:46`）
   - 若有 $d$ 維特徵，只需分別投影到 $d$ 個座標軸各算一次 1D Gaussian MLE（平均與變異數），再連乘（或取 log 相加）即可，不需計算 $d \times d$ 共變異數矩陣與其反矩陣。
2. **比 QC 更穩健（More robust than QC）**（老師口述補充，`19:49–19:53`，現行投影片文字已精簡但影片有講）
   - 📝 **補充原因**：NBC 每類只估計 $2d$ 個參數，遠少於 QC 的 $\frac{d(d+3)}{2}$ 個參數；當維度高或樣本數較少時，較不易過度擬合，也不會出現共變異數矩陣不可逆（奇異矩陣）的問題。

### 缺點（Weakness）

1. **無法處理雙峰／多峰資料（Not able to deal with bi-modal / multi-modal data）**（投影片紅字強調，最大缺點，`19:56–20:55`、`21:06–21:13`）
   - **Uni-modal（單峰，左圖 `random2`）**：每一類別只有一個最高點、集中成一團 → NBC 表現良好。
   - **Bi-modal / Multi-modal（雙峰／多峰，右圖 `nonlinearSeparable`）**：同一類別（例如藍色 `output-1` 或紅色 `output-2`）分散在多個不相連的群集（類似 XOR 棋盤格）→ 每個類別硬用**單一**高斯分布去套，完全無法正確切割。
   - **老師手畫範例（同心圓／包覆型資料，`20:14–20:45`）**：假設「X」類別在外圈包住「O」類別，將「X」投影到 X 軸與 Y 軸後，算出的 1D PDF 會涵蓋整個中間區域，導致內圈的「O」被整個包覆而嚴重誤判。
   - 📝 **補充（如何改善多峰問題）**：若單一類別為多峰分布，可改用 **GMM（高斯混合模型，Gaussian Mixture Model）**以多個高斯分布的加權和對每個類別建模，或改用 KNN、核函數 SVM 等非線性分類器。
2. **決策邊界的複雜度不如 QC（Class boundary not as complex as QC）**（老師口述補充，`20:58–21:05`）
   - 因為缺乏特徵間交叉項（ $x_j x_k$），NBC 的二次決策邊界無法任意旋轉傾斜（見下節 p.9 比較）。

---

## 9. NBC 與 QC（二次分類器）比較（p.9）🔴🔇｜影片未講解

![p.9 NBC vs. QC](img/naive_bayes/p09.png)

> 🔇 **影片於 p.8 結尾處（`21:44`）結束，本頁並未在影片中講解**；但本頁有 `Quiz!` 標籤，且三個要點直接對應數學推導與比較，以下以 📝 補齊完整可作答內容。

### 📝 完整詳解（逐題對應投影片三個重點）

#### 1. 為什麼說 NBC 是 QC（Quadratic Classifier）的簡化特例？

- **QC（二次分類器／QDA）**假設每個類別 $C$ 服從一般的 $d$ 維**多變數高斯分布（Multivariate Gaussian）** $\mathcal{N}(\boldsymbol{\mu}_C, \boldsymbol{\Sigma}_C)$，其中 $\boldsymbol{\Sigma}_C \in \mathbb{R}^{d \times d}$ 為對稱正定的**完整共變異數矩陣（full covariance matrix）**：
  $$\text{pdf}_C^{\text{QC}}(\mathbf{x}) = \frac{1}{(2\pi)^{d/2}\det(\boldsymbol{\Sigma}_C)^{1/2}} \exp\!\left(-\frac{1}{2}(\mathbf{x} - \boldsymbol{\mu}_C)^T \boldsymbol{\Sigma}_C^{-1} (\mathbf{x} - \boldsymbol{\mu}_C)\right)$$
- 若將共變異數矩陣限制為**對角矩陣（diagonal covariance matrix）**，即令所有不同特徵間的共變異數為 $0$（條件獨立）：
  $$\boldsymbol{\Sigma}_C^{\text{NBC}} = \operatorname{diag}\!\left(\sigma_{1,C}^2, \sigma_{2,C}^2, \dots, \sigma_{d,C}^2\right)$$
  則 $\det(\boldsymbol{\Sigma}_C^{\text{NBC}}) = \prod_{j=1}^d \sigma_{j,C}^2$ 且 $(\boldsymbol{\Sigma}_C^{\text{NBC}})^{-1} = \operatorname{diag}(1/\sigma_{1,C}^2, \dots, 1/\sigma_{d,C}^2)$，代入 QC 公式即完全退化為 NBC：
  $$\text{pdf}_C^{\text{NBC}}(\mathbf{x}) = \prod_{j=1}^{d} \frac{1}{\sqrt{2\pi}\,\sigma_{j,C}} \exp\!\left(-\frac{(x_j - \mu_{j,C})^2}{2\sigma_{j,C}^2}\right)$$
  因此 **NBC 就是把 QC 的共變異數矩陣強制對角化後的特例**。

#### 2. 為什麼 NBC 的決策邊界是二次的？（Why?）

令兩類別 $C_1, C_2$ 的事後分數相等 $\Pr(C_1)\,\text{pdf}_{C_1}(\mathbf{x}) = \Pr(C_2)\,\text{pdf}_{C_2}(\mathbf{x})$，兩邊取自然對數 $\ln$ 並消去 $-\frac{d}{2}\ln(2\pi)$：
$$\ln \Pr(C_1) - \sum_{j=1}^d \ln\sigma_{j,1} - \frac{1}{2}\sum_{j=1}^d \frac{(x_j - \mu_{j,1})^2}{\sigma_{j,1}^2} = \ln \Pr(C_2) - \sum_{j=1}^d \ln\sigma_{j,2} - \frac{1}{2}\sum_{j=1}^d \frac{(x_j - \mu_{j,2})^2}{\sigma_{j,2}^2}$$
移項整理得：
$$\sum_{j=1}^{d} \underbrace{\frac{1}{2}\left(\frac{1}{\sigma_{j,2}^2} - \frac{1}{\sigma_{j,1}^2}\right)}_{a_j} x_j^2 + \sum_{j=1}^{d} \underbrace{\left(\frac{\mu_{j,1}}{\sigma_{j,1}^2} - \frac{\mu_{j,2}}{\sigma_{j,2}^2}\right)}_{b_j} x_j + c = 0$$
- 只要至少有一維滿足 $\sigma_{j,1} \neq \sigma_{j,2}$，對應的 $x_j^2$ 係數 $a_j \neq 0$，方程式最高次方為 $2$，故決策邊界為**二次曲線／二次超曲面**（2D 中為圓、橢圓、拋物線或雙曲線）。
- **特例**：若所有維度皆滿足 $\sigma_{j,1} = \sigma_{j,2}$，則所有 $a_j = 0$，決策邊界退化為**線性超平面**。

#### 3. 與 QC 同為二次邊界，但如何「更簡單」？（How?）

| 比較項目 | NBC（單純貝氏分類器） | QC（二次分類器） |
|---|---|---|
| 共變異數矩陣 $\boldsymbol{\Sigma}_C$ | **對角矩陣**（只估計對角線變異數，忽略特徵相關性） | **完整對稱矩陣**（估計所有變異數與共變異數） |
| 二次決策邊界特徵 | **無交叉項 $x_j x_k$**（ $j \neq k$），主軸必與座標軸平行，無法旋轉 | **含交叉項 $x_j x_k$**，二次曲線可任意旋轉傾斜以貼合資料相關方向 |
| 每類別 PDF 參數個數 | $2d$（ $d$ 個平均 ＋ $d$ 個變異數） | $d + \frac{d(d+1)}{2} = \frac{d(d+3)}{2}$ |
| $K$ 類別總 PDF 參數（含 $K-1$ 個事前機率） | $2Kd$（含 prior： $2Kd + K - 1$） | $\frac{Kd(d+3)}{2}$（含 prior： $\frac{Kd(d+3)}{2} + K - 1$） |
| 單類別訓練與反矩陣成本 | 只需各維度獨立算平均與變異數，無須矩陣求逆（ $O(n_C d)$） | 需估計 $d \times d$ 矩陣並求反矩陣與行列式（ $O(n_C d^2 + d^3)$） |
| 小樣本／高維度穩健性 | 較穩健（不易過度擬合；只要每維 $\sigma_{j,C} > 0$ 即可） | 容易過度擬合；當 $n_C \le d$ 時 $\boldsymbol{\Sigma}_C$ 必為奇異矩陣（不可逆） |

- **參數個數具體對照（以 2 類 $K=2$ 為例）**：
  - $d = 2$：NBC 需 $8$ 個 PDF 參數，QC 需 $10$ 個（1.25 倍）。
  - $d = 10$：NBC 需 $40$ 個 PDF 參數，QC 需 $130$ 個（3.25 倍）。
  - $d = 100$：NBC 需 $400$ 個 PDF 參數，QC 需 $10,300$ 個（**25.75 倍**）！
- **觀察投影片下方 Iris 比較圖**：左圖 NBC 的紅色（class 2）區域膨脹且軸向對齊，無法沿斜對角緊貼紅點；右圖 QC 因為納入兩特徵的正相關性，畫出一條**傾斜的細長橢圓**緊密包覆紅色群集，邊界貼合度明顯更佳。

#### 4. 快速留一法交叉驗證（Fast LOOCV）

- 無論 NBC 或 QC，計算留一法交叉驗證（LOOCV）都不需要每留出一筆資料就重掃整個訓練集重訓模型：
  - **NBC** 可利用一階和、二階和（充分統計量）在 $O(d)$ 時間內直接扣掉單一樣本更新該類平均與變異數（詳細公式與複雜度見第 13 節）。
  - **QC** 則可利用 **Sherman–Morrison rank-1 downdate 公式**更新 $\boldsymbol{\Sigma}_C^{-1}$ 與行列式 $\det(\boldsymbol{\Sigma}_C)$，避免每次重做 $O(d^3)$ 矩陣反矩陣。

---

## 10. 練習一：使 NBC 不可用的資料集（p.10）🔇｜影片未講解

> **原題**：*What kinds of datasets will make NBC not usable?*
> 🔇 影片未講解，以下為 📝 完整作答整理。

### 📝 完整作答（分成「數學上無法計算」與「模型假設崩壞導致失效」兩大類）

1. **數學上直接無法使用（數值無法定義／除以零）**：
   - **某類別在任一特徵維度上變異數為 $0$（ $\sigma_{j,C} = 0$）**：例如該維度是常數特徵（所有同類樣本該特徵值完全相等），或某類別樣本數 $n_C \le 1$。此時高斯 PDF 分母 $\sqrt{2\pi}\,\sigma_{j,C} = 0$，導致除以零（`Inf` 或 `NaN`），整體連乘 PDF 無法計算。
   - **含缺漏值（Missing values）或未編碼之非數值／類別型特徵**：Gaussian NBC 需要實數特徵計算平均與變異數，直接輸入 `NaN` 或文字類別會無法運算（須先補值或改採離散型 Categorical/Multinomial NBC）。

2. **模型假設嚴重違背導致分類器失效（無法區分類別）**：
   - **雙峰／多峰資料（Bi-modal / Multi-modal datasets）**（對應 p.8）：例如 XOR 棋盤格分布或同心圓（外圈包內圈）資料，單一高斯分布會將平均落在兩群之間的空白區、變異數過度撐大，導致嚴重誤判。
   - **各維度邊際分布完全相同、僅差在特徵相關性的資料（強烈違反條件獨立）**：
     - **📝 Python 驗證反例（X 型交叉資料）**：
       - $C_1$（正相關）： $(-2,-2), (-1,-1), (1,1), (2,2)$
       - $C_2$（負相關）： $(-2,2), (-1,1), (1,-1), (2,-2)$
       - 兩類在 X 軸與 Y 軸的 MLE 平均值皆為 $(0, 0)$、變異數皆為 $(2.5, 2.5)$！NBC 算出的兩個 2D PDF **完全一模一樣**，對任何測試點都完全無法區分（而 QC 因有共變異數項可輕易區分）。
   - **嚴重偏態、重尾或含極端離群值（Outliers）的非高斯資料**：1D Gaussian MLE 對極端值高度敏感，平均與變異數會被大幅拉偏，使決策邊界失真。

---

## 11. 練習二：單維輸入 NBC 的決策邊界推導（p.11）🔇｜影片未講解

![p.11 Exercise: Decision Boundary of Single-input NBC](img/naive_bayes/p11.png)

> **原題**：*The PDFs of two-class single-input NBC can be described by the following two equations. What is the reasonable decision boundary?*
> $$f_1(x) = \frac{1}{\sqrt{2\pi}\sigma_1} e^{-\frac{1}{2}\left(\frac{x-\mu_1}{\sigma_1}\right)^2}, \qquad f_2(x) = \frac{1}{\sqrt{2\pi}\sigma_2} e^{-\frac{1}{2}\left(\frac{x-\mu_2}{\sigma_2}\right)^2}$$
> 🔇 影片未講解，以下為 📝 完整推導與驗算算例。

### 📝 完整推導

設兩類別事前機率為 $P_1 = \Pr(C_1)$、 $P_2 = \Pr(C_2)$（若題目未給事前機率，通常假設均等事前機率 $P_1 = P_2$，此時下方公式中 $\ln\frac{P_1}{P_2} = 0$）。令 $P_1 f_1(x) = P_2 f_2(x)$，兩邊取自然對數 $\ln$ 並消去 $-\ln\sqrt{2\pi}$：
$$\ln P_1 - \ln \sigma_1 - \frac{(x-\mu_1)^2}{2\sigma_1^2} = \ln P_2 - \ln \sigma_2 - \frac{(x-\mu_2)^2}{2\sigma_2^2}$$
同乘以 $-2\sigma_1^2\sigma_2^2$ 並移項整理成一元二次方程式 $Ax^2 + Bx + C = 0$：
$$\underbrace{(\sigma_2^2 - \sigma_1^2)}_{A} x^2 + \underbrace{2(\mu_2\sigma_1^2 - \mu_1\sigma_2^2)}_{B} x + \underbrace{\left(\mu_1^2\sigma_2^2 - \mu_2^2\sigma_1^2 - 2\sigma_1^2\sigma_2^2 \ln\frac{P_1\sigma_2}{P_2\sigma_1}\right)}_{C} = 0$$

#### 分情況討論

1. **情況一： $\sigma_1 = \sigma_2 = \sigma$（兩類標準差相等）**
   - 二次項係數 $A = 0$，退化為一次方程式，有**唯一解**：
     $$x^* = \frac{\mu_1 + \mu_2}{2} - \frac{\sigma^2}{\mu_1 - \mu_2}\ln\frac{P_1}{P_2}$$
   - 當 $P_1 = P_2$ 時，決策邊界就是兩平均值的正中點： $x^* = \frac{\mu_1 + \mu_2}{2}$。

2. **情況二： $\sigma_1 \neq \sigma_2$（兩類標準差不相等）**
   - 以公式解求得根為：
     $$x^* = \frac{(\mu_1\sigma_2^2 - \mu_2\sigma_1^2) \pm \sigma_1\sigma_2\sqrt{(\mu_1 - \mu_2)^2 + 2(\sigma_2^2 - \sigma_1^2)\ln\frac{P_1\sigma_2}{P_2\sigma_1}}}{\sigma_2^2 - \sigma_1^2}$$
   - 當 $P_1 = P_2$ 時， $(\sigma_2^2 - \sigma_1^2)\ln\frac{\sigma_2}{\sigma_1} > 0$（不論 $\sigma_2 > \sigma_1$ 或 $\sigma_2 < \sigma_1$ 皆恆為正），故根號內恆大於 $0$，**必有兩個相異實根** $x_1^*, x_2^*$！

#### 為什麼題目問「What is the *reasonable* decision boundary（合理的決策邊界）」？

- 當 $\sigma_1 \neq \sigma_2$ 時，兩個高斯 PDF 曲線會有**兩個交點**：
  - **第一個交點**：兩類分得夠開時，落在 $\mu_1$ 與 $\mu_2$ **之間**（兩群資料的主要交界）。 $P_1 = P_2$ 時的條件是 $\dfrac{(\mu_1-\mu_2)^2}{2\sigma_{\text{小}}^2} > \ln\dfrac{\sigma_{\text{大}}}{\sigma_{\text{小}}}$。
  - **第二個交點**落在標準差較小那一類的**外側極遠尾巴處**（因標準差較大的高斯尾巴衰減較慢，在極遠處密度反而會再度超越標準差較小的那一類）。
- 若嚴格按數學貝氏決策（MAP），兩個交點都是決策邊界（將數線切成三段，例如 $C_2 \to C_1 \to C_2$）；但在實務上若要挑選**單一合理的門檻切點**來區分兩類，**最合理的決策邊界就是介於 $\mu_1$ 與 $\mu_2$ 之間的那個根**！
- ⚠️ **例外**：若兩平均太近、標準差又差很多，上面的條件不成立，兩個根都會落在兩平均之外。例如 $\mu_1=0,\sigma_1=1$、 $\mu_2=0.1,\sigma_2=5$ 時，兩根約為 $-1.835$ 與 $1.827$。這時沒有「中間的根」可選，要兩個根一起用：兩根之間判給標準差較小的類別，外側判給標準差較大的類別。

### 📝 Python 驗算數值例

設 $\mu_1 = 0,\; \sigma_1 = 1$； $\mu_2 = 4,\; \sigma_2 = 2$，且均等事前機率 $P_1 = P_2 = 0.5$：
- $A = 2^2 - 1^2 = 3$
- $B = 2(4\cdot 1 - 0\cdot 4) = 8$
- $C = 0 - 16(1) - 2(1)(4)\ln(2) = -16 - 8\ln 2 \approx -21.5452$
- 解 $3x^2 + 8x - 21.5452 = 0$ 得兩實根：
  - $x_1^* = \frac{-8 + \sqrt{64 - 4(3)(-21.5452)}}{6} \approx \mathbf{1.6599}$（落在 $\mu_1 = 0$ 與 $\mu_2 = 4$ 之間 → **合理的單一決策邊界**！）
  - $x_2^* = \frac{-8 - \sqrt{64 - 4(3)(-21.5452)}}{6} \approx \mathbf{-4.3266}$（落在 $C_1$ 左側超過 4 倍標準差的極遠尾巴處，在此以左 $f_2(x) > f_1(x)$）
- 驗算： $f_1(1.6599) = f_2(1.6599)$ 誤差 $< 10^{-15}$； $f_1(-4.3266) = f_2(-4.3266)$ 誤差 $< 10^{-19}$。

---

## 12. 練習三：二維輸入 NBC 的決策邊界推導（p.12）🔇｜影片未講解

![p.12 Exercise: Decision Boundary of Two-input NBC](img/naive_bayes/p12.png)

> **原題**：*Two PDFs of the two-input NBC*
> $$f_1(x, y) = \frac{1}{\sqrt{2\pi}\sigma_{x_1}} e^{-\frac{1}{2}\left(\frac{x-\mu_{x_1}}{\sigma_{x_1}}\right)^2} \frac{1}{\sqrt{2\pi}\sigma_{y_1}} e^{-\frac{1}{2}\left(\frac{y-\mu_{y_1}}{\sigma_{y_1}}\right)^2}$$
> $$f_2(x, y) = \frac{1}{\sqrt{2\pi}\sigma_{x_2}} e^{-\frac{1}{2}\left(\frac{x-\mu_{x_2}}{\sigma_{x_2}}\right)^2} \frac{1}{\sqrt{2\pi}\sigma_{y_2}} e^{-\frac{1}{2}\left(\frac{y-\mu_{y_2}}{\sigma_{y_2}}\right)^2}$$
> 🔇 影片未講解，以下為 📝 完整推導、圓錐曲線分類與驗算算例。

### 📝 完整推導

設兩類事前機率為 $P_1, P_2$（均等時 $\ln\frac{P_1}{P_2} = 0$），令 $P_1 f_1(x, y) = P_2 f_2(x, y)$，兩邊取自然對數 $\ln$ 並消去 $-\ln(2\pi)$：
$$\ln P_1 - \ln(\sigma_{x_1}\sigma_{y_1}) - \frac{(x-\mu_{x_1})^2}{2\sigma_{x_1}^2} - \frac{(y-\mu_{y_1})^2}{2\sigma_{y_1}^2} = \ln P_2 - \ln(\sigma_{x_2}\sigma_{y_2}) - \frac{(x-\mu_{x_2})^2}{2\sigma_{x_2}^2} - \frac{(y-\mu_{y_2})^2}{2\sigma_{y_2}^2}$$
全部移項至左側並依 $x, y$ 次方整理：
$$a_x x^2 + a_y y^2 + b_x x + b_y y + c = 0$$
各項係數為：
- $a_x = \frac{1}{2}\left(\frac{1}{\sigma_{x_2}^2} - \frac{1}{\sigma_{x_1}^2}\right)$
- $a_y = \frac{1}{2}\left(\frac{1}{\sigma_{y_2}^2} - \frac{1}{\sigma_{y_1}^2}\right)$
- $b_x = \frac{\mu_{x_1}}{\sigma_{x_1}^2} - \frac{\mu_{x_2}}{\sigma_{x_2}^2}$
- $b_y = \frac{\mu_{y_1}}{\sigma_{y_1}^2} - \frac{\mu_{y_2}}{\sigma_{y_2}^2}$
- $c = \frac{1}{2}\left(\frac{\mu_{x_2}^2}{\sigma_{x_2}^2} - \frac{\mu_{x_1}^2}{\sigma_{x_1}^2} + \frac{\mu_{y_2}^2}{\sigma_{y_2}^2} - \frac{\mu_{y_1}^2}{\sigma_{y_1}^2}\right) + \ln\left(\frac{P_1 \sigma_{x_2}\sigma_{y_2}}{P_2 \sigma_{x_1}\sigma_{y_1}}\right)$

### 關鍵結論（直接呼應 p.9「Why quadratic? / How simpler?」）

1. **為二次曲線**：最高次項為 $x^2$ 與 $y^2$（一般圓錐曲線）。
2. **完全不含 $xy$ 交叉項**（ $xy$ 係數恆為 $0$）：因此不論曲線是橢圓、拋物線或雙曲線，其對稱軸必**平行於 $x$ 軸與 $y$ 軸**，不會旋轉傾斜（這是比 QC 簡單的核心數學理由）。

### 依二次項係數 $(a_x, a_y)$ 判斷決策邊界形狀

| 條件 | 標準差關係 | 決策邊界幾何形狀 |
|---|---|---|
| $a_x = 0$ 且 $a_y = 0$ | $\sigma_{x_1} = \sigma_{x_2}$ 且 $\sigma_{y_1} = \sigma_{y_2}$ | **直線（Linear）** |
| $a_x = a_y \neq 0$ | 兩維變異數倒數差相同（例如兩類各向同性但尺度不同） | **圓（Circle）** |
| $a_x \cdot a_y > 0$ 且 $a_x \neq a_y$ | 兩維標準差大小方向一致（如 $\sigma_{x_1}<\sigma_{x_2}$ 且 $\sigma_{y_1}<\sigma_{y_2}$） | **軸對齊橢圓（Ellipse）**（如 p.7 Iris 的藍／紅邊界） |
| $a_x \cdot a_y < 0$ | 兩維標準差大小方向相反（一維 $\sigma_1<\sigma_2$、另一維 $\sigma_1>\sigma_2$） | **軸對齊雙曲線（Hyperbola）** |
| $a_x, a_y$ 恰有一個為 $0$ | 一維標準差相等、另一維不相等 | **軸對齊拋物線（Parabola）** |

### 📝 Python 驗算數值例（圓形決策邊界）

設 $C_1$： $(\mu_{x_1},\mu_{y_1})=(0,0),\; (\sigma_{x_1},\sigma_{y_1})=(1,1)$； $C_2$： $(\mu_{x_2},\mu_{y_2})=(3,0),\; (\sigma_{x_2},\sigma_{y_2})=(2,2)$，且 $P_1 = P_2$：
- $a_x = a_y = \frac{1}{2}\left(\frac{1}{4}-1\right) = -\frac{3}{8}$
- $b_x = 0 - \frac{3}{4} = -\frac{3}{4}$， $b_y = 0$
- $c = \frac{1}{2}\left(\frac{9}{4}\right) + \ln\frac{2\cdot 2}{1\cdot 1} = \frac{9}{8} + \ln 4$
- 代入並同乘 $-\frac{8}{3}$ 後配方：
  $$x^2 + y^2 + 2x - 3 - \frac{8}{3}\ln 4 = 0 \implies (x + 1)^2 + y^2 = 4 + \frac{8}{3}\ln 4 \approx 7.6968$$
- 決策邊界是以 $(-1, 0)$ 為圓心、半徑 $r \approx 2.7743$ 的**圓**；驗算圓上點 $(1.7743, 0)$： $f_1(1.7743, 0) = f_2(1.7743, 0) \approx 3.2976 \times 10^{-2}$（誤差 $< 10^{-16}$）。

---

## 13. 練習四：NBC 留一法交叉驗證（LOOCV）的計算複雜度（p.13）🔇｜影片未講解

> **原題**：*We can use an fast method to compute LOOCV. What is the complexity of LOOCV using the original NBC and the fast method?*
> 🔇 影片未講解，以下為 📝 完整數學推導、複雜度分析與手算驗算。

### 📝 符號定義

設資料集共有 $N$ 筆訓練樣本、特徵維度為 $d$、類別總數為 $K$，第 $c$ 類有 $n_c$ 筆樣本（ $\sum_{c=1}^K n_c = N$，且 $K \le N$）。

### 1. 原版 NBC 的 LOOCV（Original / Brute-force LOOCV）

每次留出 1 筆樣本 $\mathbf{x}^{(i)}$ 當測試資料，用剩下 $N - 1$ 筆樣本**從頭重新訓練** NBC，再測試 $\mathbf{x}^{(i)}$，共做 $N$ 次：
- **單回合訓練**：掃過 $N - 1$ 筆樣本的 $d$ 個特徵以重算各類平均與變異數 $\implies O(Nd)$。
- **單回合測試**：計算 $\mathbf{x}^{(i)}$ 對 $K$ 個類別、每類 $d$ 個維度的 log-PDF 並取最大 $\implies O(Kd)$。
- **$N$ 回合總時間複雜度**：
  $$O\!\left(N \cdot (Nd + Kd)\right) = O(N^2 d + NKd) = \mathbf{O(N^2 d)}$$
  （因通常 $K \le N$，由 $O(N^2 d)$ 主導。）

### 2. 快速 NBC 的 LOOCV（Fast Method：充分統計量／Rank-1 Downdate）

**核心想法**：先用全部 $N$ 筆資料一次算出每個類別 $c$、每個維度 $j$ 的樣本數 $n_c$、一階總和 $S_{j,c}$ 與二階總和 $Q_{j,c}$（或直接保留全資料平均 $\mu_{j,c}$ 與 MLE 變異數 $\sigma_{j,c}^2$）：
$$S_{j,c} = \sum_{m \in C_c} x_j^{(m)}, \qquad Q_{j,c} = \sum_{m \in C_c} \left(x_j^{(m)}\right)^2$$
（全資料初始化只需掃過一次，複雜度 **$O(Nd)$**。）

當留出屬於類別 $c$ 的第 $i$ 筆樣本 $\mathbf{x}^{(i)}$ 時（須 $n_c \ge 2$）：
- **其他類別 $c' \neq c$**：參數 $(\mu_{j,c'}, \sigma_{j,c'}^2)$ **完全不變**，事前機率改為 $\frac{n_{c'}}{N-1}$。
- **僅針對所屬類別 $c$**：不需重掃該類所有資料，直接以 **$O(1)$／維（共 $O(d)$）**扣除該筆樣本，更新留一後的 MLE 平均與變異數（事前機率為 $\frac{n_c - 1}{N - 1}$）：
  - **充分統計量寫法**：
    $$\mu_{j,c}^{(-i)} = \frac{S_{j,c} - x_j^{(i)}}{n_c - 1}, \qquad \left(\sigma_{j,c}^{(-i)}\right)^2 = \frac{Q_{j,c} - \left(x_j^{(i)}\right)^2}{n_c - 1} - \left(\mu_{j,c}^{(-i)}\right)^2$$
  - **等價且數值更穩定的直接更新寫法**（避免大數相減造成精度流失）：
    $$\mu_{j,c}^{(-i)} = \frac{n_c \mu_{j,c} - x_j^{(i)}}{n_c - 1}, \qquad \left(\sigma_{j,c}^{(-i)}\right)^2 = \frac{n_c}{n_c - 1}\sigma_{j,c}^2 - \frac{n_c}{(n_c - 1)^2}\left(x_j^{(i)} - \mu_{j,c}\right)^2$$

#### 快速法總時間複雜度拆解

- **步驟 1（預計算全資料統計量）**： $O(Nd)$
- **步驟 2（ $N$ 回合留一參數更新）**：每回合只更新所屬類別 $c$ 的 $d$ 個維度 $\implies N \times O(d) = O(Nd)$
- **步驟 3（ $N$ 回合留一測試評估）**：每回合計算該留出樣本對 $K$ 個類別各 $d$ 維的 log-PDF 並比大小 $\implies N \times O(Kd) = O(NKd)$
- **總時間複雜度**：
  $$O(Nd + Nd + NKd) = \mathbf{O(NKd)}$$
  （若將類別數 $K$ 視為常數，則為 **$O(Nd)$**！）

### 複雜度比較總表

| 方法 | 預計算 | 每回合訓練／更新 | 每回合測試 | 總時間複雜度 | 總複雜度（ $K$ 視為常數） |
|---|---|---|---|---|---|
| 原版 LOOCV（Original NBC） | — | $O(Nd)$ | $O(Kd)$ | **$O(N^2 d)$** | **$O(N^2 d)$** |
| 快速 LOOCV（Fast Method） | $O(Nd)$ | $O(d)$ | $O(Kd)$ | **$O(NKd)$** | **$O(Nd)$** |

- **結論**：快速法將時間複雜度對樣本數 $N$ 的相依性從**平方級 $O(N^2 d)$ 降為線性級 $O(NKd)$（ $K$ 固定時為 $O(Nd)$）**，當資料量 $N$ 龐大（如 Gender 資料集 $N = 10,000$）時，速度可提升數千倍。

### 📝 Python 驗算：快速更新公式手算驗證

設類別 $c$ 在某一維度有 $n_c = 4$ 筆資料 $\{2, 4, 6, 8\}$：
- 全資料統計量： $S = 20$、 $Q = 2^2+4^2+6^2+8^2 = 120$、 $\mu = 5$、MLE 變異數 $\sigma^2 = \frac{120}{4} - 5^2 = 5$。
- **留出第 4 筆 $x^{(4)} = 8$**：
  - **原版重算**（剩 $\{2, 4, 6\}$）： $\mu^{(-4)} = \frac{2+4+6}{3} = 4$， $\left(\sigma^{(-4)}\right)^2 = \frac{(2-4)^2+(4-4)^2+(6-4)^2}{3} = \frac{8}{3} \approx 2.6667$。
  - **充分統計量快速法**： $\mu^{(-4)} = \frac{20 - 8}{3} = 4$， $\left(\sigma^{(-4)}\right)^2 = \frac{120 - 64}{3} - 4^2 = \frac{56}{3} - 16 = \frac{8}{3} \approx 2.6667$。
  - **數值穩定快速法**： $\left(\sigma^{(-4)}\right)^2 = \frac{4}{3}(5) - \frac{4}{9}(8 - 5)^2 = \frac{20}{3} - 4 = \frac{8}{3} \approx 2.6667$。
- 三種方式結果完全一致（Python 隨機 30 筆 4 維 3 類資料測試，全體預測 100% 相同，log-score 最大浮點誤差 $< 10^{-13}$）。
