# Performance Indices for Classification（分類效能指標）筆記

> 來源：`Performance indices for classification.pptx`（共 19 頁）＋ `Performance indices for classification.srt`（影片約 1:01:00）
> 講者：張智星教授｜課前預習影片

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🎤 | 老師在影片中親口說會考 |
| 🔇 | 投影片有，但影片中沒有講解 |
| 📝 | 補充的推導、算例、更正或作答範本，不是投影片原文 |

> ⚠️ **錄影年份與考試範圍提醒**：本片為張老師**往年的課前預習錄影**（投影片首頁日期為 `2024/3/20`，頁尾總頁數標為 `/16`，且老師在 `1:00:42` 說「後面是三個 exercise，我們就先停到這裡」，代表後續又補加了練習題至 19 頁）。片中提到的「這就是我們的 quiz 題會考的」（54:24）指當時學期的測驗；本學期實際考試範圍請以今年課堂公告為準。依老師出題慣例（「只要是數學都是容易考的東西」），本份投影片的混淆矩陣計算、ROC／DET／PRC 曲線繪製與端點、成本敏感門檻值與 Lift Chart 練習題皆為核心考點。

---

## 🔴 考點總覽

★★★ = 有 Quiz 標籤且老師親口說會考；★★ = 投影片有 Quiz 標籤（影片未再額外口頭強調必考）；★ = 無 Quiz 標籤，但為其他考點的解題基礎或對應計算練習題（本影片未明確排除任何章節）。

| 優先 | 投影片 | 要會什麼 | 老師原話（影片時間） |
|---|---|---|---|
| ★★★ | p.11 🔴🎤 | 說明 PRC 與 AUPRC 的定義與特性（通常不平滑），並精確回答 **PRC 的兩個端點（endpoints）在哪裡**、為何不同於 ROC／DET | 「我問你 Endpoint 在哪裡……你可以想一下，這就是我們的 quiz 題會考的。那 Endpoint 就不會是 (0, 1) 或是 (1, 0)，就會比較特別一點」（54:17–54:36） |
| ★★ | p.5 🔴 | 從混淆矩陣寫出 Accuracy、TPR（Sensitivity / Hit rate / Recall）、TNR（Specificity / Selectivity）、FPR、FNR、Precision 的公式與互補關係（ $\text{TPR}+\text{FNR}=1$、 $\text{TNR}+\text{FPR}=1$） | 「這要小心喔很容易弄錯，所以各位看這個圖的時候要稍微花一點心思去想一下，看看它的定義是什麼」（11:28–11:35） |
| ★★ | p.6 🔴 | 說明資訊檢索觀點的 Precision 與 Recall、兩者的翹翹板關係，並解釋 **F-measure（ $F_1$-score）為何使用調和平均（harmonic mean）**及推導公式 $f=\frac{2pr}{p+r}=\frac{TP}{(2TP+FP+FN)/2}$ | 「為什麼要做調和平均？是為了讓這個分母不一樣要處理這個問題，所以要翻、相加、除以 2、再翻一遍」（21:50–22:01） |
| ★★ | p.7 🔴 | 比較 ROC（TPR vs. FPR，端點 $(0,0)$ 與 $(1,1)$）與 DET（FNR vs. FPR，端點 $(0,1)$ 與 $(1,0)$）、門檻值 $\theta$ 來源、上下翻轉關係，以及 DET 的線性／對數尺度用途 | 「你把 ROC 翻過來就得到你的 DET curve……DET 比較清楚，兩邊都越小越好」（28:51–29:11） |
| ★★ | p.8 🔴 | 說明 AUROC 的範圍（ $0.5 \le \text{AUROC} \le 1.0$； $<0.5$ 時反向預測）、適用不平衡資料集的原因，以及**依成本在 DET 曲線上挑選分類器與操作點（Operating Point）**（COVID-19 案例為何選 A 而非 B） | 「在一個 FNR 是固定的情況下，我發覺 FPR 其實是藍線比較好……我要用的是 A 這個分類器，雖然它 AUROC 比較差」（35:11–35:24） |
| ★★ | p.10 🔴 | 寫出 Cost-sensitive Classification 的成本矩陣與目標函數 $f(\theta)=\alpha\,\text{FN}(\theta)+\text{FP}(\theta)$，並說明 $\hat{\theta}=\arg\min_\theta f(\theta)$ 的意義與求法 | 「當這個函數發生最小值的時候，它的 argument 就等於 $\hat{\theta}$，那我要找的就是這個 $\hat{\theta}$」（51:31–51:40） |
| ★ | p.4 | 辨認二元分類混淆矩陣的 TP、FP、FN、TN、P、N 定義，且務必先看清楚 Groundtruth 與 Prediction 的行列方向（會翻轉） | 「各位記得喔，這個有時候很容易弄混……你要看這個圖的時候，你第一個要看的是說哪邊是 ground truth、哪邊是預測」（06:08–09:30） |
| ★ | p.9 | 區分 Sample-point based 與 Distribution based 畫 ROC／DET 的差異，並證明兩常態分佈交點會使 $\text{FNR}+\text{FPR}$ 最小（ $\text{TPR}+\text{TNR}$ 最大） | 「如果這個 threshold 是砍在兩個的 intersection……你會發覺當它取在這裡的時候，FNR 加上 FPR 會得到一個最小值」（43:55–44:15） |
| ★ | p.12、p.18–19 🔇 | 解讀 Lift Chart 的 Bin Precision 與 Cumulated Recall，並手畫隨機分類器（p.18）與完美分類器（p.19）的 10-bin Lift Chart | 「前 40% 的人，我就可以達到 83% 的 recall……我只要 40% 灑出去，這裡面就有 83% 的人都被我抓到了」（59:43–59:56；p.18–19 影片未講解，1:00:42） |
| ★ | p.13–17 🔇 | 實際手算混淆矩陣指標（p.13）、由樣本點畫 FNR/FPR、ROC、DET、PRC 並求 $\arg\min_\theta f(\theta)$（p.14–16）、判斷各曲線單調性與端點（p.17） | 「這個其實就是我們的 exercise 的一部分，給你這個圖請你把它畫出來」（36:44–36:56；影片於 1:00:42 結束未講解解答） |

---

## 1. 效能指標簡介與適用情境（p.1–p.3）｜影片 00:00–03:59

> 老師：「一年內大概只有三天會地震，那我就每天都猜明天不會地震，我的辨識率就是 99%，但這個辨識率實際上是沒有意義的。」（03:34–03:49）

### Performance Index（PI，效能指標）
- **複數寫法**：index → indices，因此簡稱 **PIs**（Performance Indices），亦稱 **performance metrics** 或 **figure of merit**（品質因數）。
- **兩大用途**：
  1. 衡量機器學習模型的表現（indicate performance）。
  2. 在訓練模型時構成損失函數（form the loss function）。

### 不同任務與情境需要不同 PI
| 面向 | 類別／情境 | 常見指標或重點 |
|---|---|---|
| **任務類型（Tasks）** | Classification（分類） | Accuracy、Precision、Recall、AUROC、AUPRC 等（本單元主題） |
| | Sequence decoding（序列解碼） | 另見後續單元（如 WER / Edit distance） |
| | Regression（迴歸） | RMSE（root mean square error）、 $R^2$（決定係數） |
| | Ranking（排序，如搜尋引擎） | 另見排序效能指標單元 |
| **特殊情境（Special care）** | **不平衡資料集（Imbalanced dataset）** | 如地震預測、COVID-19 篩檢，正負樣本懸殊，不能只看辨識率（Accuracy） |
| | **二元 vs. 多類別分類** | 本單元先從二元分類出發，並可延伸至多類別分類 |

---

## 2. 二元分類混淆矩陣（p.4）｜影片 04:01–09:30

![p.4 Confusion Matrix for Binary Classification](img/perf_clf/p04.png)

> 老師：「後面的 P 或 N 代表你預測的結果；前面的 T 代表 True 表示預測正確，F 代表 False 表示預測錯誤……你要看這個圖的時候，第一個要看哪邊是 ground truth、哪邊是預測。」（06:11–06:33、09:26–09:30）

### 四個欄位的記憶口訣
把二元分類分為 **Positive（正類，如確診）** 與 **Negative（負類，如未確診）**，標準答案稱為 **Groundtruth**（又稱 Actual value 或 Oracle）：

| 符號 | 英文全名 | 實際（Groundtruth） | 預測（Predicted） | COVID-19 語意 |
|---|---|---|---|---|
| **TP** | True Positive | Positive | Positive | 確診者被正確抓出（真陽性） |
| **FN** | False Negative | Positive | Negative | 確診者被誤判為沒病而放走（偽陰性／漏報） |
| **FP** | False Positive | Negative | Positive | 健康者被誤判為有病（偽陽性／誤報） |
| **TN** | True Negative | Negative | Negative | 健康者被正確判為沒病（真陰性） |

- **類別總數記號**：
  - 實際正類總數： $P = TP + FN$
  - 實際負類總數： $N = FP + TN$
  - 全部樣本數： $\text{All} = P + N = TP + FP + FN + TN$
- **⚠️ 行列翻轉陷阱**：
  - **p.4、p.5 的排版**：**直行（Column）= Actual（Groundtruth）**，**橫列（Row）= Predicted**（右上為 FP、左下為 FN）。
  - **p.10、p.13 的排版**：**橫列（Row）= Groundtruth**，**直行（Column）= Prediction**（右上為 FN、左下為 FP）。
  - 考試看到混淆矩陣時，**第一步務必先確認軸標籤**，切勿直接背格子位置！

### 投影片 p.4 範例（COVID-19 檢測 1,000 例）
- 實際確診 $P = 30 + 10 = 40$ 人（TP = 30、FN = 10）；實際健康 $N = 30 + 930 = 960$ 人（FP = 30、TN = 930）。
- 📝 **補充（此例各項指標驗算）**：
  - $\text{Accuracy} = \frac{30+930}{1000} = 96.00\%$
  - $\text{TPR (Recall)} = \frac{30}{40} = 75.00\%$， $\text{FNR} = \frac{10}{40} = 25.00\%$
  - $\text{TNR (Specificity)} = \frac{930}{960} = 96.875\%$， $\text{FPR} = \frac{30}{960} = 3.125\%$
  - $\text{Precision} = \frac{30}{30+30} = 50.00\%$， $F_1 = \frac{2 \times 0.50 \times 0.75}{0.50 + 0.75} = 60.00\%$

📝 **補充：延伸至多類別分類（Multi-class）與 Micro / Macro 平均**
投影片註明混淆矩陣可延伸至 $K$ 類分類（ $K \times K$ 矩陣，對角線為各類正確數 $TP_k$）。在多類別不平衡資料集中，常會比較 **Macro-average** 與 **Micro-average**：
- **Macro-F1**：先對每一類 $k$ 各自算 $F_{1,k}$，再取算術平均 $\frac{1}{K}\sum_{k=1}^K F_{1,k}$；每一類權重相同，對**少數類表現敏感**。
- **Micro-F1**：先把所有類別的 $TP_k$、 $FP_k$、 $FN_k$ 各自加總，再算 Precision、Recall 與 $F_1$；在單標籤多類別分類中，每一筆誤判同時貢獻一個 $FP$ 與一個 $FN$，故 $\sum FP_k = \sum FN_k$，因此 **$\text{Micro-Precision} = \text{Micro-Recall} = \text{Micro-F1} = \text{Accuracy}$**。
- **驗算小例**（3 類共 110 筆，橫列為實際、直行為預測）：
  - 類別 A： $(80, 10, 0) \Rightarrow TP_A=80, FP_A=10, FN_A=10 \Rightarrow P_A=R_A=F_{1,A}=88.89\%$
  - 類別 B： $(5, 3, 2) \Rightarrow TP_B=3, FP_B=12, FN_B=7 \Rightarrow P_B=20.00\%, R_B=30.00\%, F_{1,B}=24.00\%$
  - 類別 C： $(5, 2, 3) \Rightarrow TP_C=3, FP_C=2, FN_C=7 \Rightarrow P_C=60.00\%, R_C=30.00\%, F_{1,C}=40.00\%$
  - 結果：**$\text{Macro-}F_1 = \frac{0.8889+0.2400+0.4000}{3} = 50.96\%$**，而 **$\text{Micro-}F_1 = \text{Accuracy} = \frac{86}{110} = 78.18\%$**（多數類 A 主導了 Micro-F1，但 Macro-F1 反映出少數類 B、C 表現不佳）。

---

## 3. 由混淆矩陣衍生的效能指標（p.5）🔴｜影片 09:34–15:18

![p.5 PIs Derived from Confusion Matrices](img/perf_clf/p05.png)

> 老師：「一講到 rate 就是一個介於 0 和 1 中間的數值……這四個名詞（TPR、TNR、FPR、FNR）有兩組加起來會等於 1 的關係，所以你通常從四個裡面挑兩個出來就可以了。」（10:30–10:36、13:50–14:06）

### 核心指標總表

| 指標名稱 | 常見別名 | 公式 | 分母意義 | 互補關係 |
|---|---|---|---|---|
| **Accuracy** | Recognition rate（辨識率／準確率） | $\frac{TP+TN}{\text{All}} = \frac{TP+TN}{TP+FP+FN+TN}$ | 全部樣本 | $1 - \text{Error rate}$ |
| **TPR**（True Positive Rate） | **Sensitivity**、**Hit rate**、**Recall** | $\frac{TP}{P} = \frac{TP}{TP+FN}$ | 實際正類 $P$ | $1 - \text{FNR}$ |
| **TNR**（True Negative Rate） | **Specificity**、**Selectivity** | $\frac{TN}{N} = \frac{TN}{FP+TN}$ | 實際負類 $N$ | $1 - \text{FPR}$ |
| **FPR**（False Positive Rate） | Fall-out、False alarm rate（誤報率） | $\frac{FP}{N} = \frac{FP}{FP+TN}$ | 實際負類 $N$ | $1 - \text{TNR}$ |
| **FNR**（False Negative Rate） | **Miss rate**（漏報率） | $\frac{FN}{P} = \frac{FN}{TP+FN}$ | 實際正類 $P$ | $1 - \text{TPR}$ |
| **Precision**（精確率） | Positive Predictive Value（PPV） | $\frac{TP}{TP+FP}$ | 預測正類總數 | $1 - \text{FDR}$ |

> 📝 **投影片錯誤更正（務必注意！）**：投影片 p.5 第 4 點將 **`miss rate`** 寫在 `False positive rate` 旁邊（`False positive rate, miss rate`），這是**誤植**。標準定義（含投影片下方附註的 Wikipedia 頁面）中：
> - **Miss rate（漏報率）= FNR**（實際為正類卻漏抓沒報出來， $\frac{FN}{P}$）。
> - **FPR（誤報率）** 的別名應為 **fall-out** 或 **false alarm rate**（ $\frac{FP}{N}$）。
> 影片中老師在 12:35 講到此項時並未唸出 miss rate；作答時請務必對應正確，不要把 miss rate 寫成 FPR！

### 快速辨認分母的技巧
- **四個 Rate（TPR / FNR / TNR / FPR）的分母都是「實際類別總數」**（直行和，依 p.5 圖）：
  - 判斷標準：看這格樣本**真實身分**是誰。TP 與 FN 的真實身分都是正類，故分母皆為 **$P$**；TN 與 FP 的真實身分都是負類，故分母皆為 **$N$**。
- **Precision 的分母是「預測為正類的總數」**（ $TP+FP$，即 p.5 圖的第一橫列和）：你說有病的那些人當中，真的有病的比例有多高。

---

## 4. Precision、Recall 與 F-measure（p.6）🔴｜影片 15:24–22:17

![p.6 Precision and Recall](img/perf_clf/p06.png)

> 老師：「假設抓回來 100 本書裡面有 80 本跟台大相關，Precision 就是 0.8；但實際上可能有 800 本，你只抓回來 80 本，Recall 就是 80/800 = 1/10……這兩個有一個翹翹板的關係。」（17:43–18:06、19:30–19:41）

### 資訊檢索（Information Retrieval）觀點
- **圖示對應**（p.6 右側圓形與矩形圖）：
  - 整個左半矩形 = 所有相關文件（relevant elements = $TP + FN = P$）。
  - 整個圓圈 = 系統檢索回來的結果（selected elements = $TP + FP$）。
  - 圓圈內的左半綠區 = 抓回來且相關的（ $TP$）。
- **Precision（精確率）**： $p = \frac{TP}{TP+FP}$ ＝「抓回來的東西裡面，對的佔多少」。
- **Recall（召回率）**： $r = \frac{TP}{TP+FN} = \text{TPR}$ ＝「全部對的東西裡面，你抓回來多少」。
- **翹翹板關係（Trade-off）**：
  - 通常 $p \nearrow \Rightarrow r \searrow$； $p \searrow \Rightarrow r \nearrow$（投影片第二行寫成大寫 `P` 為小寫 `p` 之筆誤，老師於 20:27 特別澄清：大寫 $P$ 代表正類個數，此處 Precision 與 Recall 均用小寫 $p$、 $r$）。
  - **直覺例子**：只抓 1 本最把握的書 $\Rightarrow$ Precision 接近 100%，但 Recall 極低（如 1/1000）；反之把圖書館所有書全抓回來 $\Rightarrow$ Recall 100%，但 Precision 極低。

### F-measure（亦稱 $F_1$-score）：為何要用調和平均（Harmonic Mean）？
$$f = \frac{2}{\frac{1}{p} + \frac{1}{r}} = \frac{2pr}{p+r} = \frac{TP}{(2TP+FP+FN)/2} = \frac{2TP}{2TP+FP+FN}$$

- **老師的理由（21:06–22:01）＋ 📝 推導與口誤更正**：
  1. $p = \frac{TP}{TP+FP}$ 與 $r = \frac{TP}{TP+FN}$ 的**分母不同**（一個是預測正類數、一個是實際正類數），直接取算術平均 $\frac{p+r}{2}$ 缺乏一致的基準（且容易被極端值拉高，例如 $p=0.01, r=1.0$ 時算術平均仍有 $0.505$）。
  2. 將兩者**取倒數**後：
     $$\frac{1}{p} = \frac{TP+FP}{TP}, \qquad \frac{1}{r} = \frac{TP+FN}{TP}$$
     此時兩者的**分母變得完全相同（都是 $TP$）**！（📝 老師在 21:39 口誤說成「分子就一樣了」，實際上是**分母**變成一樣的 $TP$。）
  3. 接著對倒數取算術平均，再翻回來（取倒數），即得調和平均：
     $$f = \left(\frac{\frac{1}{p}+\frac{1}{r}}{2}\right)^{-1} = \frac{2}{\frac{TP+FP}{TP} + \frac{TP+FN}{TP}} = \frac{2TP}{2TP+FP+FN} = \frac{TP}{(2TP+FP+FN)/2}$$
  - 📝 **套用老師口頭範例驗算**（ $TP=80, FP=20, FN=720$， $p=0.8, r=0.1$）：
    $$F_1 = \frac{2 \times 0.8 \times 0.1}{0.8 + 0.1} = \frac{0.16}{0.9} = \frac{8}{45} \approx 17.78\%$$
    （算術平均會高達 $45\%$，而調和平均 $17.78\%$ 會被較差的 Recall 拉低，更能懲罰單項極差的情況。）
  - 📝 **補充：一般化 $F_\beta$-score**：若對 Recall 與 Precision 有不同重視程度（Recall 權重為 Precision 的 $\beta$ 倍），則
    $$F_\beta = \frac{(1+\beta^2)pr}{\beta^2 p + r}$$
    $\beta=1$ 即 $F_1$； $\beta=2$（ $F_2$）更重視 Recall（如疾病篩檢）； $\beta=0.5$（ $F_{0.5}$）更重視 Precision（如垃圾信過濾）。

---

## 5. ROC 與 DET 曲線（p.7）🔴｜影片 22:21–29:40

![p.7 ROC and DET](img/perf_clf/p07.png)

> 老師：「DET 其實跟 ROC 非常像，你只要把 ROC 上下顛倒過來就得到 DET curve……因為 $\text{TPR}+\text{FNR}=1$。」（28:16–28:56）

### 什麼是門檻值（Threshold $\theta$）？
- 分類器對每筆資料會輸出一個分數（如 **similarity**、**likelihood**、**log-likelihood** 或後驗機率），分數**越大越可能是正類（Positive）**。
- 給定門檻值 $\theta$：分數 $> \theta$（或 $\ge \theta$）判為 Positive，否則判為 Negative。
- **如何從雙類機率分佈構造單一分數**（老師補充於 24:38–26:13）：例如 Quadratic Classifier 或 Naive Bayes Classifier 會分別算出正類 PDF 值 $P_1$ 與負類 PDF 值 $P_2$，可定義分數為 $P_1 - P_2$，再與門檻值 $\theta$ 比較（ $P_1 - P_2$ 越大越可能是正類）。
- 讓 $\theta$ 從 $-\infty$ 掃描到 $+\infty$，每個 $\theta$ 都對應一組 $(\text{FPR}, \text{TPR}, \text{FNR})$，把這些點連起來即得 ROC 或 DET 曲線。

### ROC vs. DET 對照表

| 比較項目 | ROC（Receiver Operating Characteristics） | DET（Detection Error Tradeoff） |
|---|---|---|
| **橫軸（ $x$ 軸）** | FPR | FPR |
| **縱軸（ $y$ 軸）** | **TPR**（正確率，越大越好） | **FNR**（錯誤率，越小越好） |
| **兩軸關係** | 一好（TPR）一壞（FPR） | **兩邊都是錯誤率**（更直覺） |
| **理想位置** | **左上角 $(0, 1)$** | **左下角原點 $(0, 0)$** |
| **兩個端點** | **$(0, 0)$**（ $\theta \to +\infty$）與 **$(1, 1)$**（ $\theta \to -\infty$） | **$(0, 1)$**（ $\theta \to +\infty$）與 **$(1, 0)$**（ $\theta \to -\infty$） |
| **幾何關係** | 與 DET **沿 $y=0.5$ 上下翻轉**（因 $\text{TPR} = 1 - \text{FNR}$） | 與 ROC 上下翻轉 |
| **尺度技巧** | 通常用線性尺度 $[0, 1]$ | 常用 **linear scale** 或 **log scale**（效能很好時曲線會擠向原點，用 log scale 可把小錯誤率區間拉開看清楚，27:32–28:16） |

- 📝 **端點快速推導**：
  - $\theta \to +\infty$（門檻極高，全部判成 Negative）： $TP=0, FP=0 \Rightarrow \text{TPR}=0, \text{FPR}=0, \text{FNR}=1$ $\Rightarrow$ ROC 在 $(0,0)$、DET 在 $(0,1)$。
  - $\theta \to -\infty$（門檻極低，全部判成 Positive）： $TN=0, FN=0 \Rightarrow \text{TPR}=1, \text{FPR}=1, \text{FNR}=0$ $\Rightarrow$ ROC 在 $(1,1)$、DET 在 $(1,0)$。

---

## 6. AUROC 與操作點選擇（p.8）🔴｜影片 29:44–36:22

![p.8 AUROC](img/perf_clf/p08.png)

> 老師：「在一個 FNR 是固定的情況下，我發覺 FPR 其實是藍線比較好，所以我這時候就可以判斷說我要用的是 A 這個分類器，雖然它 AUROC 比較差。」（35:11–35:24）

### AUROC（Area Under ROC）
- **定義**：ROC 曲線下方的面積（衡量分類器在**所有門檻值下**的整體排序／區分能力，越大越好）。
- **數值範圍與意義**： $0.5 \le \text{AUROC} \le 1.0$
  - **$\text{AUROC} = 1.0$**：完美分類（Perfect classification），存在某個門檻值可完全分開正負兩類（經過左上角 $(0,1)$）。
  - **$\text{AUROC} = 0.5$**：隨機猜測（Random guess），ROC 曲線沿對角線 $(0,0)\to(1,1)$（ $\text{TPR}=\text{FPR}$）。
  - **如果算出 $\text{AUROC} < 0.5$ 怎麼辦？**（31:43–31:59）表示分類器完全反著猜了！只要把預測結果「P 改 N、N 改 P」（或分數取負號），新的 $\text{AUROC}' = 1 - \text{AUROC} > 0.5$。
- **適用不平衡資料集**：因為 TPR（分子分母都在正類 $P$ 內）與 FPR（分子分母都在負類 $N$ 內）都對類別比例不敏感，所以即使正負樣本比為 $3:362$（如地震），全猜負類只會落在 $(0,0)$，不會像 Accuracy 那樣出現 99% 的假象。
- **在 DET 圖上看 AUROC**：因 DET 是 ROC 上下翻轉，所以 **$\text{AUROC} = 1 - \text{DET 曲線下面積} =$ DET 曲線右上方的面積**（33:11–33:28）。

### 🔴 必會觀念題：COVID-19 案例中，A 與 B 哪個分類器較好？操作點在哪？
看 p.8 下方 DET 圖（藍線 A、紅線 B、底部綠色水平線）：
1. **整體 AUROC**：紅線 B 整體較靠近原點，右上方區域面積較大，因此 **$\text{AUROC}(B) > \text{AUROC}(A)$**。
2. **實際應用成本考量（COVID-19 篩檢）**：
   - 把確診者誤判為沒病放走（**FN**）的社會代價極高；把健康者誤判為有病（**FP**）只要再做精細檢測，代價低得多。
   - 因此首要條件是把 **FNR 壓到非常低**（例如固定 $\text{FNR} = 0.02$，即圖中**綠色水平線**）。
3. **結論（作答範本 📝）**：
   - 沿著低 FNR 的綠色水平線向右看，**藍線 A 先與綠線相交（FPR 較小）**，紅線 B 的交點在更右邊（FPR 較大）。
   - 因此針對 COVID-19 篩檢，應選擇**分類器 A**，並將**操作點（Operating Point）**定在**藍線 A 與低 FNR 目標水平線的交點**所對應的門檻值 $\theta$。
   - **核心教訓**：AUROC 只能比較全門檻範圍的整體優劣；實際部署時必須根據錯誤成本決定**操作點（operating point）**，不能只看 AUROC 最高就選 B。

📝 **補充：AUROC 的兩個等價計算方式（考試手算超快！）**
1. **梯形積分法**：把 ROC 曲線上的點按 FPR 遞增排好 $(x_0, y_0), (x_1, y_1), \dots, (x_m, y_m)$，計算梯形面積和：
   $$\text{AUROC} = \sum_{i=1}^m (x_i - x_{i-1}) \cdot \frac{y_i + y_{i-1}}{2}$$
2. **機率解釋（Mann–Whitney U 統計量）**：隨機各抽 1 個正樣本 $x^+$ 與 1 個負樣本 $x^-$，正樣本分數大於負樣本分數的機率（同分算 $0.5$）：
   $$\text{AUROC} = \frac{1}{P \cdot N} \sum_{i=1}^P \sum_{j=1}^N \left[\mathbb{I}(x_i^+ > x_j^-) + \frac{1}{2}\mathbb{I}(x_i^+ = x_j^-)\right]$$
   （後面 p.14 與 p.15 練習題會直接用此公式驗算，幾秒鐘就能檢查梯形面積有無算錯！）

---

## 7. 繪製 ROC 的兩種方式（p.9）｜影片 36:26–46:47

![p.9 Two Ways to Plot ROC](img/perf_clf/p09.png)

> 老師：「抱歉這邊都應該改成 TPR、FPR、TNR、FNR 才對……當你的 threshold 移到兩個分佈交叉點的時候，FNR 加上 FPR 會得到一個最小值。」（44:41–44:50、45:44–46:47）

### 兩種畫法比較

| 方式 | 做法 | 曲線外觀 | 優缺點 |
|---|---|---|---|
| **Sample-point based（樣本點法）** | 直接把所有樣本分數標在數線上，逐一移動門檻 $\theta$ 計算經驗 FNR、FPR | 呈階梯／折線狀（**Less smooth**） | **More realistic**（直接反映實際資料）；右中圖範例（ $n_1=50, n_2=25$）在 $\theta=1.759342$ 達到最小 $\text{FNR}+\text{FPR}=16\%+6\%=22\%$ |
| **Distribution based（分佈法）** | 對正負兩類樣本各擬合一個機率分佈（如常態分佈），用曲線下面積積分算 FNR、FPR | 平滑曲線（**More smooth**） | 適合理論分析；但若實際資料不符合該分佈假設，未必在真實資料上最佳 |

### 兩分佈交點的性質與 📝 嚴謹微積分證明
投影片重點：若門檻 $\theta$ 設在正負兩類 PDF 曲線的**交點**：
- **$\text{FNR} + \text{FPR}$ 最小化**（minimized）
- **$\text{TPR} + \text{TNR}$ 最大化**（maximized）

> 📝 **推導與關鍵細節（務必看清楚單位化 PDF vs. 加權 PDF！）**：
> 1. 設負類的**正規化機率密度函數（PDF，面積為 1）**為 $g_1(x)$（左峰），正類的**正規化 PDF（面積為 1）**為 $g_2(x)$（右峰）。
> 2. 以門檻 $\theta$ 分類（ $x > \theta$ 判正類， $x \le \theta$ 判負類）：
>    $$\text{FPR}(\theta) = \int_\theta^\infty g_1(x)\,dx, \qquad \text{FNR}(\theta) = \int_{-\infty}^\theta g_2(x)\,dx$$
> 3. 對 $\theta$ 微分令為 0：
>    $$\frac{d}{d\theta}\bigl[\text{FNR}(\theta) + \text{FPR}(\theta)\bigr] = g_2(\theta) - g_1(\theta) = 0 \iff g_1(\theta) = g_2(\theta)$$
>    在兩峰之間的交點處， $g_2'(\theta) > 0 > g_1'(\theta)$，二階導數 $g_2'(\theta)-g_1'(\theta) > 0$，故為**極小值**！
> 4. 又因為 $\text{TPR} + \text{TNR} = (1 - \text{FNR}) + (1 - \text{FPR}) = 2 - (\text{FNR} + \text{FPR})$，最小化 $\text{FNR}+\text{FPR}$ 等價於最大化 $\text{TPR}+\text{TNR}$（亦等價於最大化 **Balanced Accuracy** $= \frac{\text{TPR}+\text{TNR}}{2}$ 與 **Youden's $J$ 統計量** $= \text{TPR} - \text{FPR}$）。
> 5. **圖示更正與進階區別**：
>    - 左下圖原本標成 `TP / FP / FN / TN`，老師在 44:41 親口更正應改為 **`TPR / FPR / FNR / TNR`**（代表機率面積比例）。
>    - 注意右下圖畫的是「乘上樣本數的曲線 $n_1 g_1(x)$ 與 $n_2 g_2(x)$」（ $n_1=50, n_2=25$）：**$g_1=g_2$ 的交點**最小化的是錯誤**率**和 $\text{FNR}+\text{FPR}$，而 **$n_1 g_1 = n_2 g_2$ 的交點**最小化的是總錯誤**數** $\text{FN}+\text{FP} = n_2\text{FNR} + n_1\text{FPR}$（即最大化 Accuracy）。例如兩高斯 $\mathcal{N}(1, 0.5^2)$（ $n_1=50$）與 $\mathcal{N}(2, 0.5^2)$（ $n_2=25$）： $g_1=g_2$ 交於 $\theta=1.5000$（ $\text{FNR}+\text{FPR}=0.3173$ 最小，錯誤數 $11.90$）； $n_1 g_1=n_2 g_2$ 交於 $\theta=1.6733$（錯誤數 $10.87$ 最小，但 $\text{FNR}+\text{FPR}=0.3458$ 較大）。

---

## 8. 成本敏感分類（Cost-sensitive Classification，p.10）🔴｜影片 46:52–52:37

![p.10 Cost-sensitive Classification](img/perf_clf/p10.png)

> 老師：「這邊指的是個數，TP 有幾個、FP 有幾個、FN 有幾個、TN 有幾個……當這個函數發生最小值的時候，它的 argument 就等於 $\hat{\theta}$，我要找的就是這個 $\hat{\theta}$。」（48:07–48:15、51:31–51:40）

### 成本矩陣（Cost Matrix）
注意此頁混淆矩陣**行列已翻轉**：**橫列（Row）= Groundtruth**，**直行（Column）= Prediction**！

| Groundtruth \ Prediction | Positive | Negative |
|---|---|---|
| **Positive** | TP（ $C_{TP} = 0$） | FN（ $C_{FN} = \alpha$，通常很大） |
| **Negative** | FP（ $C_{FP} = 1$） | TN（ $C_{TN} = 0$） |

- 分類正確（TP、TN）沒有錯誤代價，故設 $C_{TP} = C_{TN} = 0$。
- 將較小的誤報代價正規化設為 $C_{FP} = 1$，而漏報代價設為相對倍數 $C_{FN} = \alpha$（需依領域知識 domain know-how 決定，例如 COVID-19 或地震漏報的 $\alpha$ 可能高達 1000 以上；若兩種錯誤代價相同則 $\alpha = 1$）。

### 目標函數與最佳門檻值
$$f(\theta) = C_{TP} \cdot \text{TP}(\theta) + C_{FN} \cdot \text{FN}(\theta) + C_{FP} \cdot \text{FP}(\theta) + C_{TN} \cdot \text{TN}(\theta) = \alpha \cdot \text{FN}(\theta) + \text{FP}(\theta)$$

$$\hat{\theta} = \arg\min_{\theta} f(\theta)$$

- **$\arg\min$ 的意義**（老師於 50:29–51:45 特地複習）： $\min_\theta f(\theta)$ 是目標函數的「最小值本身」；而 **$\arg\min_\theta f(\theta)$ 是讓 $f(\theta)$ 達到最小值的那個輸入變數（門檻值 $\theta$）**。（註：老師在 50:26 一度口誤說成「為最大的 $\theta$」，但隨即於 51:31–51:53 完整說明是取**最小值**；投影片符號 `θ́` 老師唸作 `theta hat`，即 $\hat{\theta}$。）
- **切記單位**：此處 $\text{FN}(\theta)$ 與 $\text{FP}(\theta)$ 是**樣本個數（counts）**，不是比例（rates）！從 p.15 的座標軸標題 `Cost function = FPC + α FNC` 亦可驗證。

---

## 9. Precision-Recall Curve（PRC）與 AUPRC（p.11）🔴🎤｜影片 52:43–55:33

![p.11 Precision-Recall Curve (PRC)](img/perf_clf/p11.png)

> 老師：「我這邊問一個問題，我問你 Endpoint 在哪裡……你可以想一下，這就是我們的 quiz 題會考的。那 Endpoint 就不會是 (0, 1) 或是 (1, 0)，就會比較特別一點……也有些 case 又會一樣。」（54:17–54:50）

### 基本定義與特性
- **PRC（Precision-Recall Curve）**：當門檻值 $\theta$ 變動時，以 **Recall 為橫軸**、**Precision 為縱軸**畫出的曲線。
- **AUPRC（Area Under PRC）**：PRC 曲線下方的面積，越大越好（越靠近右上角 $(1,1)$ 越好）。
- **通常不平滑（Usually not smooth）**：如 p.11 圖 B 與 p.16 所示，PRC 常呈鋸齒狀上下震盪（因為隨著門檻降低，每多納入一個負樣本 Precision 會突然往下掉，再納入正樣本時又往回拉）。

### 🔴🎤 必考 Quiz 詳解：PRC 的兩個端點（Endpoints）在哪裡？

📝 **標準作答整理（兼顧理論極限與有限樣本圖形，對應 p.11 與 p.16）**：

假設共有 $P$ 個正樣本、 $N$ 個負樣本，門檻值 $\theta$ 由 $-\infty$ 掃到 $+\infty$（分數 $> \theta$ 判為 Positive）：

1. **右端點（ $\theta \to -\infty$，所有樣本皆判為 Positive）**：
   - 此時 $TP = P,\; FP = N,\; FN = 0,\; TN = 0$。
   - $\text{Recall} = \frac{P}{P} = 1$，而 $\text{Precision} = \frac{P}{P+N}$（即資料集的**正類比例 positive rate**）。
   - 因此右端點**固定在 $\left(1,\; \frac{P}{P+N}\right)$**！（驗證：p.11 圖 B 所有曲線在右側全部匯聚到 $(1.0, \approx 0.15)$；p.16 中 $P=3, N=5$，右端點最底端為 $(100\%, \frac{3}{8}=37.5\%)$。）
   - 只有在極度不平衡（ $P \ll N \Rightarrow \frac{P}{P+N} \to 0$）時，右端點才會逼近 $(1, 0)$。

2. **左端點（ $\theta$ 趨近極大值）——取決於資料本身與是否定義 $0/0$**：
   - **嚴格 $\theta > \max(\text{score})$（沒有任何樣本判為 Positive）**： $TP=0, FP=0 \Rightarrow \text{Recall}=0$，但 $\text{Precision} = \frac{0}{0}$ **無定義（undefined / NaN）**。因此像老師 p.16 的 MATLAB 程式就不會畫出 $\text{Recall}=0$ 這一點；但部分套件（如 scikit-learn）為了封閉面積，會人為補上約定端點 **$(0, 1)$**。
   - **最大有限門檻（只把分數最高的那一筆樣本判為 Positive，假設無同分）**：
     - 若分數最高者是**正類（Positive）**： $TP=1, FP=0 \Rightarrow$ 左端點在 **$\left(\frac{1}{P},\; 1\right)$**（例如 p.16 最高分樣本 8 是正類，故左端點在 $(\frac{1}{3}, 1) = (33.33\%, 100\%)$；當 $P$ 很大時 $\frac{1}{P} \to 0$，逼近 $(0, 1)$）。
     - 若分數最高者是**負類（Negative）**： $TP=0, FP=1 \Rightarrow$ 左端點在 **$(0,\; 0)$**（ $\text{Recall}=0,\; \text{Precision}=0$）！
     - 若最高分有多筆同分（含 $k_+$ 正類、 $k_-$ 負類）：左端點在 $\left(\frac{k_+}{P},\; \frac{k_+}{k_+ + k_-}\right)$。

| 曲線 | 橫軸 vs. 縱軸 | $\theta \to +\infty$（嚴格左端點） | $\theta \to -\infty$（右端點） |
|---|---|---|---|
| **ROC** | FPR vs. TPR | 固定 $(0, 0)$ | 固定 $(1, 1)$ |
| **DET** | FPR vs. FNR | 固定 $(0, 1)$ | 固定 $(1, 0)$ |
| **PRC** | Recall vs. Precision | **不固定**：嚴格 $\theta > \max$ 時 Precision $= 0/0$ 無定義（套件常補 $(0,1)$）；首筆最高分為正類則 $(\frac{1}{P}, 1)$，為負類則 $(0, 0)$ | **隨資料集正類比例而定**： $\left(1,\; \frac{P}{P+N}\right)$ |

> 💡 **一句話考場速記**：PRC 的右端點是 $\left(1, \frac{P}{P+N}\right)$（取決於正類比例，非 $(1,0)$）；左端點在 $\theta > \max$ 時因 $\frac{0}{0}$ 無定義，若看最高分樣本則取決於它是正類 $(\frac{1}{P}, 1)$ 還是負類 $(0, 0)$（只有當 $P$ 極大、最高分為正類且 $P \ll N$ 時，才會看似接近 DET 的 $(0,1)$ 與 $(1,0)$——這正是老師說「也有些 case 又會一樣」的原因！）。

---

## 10. Lift Charts（提升圖，p.12）｜影片 55:34–1:00:39

![p.12 Lift Charts](img/perf_clf/p12.png)

> 老師：「你跟別人講說我的 AUROC 是 0.9，他們有時候聽不太懂……我只要抓前 40% 的人，就可以達到 83% 的 recall，這樣人家就比較容易聽得懂。」（56:04–56:13、59:40–1:00:39）

### 核心用途與作法（金融業精準行銷名單產製）
- **用途**：用來向不懂機器學習的主管或業務人員直覺展示模型帶來的商業價值。
- **建構步驟**（以 1,000 位顧客預測「未來兩週是否會出國買外匯」為例）：
  1. 用分類器計算每位顧客會出國的機率／分數，**由高到低排序**（把最可能出國的人往前擠）。
  2. 將排序後的顧客等分為 **10 個區間（bins，稱 deciles）**，每組 10%（各 100 人）。
  3. 對每個 bin 畫出兩個量：
     - **長條圖（Bin Precision）**：單獨看該 bin 內（100 人中）真正會出國的比例。模型越好，越前面的 bin 越高、越後面越低（圖中前 4 個 bin 依序為 **99%、90%、58%、42%**，之後為 24%、15%、10%、7%…）。
     - **折線圖（Cumulated Recall，累積召回率）**：累計前 $k$ 個 bin 總共抓到「所有真正會出國的人」的百分比（圖中前 4 個 bin 依序為 **28%、54%、71%、83%**，之後為 90%、94%、97%、99%、100%、100%）。
- **行銷解讀**：若不靠模型隨機發廣告，想抓到 83% 會出國的客群需要發給 83% 的人（830 份 DM）；透過模型排序，**只要對前 40% 的人發廣告，就能抓到 83% 想出國的人**，大幅節省行銷成本並減少打擾無意願顧客！
- 📝 **補充（Lift 值的正式定義）**：第 $k$ 個 bin 的個別提升度 $\text{Lift}_k = \frac{\text{Bin Precision}_k}{\text{Overall Positive Rate}}$；前 $k$ 個 bin 的累積提升度 $\text{Cumulative Lift}_k = \frac{\text{Cumulated Recall}_k}{\text{累積發送比例}}$。例如發送前 40% 抓到 83%，累積提升度即為 $\frac{83\%}{40\%} = 2.075$ 倍（隨機猜測永遠是 $1.0$ 倍）。

---

## 11. 練習題完整解答與 Python 驗算（p.13–p.19）🔇

> 影片在 `1:00:42` 說「好那後面是三個 exercise，我們就先停到這裡」，因此 **p.13–p.19 均未在影片中講解**。以下完整補上所有 7 頁練習題的推導步驟與 Python 驗算結果（全部標 📝）。

---

### 11.1 Exercise: PIs Based on a Confusion Matrix（p.13）🔇

![p.13 Exercise: PIs Based on a Confusion Matrix](img/perf_clf/p13.png)

📝 **詳解與驗算**：
- **先看軸方向**：橫列 = Groundtruth，直行 = Prediction。
- 讀取數值： $TP = 30,\; FN = 10,\; FP = 20,\; TN = 940$（注意與 p.4 不同，這裡 $FP$ 從 30 降為 20， $TN$ 從 930 升為 940）。
- 合計： $P = TP + FN = 40$， $N = FP + TN = 960$， $\text{All} = 1000$。

| 效能指標 | 公式代入 | 分數 | 數值（百分比） |
|---|---|---|---|
| **Accuracy（辨識率）** | $\frac{30+940}{1000}$ | $\frac{970}{1000}$ | $0.9700$（**$97.00\%$**） |
| **TPR / Recall / Sensitivity / Hit rate** | $\frac{30}{30+10}$ | $\frac{30}{40}$ | $0.7500$（**$75.00\%$**） |
| **FNR / Miss rate** | $\frac{10}{40} = 1 - \text{TPR}$ | $\frac{10}{40}$ | $0.2500$（**$25.00\%$**） |
| **TNR / Specificity / Selectivity** | $\frac{940}{20+940}$ | $\frac{940}{960}$ | $0.9792$（**$97.92\%$**） |
| **FPR / Fall-out** | $\frac{20}{960} = 1 - \text{TNR}$ | $\frac{20}{960}$ | $0.0208$（**$2.08\%$**） |
| **Precision** | $\frac{30}{30+20}$ | $\frac{30}{50}$ | $0.6000$（**$60.00\%$**） |
| **$F_1$-score（F-measure）** | $\frac{2 \times 0.60 \times 0.75}{0.60 + 0.75} = \frac{60}{90}$ | $\frac{2}{3}$ | $0.6667$（**$66.67\%$**） |
| **Balanced Accuracy**（補充） | $\frac{\text{TPR}+\text{TNR}}{2} = \frac{0.75 + 94/96}{2}$ | $\frac{83}{96}$ | $0.8646$（**$86.46\%$**） |
| **$F_2$-score / $F_{0.5}$-score**（補充） | $\frac{5pr}{4p+r}$ / $\frac{1.25pr}{0.25p+r}$ | $\frac{5}{7}$ / $\frac{5}{8}$ | **$71.43\%$** / **$62.50\%$** |

---

### 11.2 Exercise: ROC / DET / PRC 與 Cost Function（p.14）🔇

![p.14 Exercise: ROC/DET/PRC](img/perf_clf/p14.png)

📝 **詳解與驗算**：
- **從圖讀取 8 筆樣本座標**（比對投影片原始座標確認無誤）：
  - **負類（`0: negative`，藍 `x`， $N=5$）**： $2.5,\; 3.5,\; 4.5,\; 6.0,\; 7.0$（平均 $\mu_1 = 4.70$）。
  - **正類（`1: positive`，紅 `o`， $P=3$）**： $5.5,\; 6.5,\; 8.0$（平均 $\mu_2 = 6.67$）。
- **分類規則**：分數 $> \theta$ 判為 Positive，分數 $\le \theta$ 判為 Negative。8 個樣本把門檻值 $\theta$ 切成 **9 個區間**（取相鄰點中點為代表，與老師 p.15–16 寫法一致）：

| 門檻區間（代表中點 $\theta$） | TP | FN | FP | TN | TPR（Recall） | FPR | FNR | Precision | $f(\theta)$（ $\alpha=1$） | $f(\theta)$（ $\alpha=3$） |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $\theta < 2.5$ | 3 | 0 | 5 | 0 | $1.0000$ | $1.0000$ | $0.0000$ | $3/8=0.3750$ | 5 | 5 |
| $(2.5, 3.5)$（ $3.00$） | 3 | 0 | 4 | 1 | $1.0000$ | $0.8000$ | $0.0000$ | $3/7=0.4286$ | 4 | 4 |
| $(3.5, 4.5)$（ $4.00$） | 3 | 0 | 3 | 2 | $1.0000$ | $0.6000$ | $0.0000$ | $3/6=0.5000$ | 3 | 3 |
| $(4.5, 5.5)$（ $5.00$） | 3 | 0 | 2 | 3 | $1.0000$ | $0.4000$ | $0.0000$ | $3/5=0.6000$ | **2** | **2** |
| $(5.5, 6.0)$（ $5.75$） | 2 | 1 | 2 | 3 | $2/3=0.6667$ | $0.4000$ | $1/3=0.3333$ | $2/4=0.5000$ | 3 | 5 |
| $(6.0, 6.5)$（ $6.25$） | 2 | 1 | 1 | 4 | $2/3=0.6667$ | $0.2000$ | $1/3=0.3333$ | $2/3=0.6667$ | **2** | 4 |
| $(6.5, 7.0)$（ $6.75$） | 1 | 2 | 1 | 4 | $1/3=0.3333$ | $0.2000$ | $2/3=0.6667$ | $1/2=0.5000$ | 3 | 7 |
| $(7.0, 8.0)$（ $7.50$） | 1 | 2 | 0 | 5 | $1/3=0.3333$ | $0.0000$ | $2/3=0.6667$ | $1/1=1.0000$ | **2** | 6 |
| $\theta > 8.0$ | 0 | 3 | 0 | 5 | $0.0000$ | $0.0000$ | $1.0000$ | 無定義（ $0/0$） | 3 | 9 |

- **繪圖重點與關鍵數值**：
  1. **ROC 曲線**（FPR 由 0 到 1 依序連線）： $(0,0) \to (0,\frac{1}{3}) \to (0.2,\frac{1}{3}) \to (0.2,\frac{2}{3}) \to (0.4,\frac{2}{3}) \to (0.4,1) \to (0.6,1) \to (0.8,1) \to (1,1)$。
     - **AUROC 驗算**：
       - 梯形面積 $= 0.2 \times \frac{1}{3} + 0.2 \times \frac{2}{3} + 0.6 \times 1 = \frac{1}{15} + \frac{2}{15} + \frac{9}{15} = \frac{12}{15} = \mathbf{0.80}$（ $80\%$）。
       - Mann–Whitney 驗算：總配對 $3 \times 5 = 15$ 對，正大於負的對數 $= 3$（ $5.5$ 贏 $2.5,3.5,4.5$） $+ 4$（ $6.5$ 贏 4 個） $+ 5$（ $8.0$ 贏 5 個） $= 12 \Rightarrow \frac{12}{15} = 0.80$，完全一致！
  2. **DET 曲線**（FPR vs. FNR，即 ROC 上下翻轉）： $(0,1) \to (0,\frac{2}{3}) \to (0.2,\frac{2}{3}) \to (0.2,\frac{1}{3}) \to (0.4,\frac{1}{3}) \to (0.4,0) \to (1,0)$。
  3. **PRC 曲線**（Recall vs. Precision，由 $\theta=7.50$ 到 $\theta<2.5$）： $(\frac{1}{3}, 1) \to (\frac{1}{3}, 0.5) \to (\frac{2}{3}, \frac{2}{3}) \to (\frac{2}{3}, 0.5) \to (1, 0.6) \to (1, 0.5) \to (1, \frac{3}{7}) \to (1, \frac{3}{8})$。
     - 可清楚看出鋸齒形狀，且右端點落在 $(1, \frac{3}{8}) = (1, 0.375)$，左端點在 $\theta > 8$ 時無定義，最高有效點在 $(\frac{1}{3}, 1)$。
     - AUPRC（梯形法）：僅算有效區間 $[\frac{1}{3}, 1]$ 為 $0.3778$；若依慣例補上 $(0, 1)$ 則是 $0.7111$。
  4. **最佳門檻 $\arg\min_\theta f(\theta)$**：
     - **當 $\alpha = 1$**（ $f(\theta) = \text{FN} + \text{FP}$）：最小值為 **$2$**，共有**三個區間並列最佳**：
       $$\arg\min_\theta f(\theta) \in (4.5, 5.5) \cup (6.0, 6.5) \cup (7.0, 8.0)$$
       （代表中點為 $\theta = 5.00,\; 6.25,\; 7.50$）。
     - **當 $\alpha = 3$**（ $f(\theta) = 3\,\text{FN} + \text{FP}$）：最小值為 **$2$**，**唯一最佳區間**為：
       $$\arg\min_\theta f(\theta) \in (4.5, 5.5) \quad \text{（代表中點 }\theta = 5.00\text{）}$$
       （因為漏報代價提高為 3 倍，門檻必須往左移以確保 $\text{FN}=0$！）

---

### 11.3 Exercise: DET/ROC 與 PRC 另一範例對照（p.15–p.16）🔇

![p.15 Exercise: DET/ROC](img/perf_clf/p15.png)

![p.16 Exercise: PRC](img/perf_clf/p16.png)

📝 **圖表解讀與 Python 逐點驗算**：
- 注意此兩頁標明 `Another example`，它把 p.14 中 $4.5$ 與 $5.5$ 的類別**對調**了：
  - **負類（`data1`， $n_1 = 5$）**： $2.5,\; 3.5,\; \mathbf{5.5},\; 6.0,\; 7.0$ $\Rightarrow \mu_1 = \frac{24.5}{5} = \mathbf{4.90}$（與圖標題完全一致）。
  - **正類（`data2`， $n_2 = 3$）**： $\mathbf{4.5},\; 6.5,\; 8.0$ $\Rightarrow \mu_2 = \frac{19}{3} \approx \mathbf{6.33}$（與圖標題完全一致）。

| 代表門檻 $\theta$ | TP | FN | FP | TN | FPR | FNR | Precision | Recall | Cost（ $\alpha=1$） | Cost（ $\alpha=3$） |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $< 2.5$（圖示 2.5） | 3 | 0 | 5 | 0 | $100\%$ | $0.00\%$ | $37.50\%$ | $100.00\%$ | 5 | 5 |
| $3.00$ | 3 | 0 | 4 | 1 | $80\%$ | $0.00\%$ | $42.86\%$ | $100.00\%$ | 4 | 4 |
| **$4.00$** | 3 | 0 | 3 | 2 | **$60\%$** | **$0.00\%$** | **$50.00\%$** | **$100.00\%$** | 3 | **3（最小）** |
| $5.00$ | 2 | 1 | 3 | 2 | $60\%$ | $33.33\%$ | $40.00\%$ | $66.67\%$ | 4 | 6 |
| $5.75$ | 2 | 1 | 2 | 3 | $40\%$ | $33.33\%$ | $50.00\%$ | $66.67\%$ | 3 | 5 |
| **$6.25$** | 2 | 1 | 1 | 4 | **$20\%$** | **$33.33\%$** | $66.67\%$ | $66.67\%$ | **2（最小）** | 4 |
| $6.75$ | 1 | 2 | 1 | 4 | $20\%$ | $66.67\%$ | $50.00\%$ | $33.33\%$ | 3 | 7 |
| **$7.50$** | 1 | 2 | 0 | 5 | **$0\%$** | **$66.67\%$** | **$100.00\%$** | **$33.33\%$** | **2（同為最小）** | 6 |
| $> 8.0$（圖示 8.0） | 0 | 3 | 0 | 5 | $0\%$ | $100.00\%$ | 無定義 | $0.00\%$ | 3 | 9 |

- **與投影片圖形交叉驗證**：
  - **p.15 DET 曲線三個紅圈標註**： $\theta=7.50\; (0\%, 66.67\%)$、 $\theta=6.25\; (20\%, 33.33\%)$、 $\theta=4.00\; (60\%, 0\%)$，全部吻合！此例 $\text{AUROC} = \frac{11}{15} \approx 73.33\%$（比 p.14 的 $80\%$ 低，因一個正樣本 4.5 跑到了負樣本 5.5 左邊）。
  - **p.15 Cost Function（右下圖）**：
    - $\alpha = 3$（橘線）唯一最小值在 $\theta = 4.00$（區間 $(3.5, 4.5)$），成本為 $3$。
    - $\alpha = 1$（藍線）最小值為 $2$，圖上只圈了第一個最小值 $\theta = 6.25$（MATLAB `min()` 預設回傳第一個最小點），但表格顯示 **$\theta = 7.50$（區間 $(7.0, 8.0)$）同樣達到最小值 $2$**！
  - **p.16 PRC 曲線兩個紅圈標註**：左上 $\theta = 7.50\; (\text{recall}=33.33\%, \text{precision}=100\%)$，最右轉折 $\theta = 4.00\; (\text{recall}=100\%, \text{precision}=50\%)$，下方繼續垂直掉到 $42.86\%$ 與 $37.50\%$，而且圖上明確省略了 $\theta > 8.0$（因 Precision $= 0/0$ 無定義）。

---

### 11.4 Exercise: DET / PRC 單調性與端點總整理（p.17）🔇

📝 **原題逐項解答**（投影片 p.17 為純文字條列，無圖；注意第 3 點 `DET (FNT vs. FPR)` 係 **`FNR`** 之筆誤）：

| 題目項目 | 遞增／遞減／都不是？ | 原因說明 |
|---|---|---|
| **FNR vs. threshold $\theta$** | **遞增**（非嚴格遞增，non-decreasing） | $\theta$ 越高 $\Rightarrow$ 越多正樣本被判成負類 $\Rightarrow FN$ 單調增加，FNR 從 $0$ 增至 $1$ |
| **FPR vs. threshold $\theta$** | **遞減**（非嚴格遞減，non-increasing） | $\theta$ 越高 $\Rightarrow$ 越少負樣本被誤判成正類 $\Rightarrow FP$ 單調減少，FPR 從 $1$ 降至 $0$ |
| **DET（FNR vs. FPR）** | **遞減**（非嚴格遞減，non-increasing） | 橫軸 FPR 由 $0\to 1$ 對應 $\theta$ 由 $+\infty\to -\infty$，此時 FNR 由 $1$ 單調降至 $0$（反過來 ROC 的 TPR vs. FPR 則是遞增） |
| **Precision vs. threshold $\theta$** | **都不是（None of the above）** | $\theta$ 提高越過負樣本時 $FP$ 減少使 Precision **上升**；但越過正樣本時 $TP$ 減少使 Precision **下降**（如 p.16 右下藍線上下震盪） |
| **Recall vs. threshold $\theta$** | **遞減**（非嚴格遞減，non-increasing） | $\text{Recall} = \text{TPR} = 1 - \text{FNR}$，隨 $\theta$ 增加從 $1$ 單調降至 $0$ |
| **PRC（Precision vs. Recall）** | **都不是（None of the above）** | Recall 增大（ $\theta$ 降低）時，每遇到正樣本 Precision 跳升、遇到負樣本 Precision 下降，呈鋸齒狀非單調（見 p.16 左下） |

- **Endpoints（端點）總結**：
  - **DET**：固定在 **$(0, 1)$**（ $\theta \to +\infty$）與 **$(1, 0)$**（ $\theta \to -\infty$）。
  - **PRC**：右端點在 **$\left(1,\; \frac{P}{P+N}\right)$**（ $\theta \to -\infty$）；左端點在嚴格 $\theta > \max$ 時因 Precision $= 0/0$ 無定義（實務繪圖套件常補 $(0,1)$），若看最高分樣本（無同分）則視其類別為 **$(\frac{1}{P}, 1)$**（正類）或 **$(0, 0)$**（負類）。

---

### 11.5 Exercise: Lift Chart — 隨機分類器（p.18）🔇

![p.18 Exercise: Lift Chart](img/perf_clf/p18.png)

> 題目：Plot the ideal lift chart of a random-guess classifier, with no. of bins equal to 10, and $N:P = 7:3$ where $N$ and $P$ are numbers of negative and positive cases, respectively.

📝 **詳解與驗算**：
- 整體正類比例（positive rate）： $\frac{P}{N+P} = \frac{3}{7+3} = \mathbf{30\%}$。
- 隨機分類器無法把正類往前排，理想上每個 bin（各佔全體 $10\%$）內的正負比例都與母體相同：
  - **Binwise Precision（藍色長條）**：第 1 到第 10 個 bin **全部持平在 $30\%$**（每個 bin 的 Lift $= \frac{30\%}{30\%} = 1$）。
  - **Cumulated Recall（紅色折線）**：每個 bin 各抓到全部正類的 $10\%$，因此呈現**等差直線**： $10\%, 20\%, 30\%, \dots, 100\%$。

---

### 11.6 Exercise: Yet Another Lift Chart — 完美分類器（p.19）🔇

![p.19 Exercise: Yet Another Lift Chart](img/perf_clf/p19.png)

> 題目：Plot the lift chart of a **perfect** classifier when $P = 335$ and $N = 665$, with no. of bins equal to 10.

📝 **詳解與驗算**：
- 總樣本數 $= P + N = 335 + 665 = 1000$，共 10 個 bin $\Rightarrow$ **每個 bin 有 $100$ 筆樣本**，整體正類比例 $= 33.5\%$。
- 因為分類器是**完美**的，所有 $335$ 個正類樣本一定全部排在最前面（第 1～335 名）， $665$ 個負類全排在後面（第 336～1000 名）：

| Bin 編號 | 本 Bin 正類數 | 本 Bin 負類數 | Binwise Precision（本 Bin 正類數 $/ 100$） | 累積正類數 | Cumulated Recall（累積正類數 $/ 335$） |
|---|---:|---:|---:|---:|---:|
| **Bin 1** | 100 | 0 | **$100.0\%$** | 100 | $100/335 \approx \mathbf{29.9\%}$ |
| **Bin 2** | 100 | 0 | **$100.0\%$** | 200 | $200/335 \approx \mathbf{59.7\%}$ |
| **Bin 3** | 100 | 0 | **$100.0\%$** | 300 | $300/335 \approx \mathbf{89.6\%}$ |
| **Bin 4** | 35 | 65 | **$35.0\%$** | 335 | $335/335 = \mathbf{100.0\%}$ |
| **Bin 5–10** | 0 | 100 | **$0.0\%$** | 335 | **$100.0\%$** |

- **圖形特徵記憶**：完美分類器的 Lift Chart 前 $\lfloor P / \text{bin size}\rfloor$ 個 bin 精確率滿格 $100\%$、累積召回率呈斜直線上升；跨界的那一個 bin 精確率等於剩餘正類比例（ $35\%$）且累積召回率直衝 $100\%$；之後所有 bin 精確率歸 $0\%$、累積召回率水平維持 $100\%$（與 p.19 附圖數值完全一致）。
