# Performance Evaluation via Cross Validation（透過交叉驗證進行效能評估）筆記

> 來源：`Performance evaluation via cross validation.pptx`（共 34 頁）＋ `Performance evaluation via cross validation.srt`（影片約 39:04）
> 講者：張智星教授｜FinTech 課程課前預習影片（10/14 週次）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 🎤 | 老師在影片中親口說會考 |
| 🔇 | 投影片有，但影片中沒有講解 |
| 📝 | Claude 補充的推導、算例或更正，不是投影片原文 |

> ⚠️ **錄影年份與考試範圍說明**：依本課程慣例，此課前預習影片為**往年上課錄影**——老師在 36:54 講到 p.32 時說「這是最後一個投影片」，可見錄影當時尚未納入 2025 版投影片新增的 p.33（References）與 p.34（Exercise）。影片中 09:12、29:09 所提的「Quiz」為當年課堂測驗，本學期實際考試範圍請以課堂公告為準；另依張老師出題原則「只要是數學都是容易考的東西」，除了有標記的頁面外，各類交叉驗證的辨識率公式（p.14–26）與 p.34 計算時間練習題（🔇）也建議熟練。

---

## 🔴 考點總覽

★★★ = 有 `Quiz!` 標籤且老師親口說會考；★★ = 僅有 `Quiz!` 標籤；★ = 無標籤，但是其他考點的基礎或重要計算練習。

| 優先 | 投影片 | 要會什麼 | 老師原話（影片時間） |
|---|---|---|---|
| ★★★ | p.7 🔴🎤 | 說出標準資料切分（Training / Validation / Test set）各自的功能，並強調三者必須互斥（Disjoint） | 「Quiz 問你說 training set 它只能用來做 model construction……validation set 是來做 model evaluation、selection……用 test set 再做最後的 model evaluation」（09:12–09:47） |
| ★★★ | p.27 🔴🎤 | 說明 LOOCV 的優點與缺點、如何加速運算（抽共通部分做增量更新），以及**做完 CV 後如何建立最終模型**（選的是模型複雜度／結構，再用整個 training＋validation 重新建模） | 「就是它的好處呢這 quiz 也可能會考一下，就是我把每一個資料都用到最精緻」（29:09–29:17）；「其實你要找的是模型的 complexity，你不是真的要找那個模型……把整個 dataset training 加 validation 丟進去裡面就得到最後的 model」（30:57–31:43） |
| ★★ | p.5 🔴 | 列出分類器效能指標的兩大類（Recognition rate 效度、Computation load 計算量，後者分 Design-time 與 Run-time）與估計準確率的兩大影響因素 | 投影片有 `Quiz!` 標籤指向「Performance indices of a classifier」（02:44–04:16） |
| ★★ | p.8 🔴 | 舉出標準三切分的實務應用情境（作業／競賽由老師保管隱藏測試集；股價預測以歷史資料切訓練／驗證、未來資料當測試集） | 投影片有 `Quiz!` 標籤於第一段旁，影片另舉多項式擬合與台積電股價預測說明（09:50–13:00） |
| ★★ | p.21 🔴 | 說明 $M$-fold Cross Validation 的切分與輪轉流程，並能寫出或計算 $RR_{\text{inside}}$ 與 $RR_{\text{outside}}$ 公式 | 投影片有 `Quiz!` 標籤指向「Data partitioning」（24:46–25:31） |
| ★★ | p.24 🔴 | 定義分層切分（Stratified partitioning）並說明為何重要（各折維持與原資料集最接近的類別比例，避免單折缺漏少數類導致評估不穩定） | 投影片有 `Quiz!` 標籤於「Stratified partitioning」旁（26:24–27:57） |
| ★★ | p.25 🔴 | 說明 LOOCV（ $m=n$）的概念，寫出 $RR_{\text{inside}}$（分母為 $n(n-1)$）與 $RR_{\text{outside}}$（分母為 $n$）公式 | 投影片有 `Quiz!` 標籤指向「Data partitioning」（27:58–28:14） |
| ★ | p.6 | 辨別迴歸與分類中的 Underfitting、Just right、Overfitting，並理解 CV 的核心目標是決定模型複雜度 | 「我們如何決定這個分類器的複雜度……就會決定說它到底是 underfitting 還是 just right 還是 overfitting」（06:06–06:18） |
| ★ | p.15 | 說明 Inside test 為何過於樂觀（1-NNC 必達 100%）及其兩大用途（真實辨識率的上限 upper bound、除錯用） | 「如果你用 one nearest neighbor classifier 永遠得到辨識率是百分之百……can be used as the upper bound……可以幫你帶來的一個 debugging 的效果」（19:17–20:37） |
| ★ | p.22、p.26 | 看懂 $M$-fold CV 與 LOOCV 流程圖，知道不等大小折數需以樣本數加權平均 $RR_{CV}$，且 LOOCV 單筆 $RR_k$ 非 0% 即 100% | 「最後把它再一次做一個加權平均」（25:56–25:58）；「這個 $RR_k$ 呢通常不是 0 就是 100%」（28:41–28:52） |
| ★ | p.31 | 寫出 LOOCV 加速的通用流程（建一次全體模型 → 移除單筆影響 → 評估該筆 → 重複）及適用分類器（KNN、NBC、QC、SVM） | 「造出一個 common model for all data……每一次把一筆的資料把它抽掉……再拿這一筆資料來進行測試」（36:16–36:35） |
| ★ | p.32 | 說明即使使用 CV 仍可能發生 overfitting 的條件（資料量小、特徵維度高）與「過度調高驗證準確率＝間接在驗證資料上訓練」的陷阱 | 「不要把這個 validation 的 accuracy 你想要把它拉得很高……變成 indirectly training on the left-out data」（37:41–38:19） |
| ★ | p.34 🔇 | 計算 $K$-fold CV 與 LOOCV 的總運算時間（給定建模時間與評估時間函數，熟記通用式 $N(2K-1)$） | 🔇 影片未講解（36:54 老師稱 p.32 為最後一頁；此頁為後續新增之計算練習題） |

---

## 1. 效能評估簡介、常見指標與同義詞（p.1–4）｜影片 00:00–02:41

### 1.1 什麼是效能評估（p.2｜00:37–01:03）

- **效能評估（Performance evaluation）**：以一套**客觀程序**推導出分類（classification）或迴歸（regression）模型的**效能指標（performance index, PI）**，又稱 **figure of merit**（中文可稱為「**效度**」）。
- **重要性（四大用途）**：
  1. 比較兩個模型的表現（comparing two models' performance）
  2. 萃取／篩選有用的特徵（extracting useful features）
  3. 決定模型的複雜度（determining a model's complexity）
  4. 自動機器學習（AutoML）

### 1.2 常見效能指標（p.3｜01:06–02:04）

> 老師：「往上比就是越大越好，中文可以講它叫做望大，希望它變得越大越好；那 error rate 就是望小，越小越好……所以你要先定義你的 Performance Index，才知道說你要希望它變大還是希望它變小。」（01:31–02:04）

| 任務類型 | 效能指標（Performance Index） | 方向 | 說明 |
|---|---|---|---|
| **分類（Classification）** | Accuracy（準確率）、Top-$K$ accuracy | ↗（望大） | 越大越好 |
| | Recognition rate（辨識率） | ↗（望大） | 本單元主要稱呼，與 accuracy 通用 |
| | Error rate（錯誤率）、EER（Equal Error Rate，二元分類用） | ↘（望小） | 越小越好 |
| | Precision、Recall、F-measure | ↗（望大） | 越大越好 |
| | AUROC（Area Under ROC）、AUPRC（Area Under PRC） | ↗（望大） | 越大越好 |
| **迴歸（Regression）** | RMSE（Root Mean Squared Error，均方根誤差） | ↘（望小） | 越小越好 |
| | MAE（Mean Absolute Error，平均絕對誤差） | ↘（望小） | 越小越好 |
| | Coefficient of determination（ $R^2$，決定係數） | ↗（望大） | 越大越好 |

### 1.3 本單元同義詞對照（p.4｜02:06–02:41）

本單元聚焦於分類問題，以下各組名詞可互換使用：

| 名詞 A | 同義詞 B | 意義說明 |
|---|---|---|
| Classifiers（分類器） | Models（模型） | 雖模型泛指分類器或迴歸器，本單元指分類器 |
| Recognition rate（辨識率） | Accuracy（準確率） | 實務上也可推廣為任一 PI（AUROC、AUPRC、F-measure 等） |
| Training / validation（訓練／驗證） | Design-time（設計階段） | 建模與挑選模型階段的運算 |
| Test（測試） | Run-time（執行階段） | 模型上線後真正推論／測試階段的運算 |

---

## 2. 分類器的效能指標（p.5）🔴｜影片 02:44–04:16

![p.5 Performance Indices for Classifiers](img/cv/p05.png)

> 老師：「Performance Index 其實如果仔細講可以分成兩大塊，一種是它的效度……第二個是它的計算時間……這邊雖寫的是 recognition rate，事實上指的是 in general 是 any PI……這些推導出來的 PI 會 depends on 你不同的 data partitioning 的方法，以及 model 的 type 和 model 的 complexity。」（02:44–04:12）

### 考點整理（`Quiz!` 標籤指向「Performance indices of a classifier」）

1. **分類器效能指標的兩大面向**：
   - **辨識率／效度（Recognition rate，廣義為任一 PI）**：核心問題是「**如何客觀推導（How to derive it objectively?）**」。
   - **計算量（Computation load）**：包含兩階段（實務受平台、GPU 影響，本單元先聚焦於效度）：
     - **設計階段計算量（Design-time computation）**：training 與 validation 所需時間。
     - **執行階段計算量（Run-time computation）**：test 推論所需時間。
2. **本單元焦點與影響因素**：
   - 焦點：辨識率以及客觀推導它的程序。
   - 估計出的準確率取決於兩件事：
     1. **資料切分方式（Data partitioning）**
     2. **模型種類與複雜度（Model's types and complexity）**

📝 **作答範本（若 Quiz 問分類器效能指標包含哪些？）**：分為兩大類：(1) **效度（Recognition rate 或其他 PI）**，衡量預測準確度；(2) **計算量（Computation load）**，再細分為 **Design-time（訓練與驗證）** 與 **Run-time（測試推論）** 兩階段的運算成本。

---

## 3. 欠擬合與過擬合（p.6）★｜影片 04:20–06:37

![p.6 Underfitting and Overfitting](img/cv/p06.png)

> 老師：「最典型的範例假設有 10 個點，那你是不是用一個 order 等於 9 的多項式 polynomial 剛好就可以經過每一個點，那這條曲線就會扭來扭去，其實這就不是你要的，這就叫做 overfitting……我們這邊的 performance evaluation 從頭到尾，就希望能夠利用 cross validation 方式，來找出來最適合某一個分類器的複雜度，然後能夠讓資料和 model 之間做到 just right。」（05:09–06:37）

| 狀態 | 迴歸（Polynomial Fitting） | 分類（Decision Boundary） | 問題本質 |
|---|---|---|---|
| **Underfitting（欠擬合）** | 資料明顯彎曲卻用直線逼近，誤差大 | 類別邊界明明彎曲卻用直線切分 | 模型能力／複雜度**太低** |
| **Just right!（剛剛好）** | 以適當階數曲線（如拋物線）抓住大趨勢 | 平滑且貼合真實分布的拋物線決策邊界 | 模型複雜度與資料最匹配（**CV 的終極目標**） |
| **Overfitting（過擬合）** | 高階曲線扭曲經過每個訓練點（含雜訊） | 歪扭的決策邊界硬把每個點分開 | 模型複雜度**太高**，把雜訊也背下來，泛化能力差 |

- **核心提問**：
  - 迴歸：如何決定擬合多項式的階數（order of the fitting polynomial）？
  - 分類：如何決定分類器的複雜度（complexity of the classifier）？
  - 解答：透過**交叉驗證（Cross Validation）**客觀挑選。

📝 **補充（為什麼 $n$ 個點用 $n-1$ 階多項式必可完全通過？）**：一個 $d$ 階多項式 $p(x) = a_0 + a_1 x + \dots + a_d x^d$ 有 $d+1$ 個係數。當 $n=10$ 且取 $d = n-1 = 9$ 時，有 10 個未知數與 10 個方程式（只要 $x_i$ 互異，Vandermonde 矩陣可逆），必存在唯一 9 階多項式使所有訓練點誤差精確為 0，但點與點之間會劇烈震盪（Runge 現象），面對新資料時預測誤差極大。

---

## 4. 標準資料切分：概念、情境與特性（p.7–9）🔴🎤｜影片 06:39–14:56

### 4.1 標準資料切分概念（p.7）🔴🎤｜影片 06:39–09:47

![p.7 Canonical Data Partitioning: Concepts](img/cv/p07.png)

> 老師：「Quiz 問你說 training set 它只能用來做 model construction，建造出一個 model 出來或建造出好幾個 model 出來，因為不同的 model 有不同的 complexity；validation set 是來做 model evaluation、selection……有時候不是挑一個 model 出來，是挑一個 model 的 complexity 出來；那 model 的 complexity 出來以後，你用 test set 再做最後的 model evaluation。」（09:12–09:47）

將完整資料集（Whole dataset）切分為**三個互不相交（Disjoint!）**的子集，使資料在建模與評估上達到最佳利用：

| 資料子集 | 功能（背誦關鍵字） | 使用原則與注意事項 |
|---|---|---|
| **Training set（訓練集）** | **For model construction**（建構模型） | 唯一真正拿來訓練模型參數的資料；通常會建構多個不同複雜度的候選模型（例如 order = 1 到 10） |
| **Validation set（驗證集）** | **For model evaluation & selection**（模型評估與選擇） | 評估各候選模型表現，挑選最佳模型**複雜度／結構**，主要目的是**防止 overfitting** |
| **Test set（測試集）** | **For final model evaluation**（最終模型評估） | 與前兩者**完全互斥（Disjoint）**；訓練與調參期間絕對不可碰觸，只在最終評分用一次，**評估完就結束，不能再回去調整模型**（07:33） |

> 老師補充（07:41）：實務上有人會把左邊「Training + Validation」合起來統稱 training set，實際建模時再自行切出真正的 training set 與 validation set。

### 4.2 實務使用情境（p.8）🔴｜影片 09:50–13:00

![p.8 Canonical Data Partitioning: Usage Scenarios](img/cv/p08.png)

投影片列出兩個經典情境（`Quiz!` 標籤位在第一個情境旁）：

1. **作業／競賽情境（隱藏測試集）**：
   - 老師（或競賽主辦方）給你一組資料，並將 **test set** 私下收起來不公開。
   - 你將手邊資料切為 **training set**（用來建構多個候選模型，例如 order = 1～10 的多項式）與 **validation set**（評估並選出最佳階數，例如 order = 3）。
   - 決定最佳複雜度（order = 3）後，把**手邊全部的 training + validation 合併**重新建出最終的 3 階模型，交由老師用隱藏的 **test set** 計算最終誤差（如 RMSE），到此結束。
2. **金融時間序列情境（股價預測，如台積電 30 年歷史資料）**：
   - **今天以前的所有歷史資料（historical data）**：切分成 **training set**（建模）與 **validation set**（選模型、防 overfitting）。
   - **未來的資料（明天、後天……）**：作為 **test set**——在預測當下根本還沒發生，直到日期到了才能取得真實結果並評估預測器表現。

📝 **作答範本（若 Quiz 問如何以標準切分建置與評測模型）**：將原始資料互斥切分為 Training、Validation、Test 三份（若 test set 由外部保留，則將手邊資料再切為 Training 與 Validation）；以 Training 建構多個不同複雜度的模型、以 Validation 評估並決定最佳模型結構／複雜度，再用「Training + Validation」合併重訓最終模型，最後僅用 Test set 評估一次作為最終效度。

### 4.3 標準切分的特性與小資料集對策（p.9｜13:02–14:56）

- **Validation set 核心角色**：用於 model selection，特別是**防止 overfitting**。
- **驗證與測試表現關係**：Validation set 上的表現應與 Test set 接近（或**略高於** Test set，因為在 validation 上挑了最佳者，帶有輕微挑選樂觀偏差）。
- **當資料集太小（small dataset）怎麼辦？**
  1. 在 training & validation set 上改用**交叉驗證（CV）**，透過輪轉（rotation）取得更可靠的準確率估計（例如 100 筆切 10 份，輪流 1 份驗證、9 份訓練，做 10 遍）。
  2. 若沒有額外 test data，只好僅依 CV 結果估計分類器效能，不再保留 test set（屬於簡化做法，較有風險需小心）。

---

## 5. 簡化資料切分方式（p.10–12）｜影片 14:59–17:26

### 5.1 僅切 Training & Test（p.10｜14:59–16:03）

![p.10 Simplified Data Partitioning: Training & Test](img/cv/p10.png)

- **切分**：Training set（建模）與 Test set（最終評估），兩者必須 **Disjoint!**。
- **缺點（Drawback）**：**沒有 validation set 可做 model selection**，只能依 training error 挑模型，極易陷入 **overfitting** 風險，也難以客觀決定模型複雜度。
- **老師特別提醒（資料洩漏陷阱，15:21–15:52）**：很多人會不小心把 test set 混進 training 過程，最常見的例子是**補齊缺漏值（missing value imputation）**——若還沒切分就用全體資料（含 test set）的平均值去補空值，就破壞了 Disjoint 原則！

📝 **數值算例（缺漏值補齊造成的資料洩漏，Python 驗算）**：
假設某特徵的訓練集已觀測值為 `[10, 12, 14]`（另有 1 筆缺漏），測試集觀測值為 `[50, 54]`。
- ✅ **正確做法（先切分再補值）**：僅用訓練集平均 $(10+12+14)/3 = \mathbf{12.00}$ 填補訓練集與測試集的缺漏值，完全不偷看測試集。
- ❌ **錯誤做法（先補值再切分）**：用全體 5 筆平均 $(10+12+14+50+54)/5 = \mathbf{28.00}$ 填補，測試集分布資訊已洩漏進訓練集。

### 5.2 僅切 Training & Validation（p.11｜16:05–16:40）

![p.11 Simplified Data Partitioning: Training & Validation](img/cv/p11.png)

- **切分**：Training set（建模）與 Validation set（模型評估與選擇）。
- **缺點（Drawback）**：**沒有 test set 做最終評估**；若反覆依 validation 表現調參數／複雜度，最後直接拿 validation 結果當最終成績，一樣可能對 validation set **overfitting**。

### 5.3 交叉驗證輪轉（p.12｜16:43–17:26）

![p.12 Simplified Data Partitioning: Cross Validation](img/cv/p12.png)

- **做法**：將資料合為「Training set & validation set」，透過 **cross validation（rotation，輪轉）** 反覆互換訓練與驗證角色。
- **特性**：
  1. 以各驗證折的平均表現，獲得**更穩健（more robust）**的模型效能估計。
  2. **大幅降低對單次資料切分的依賴性（less likely to have dependency on dataset partitioning）**；切得越細並輪轉，結果越穩定。

---

## 6. 效能評估方法總覽與 Inside Test（p.13–15）★｜影片 17:28–20:37

### 6.1 五種常見辨識率推導方法（p.13｜17:28–18:11）

1. **Inside test**（不建議拿來當最終評分，但可作上限與除錯）
2. **One-side holdout test**（單邊保留測試）
3. **Two-side holdout test**（雙邊保留測試，即 2-fold CV）
4. **$M$-fold cross validation**（ $M$ 折交叉驗證）
5. **Leave-one-out cross validation (LOOCV)**（留一法交叉驗證）

- **終極目標（Ultimate goal）**：找到一個 **just-right** 模型以獲得最佳預測力——既無 underfitting 也無 overfitting，且計算時間合理。

### 6.2 Inside Test 概念與公式（p.14｜18:14–18:50）

![p.14 Inside Test: Concept](img/cv/p14.png)

- **切分方式**：用**全部資料集 $D$** 同時進行訓練與評估。
- **名稱**：Inside-test recognition rate，又稱 **resubstitution recognition rate（重代換辨識率）**。
- **數學定義**：
  - 資料集 $D = \{(\mathbf{x}_i, y_i) \mid i = 1, 2, \dots, n\}$，其中 $\lvert D \rvert = n$。
  - $F_D(\bullet)$：由資料集 $D$ 訓練出來的模型。
  - 辨識率（括號內 `==` 為指示函數，預測正確為 $1$、錯誤為 $0$）：
    $$RR_{\text{inside}} = \frac{1}{\lvert D \rvert} \sum_{i=1}^{n} \bigl(y_i == F_D(\mathbf{x}_i)\bigr)$$

### 6.3 Inside Test 特性與用途（p.15）★｜影片 18:55–20:37

> 老師：「如果你用 one nearest neighbor classifier 永遠得到辨識率是百分之百，因為它每次找最近鄰就找到它自己……can be used as the upper bound，這一點比較重要……如果得到的 inside-test recognition rate 已經蠻低的話，表示前面就已經出問題了……所以這是 inside test 可以幫你帶來的一個 debugging 的效果。」（19:17–20:37）

- **過於樂觀（Too optimistic）**：因為用看過的資料考模型，辨識率必然偏高。
  - **經典反例**：**1-NNC（1-Nearest Neighbor Classifier）** 的 Inside-test RR **永遠是 100%**（每筆資料在訓練集中離自己距離為 $0$，最近鄰就是自己，除非兩筆完全同座標卻不同標籤）。
- **兩大實用價值**：
  1. **作為真實辨識率的上限（Upper bound）**：若 Inside-test 只有 95%，真實測試辨識率幾乎不可能超過它。
  2. **除錯（Debugging）**：若連 Inside-test RR 都很低，代表根本還不用做 CV，前端就已經出問題，可能原因包含：
     - 資料集的**特徵太差（Bad features）**，不具區辨力；
     - **建模方法／設定不佳（Bad method for model construction）**，例如類神經網路沒訓練好／超參數沒調好、或 K-means 分群沒收斂到好解。

---

## 7. One-side 與 Two-side Holdout Test（p.16–20）｜影片 20:41–24:43

### 7.1 One-side Holdout Test 概念與公式（p.16｜20:41–21:46）

![p.16 One-side Holdout Test: Concept](img/cv/p16.png)

- **切分方式**：將資料集一刀切成兩份互斥集合 $D = A \oplus B$（ $\oplus$ 表示互斥聯集， $A \cap B = \emptyset, A \cup B = D$）：
  - $A = \{(\mathbf{x}_i^A, y_i^A) \mid i = 1, \dots, \lvert A \rvert\}$：Training set（建模得 $F_A(\bullet)$）。
  - $B = \{(\mathbf{x}_i^B, y_i^B) \mid i = 1, \dots, \lvert B \rvert\}$：Validation set（評估效度）。
- **數學公式**：
  $$RR_{\text{inside}} = \frac{1}{\lvert A \rvert} \sum_{i=1}^{\lvert A \rvert} \bigl(y_i^A == F_A(\mathbf{x}_i^A)\bigr)$$
  $$RR_{\text{outside}} = \frac{1}{\lvert B \rvert} \sum_{i=1}^{\lvert B \rvert} \bigl(y_i^B == F_A(\mathbf{x}_i^B)\bigr)$$

### 7.2 One-side Holdout Test 特性（p.17｜21:49–22:43）

- **缺點**：結果**高度受資料切分方式影響**（不同切法會得到明顯不同的準確率）。
- **適用時機**：當**訓練（design-time）計算量極高**時採用，例如**深度類神經網路（DNN）**。
  - 老師舉例（22:16–22:39）：實驗室做 MP3 人聲與伴奏分離的 DNN 系統，訓練一次要「七天七夜」，根本沒餘力做多折交叉驗證，只能切一次用 one-side holdout 評估。

### 7.3 Two-side Holdout Test 概念與公式（p.18｜22:46–23:26）

![p.18 Two-side Holdout Test: Concept](img/cv/p18.png)

- **切分方式**： $D = A \oplus B$，先以 $A$ 訓練、 $B$ 驗證，再**角色互換（role reversal）**以 $B$ 訓練、 $A$ 驗證。令 $F_X(\bullet)$ 為以資料集 $X$ 建構之模型：
  $$RR_{\text{inside}} = \frac{\sum_{i=1}^{\lvert A \rvert} \bigl(y_i^A == F_A(\mathbf{x}_i^A)\bigr) + \sum_{i=1}^{\lvert B \rvert} \bigl(y_i^B == F_B(\mathbf{x}_i^B)\bigr)}{\lvert A \rvert + \lvert B \rvert}$$
  $$RR_{\text{outside}} = \frac{\sum_{i=1}^{\lvert A \rvert} \bigl(y_i^A == F_B(\mathbf{x}_i^A)\bigr) + \sum_{i=1}^{\lvert B \rvert} \bigl(y_i^B == F_A(\mathbf{x}_i^B)\bigr)}{\lvert A \rvert + \lvert B \rvert}$$

### 7.4 Two-side Holdout Test 流程圖與加權公式（p.19｜23:31–24:08）

![p.19 Two-side Holdout Test: Block Diagram](img/cv/p19.png)

- 又稱 **two-fold cross-validation（2 折交叉驗證）**。
- 流程：
  - Dataset $A$ 建構 **Model $A$** → 用 Dataset $B$ 評估得 $RR_{B \to A}$
  - Dataset $B$ 建構 **Model $B$** → 用 Dataset $A$ 評估得 $RR_{A \to B}$
- **Outside test 加權平均公式**：
  $$RR_{CV} = \frac{\lvert A \rvert \cdot RR_{A \to B} + \lvert B \rvert \cdot RR_{B \to A}}{\lvert A \rvert + \lvert B \rvert}$$

📝 **符號方向與等價推導**：注意下標箭頭代表「**被測資料集 $\to$ 測試用的模型**」—— $RR_{A \to B}$ 是拿 $A$ 去測 Model $B$（共測 $\lvert A \rvert$ 筆），故 $\lvert A \rvert \cdot RR_{A \to B} = \sum_{i=1}^{\lvert A \rvert}(y_i^A == F_B(\mathbf{x}_i^A))$ 恰好是 $A$ 答對的筆數；同理 $\lvert B \rvert \cdot RR_{B \to A}$ 是 $B$ 在 Model $A$ 上答對的筆數。兩者相加除以總筆數 $\lvert A \rvert + \lvert B \rvert$，**完全等價於 p.18 的 $RR_{\text{outside}}$**！當 $\lvert A \rvert \neq \lvert B \rvert$（例如總筆數為奇數）時，必須用樣本數加權，不能直接除以 $2$。

### 7.5 Two-sided Holdout Test 特性（p.20｜24:10–24:43）

- **優點**：比 one-side 更完整利用資料集（每筆資料都當過 1 次訓練、1 次驗證）。
- **缺點**：因只切兩份，仍相當受切分方式影響。
- **適用時機**：仍適用於訓練成本高的模型（只訓練 2 次；老師戲稱原本七天七夜變成十四天十四夜，只要不斷電還跑得出來）。

---

## 8. $M$-fold Cross Validation 與分層切分（p.21–24）🔴｜影片 24:46–27:57

### 8.1 $M$-fold Cross Validation 概念與公式（p.21）🔴｜影片 24:46–25:31

![p.21 M-fold Cross Validation: Concept](img/cv/p21.png)

> 老師：「100 筆資料裡面我可以把它分成 10 份，那這時候 $m$ 就等於 10，那每一份就有 10 筆資料……遮掉一份然後另外用 9 份去做訓練，被遮掉這一份再丟進去做測試，可以這樣 rotate 做 10 遍然後再做一個加權平均出來……這邊寫 $RR$ 都是 recognition rate，你可以把它改成 AUROC 或是 AUPRC 或是 F-measure 都可以。」（24:52–25:31）

- **切分步驟**（`Quiz!` 標籤指向「Data partitioning」）：
  1. 將資料集切成 $m$ 個互斥子集（folds）： $D = D_1 \oplus D_2 \oplus \dots \oplus D_m$。
  2. 留出 1 份（ $D_j$）作驗證，其餘 $m-1$ 份（ $D - D_j$）作訓練，建構模型 $F_{D - D_j}(\bullet)$。
  3. 輪流重複 $m$ 次，最後彙總計算辨識率。
- **數學公式**：
  $$RR_{\text{inside}} = \frac{\displaystyle\sum_{j=1}^{m} \sum_{(\mathbf{x}_i, y_i) \in D - D_j} \bigl(y_i == F_{D - D_j}(\mathbf{x}_i)\bigr)}{\displaystyle\sum_{j=1}^{m} \lvert D - D_j \rvert}$$
  $$RR_{\text{outside}} = \frac{\displaystyle\sum_{j=1}^{m} \sum_{(\mathbf{x}_i, y_i) \in D_j} \bigl(y_i == F_{D - D_j}(\mathbf{x}_i)\bigr)}{\displaystyle\sum_{j=1}^{m} \lvert D_j \rvert}$$

📝 **分母化簡與直覺理解**：設總樣本數 $\lvert D \rvert = n$。
- **Outside test 分母**： $\sum_{j=1}^{m} \lvert D_j \rvert = n$（每筆資料在 $m$ 輪中剛好被留出驗證 **1 次**）。
- **Inside test 分母**： $\sum_{j=1}^{m} \lvert D - D_j \rvert = \sum_{j=1}^{m} (n - \lvert D_j \rvert) = mn - n = (m-1)n$（每筆資料在 $m$ 輪中剛好參與訓練 **$m-1$ 次**）。當 $m=n$ 時，此分母即退化為 $n(n-1)$，與 p.25 LOOCV 公式完全一致！

### 8.2 $M$-fold CV 流程圖與加權公式（p.22）★｜影片 25:33–25:58

![p.22 M-fold Cross Validation: Block Diagram](img/cv/p22.png)

- 第 $k$ 輪中，以 $D - D_k$ 建構 **Model $k$**，再以 $D_k$ 評估得到第 $k$ 折辨識率 $RR_k$。
- 整體交叉驗證辨識率（**Outside test**）：
  $$RR_{CV} = \frac{\displaystyle\sum_{k=1}^{m} \lvert D_k \rvert \cdot RR_k}{\displaystyle\sum_{k=1}^{m} \lvert D_k \rvert}$$

📝 **數值算例（為何不等大折數一定要加權平均？Python 驗算）**：
假設 $n = 10$ 筆資料做 3-fold CV，切分為 $\lvert D_1 \rvert = 4$（答對 3 筆， $RR_1 = 75.00\%$）、 $\lvert D_2 \rvert = 3$（答對 3 筆， $RR_2 = 100.00\%$）、 $\lvert D_3 \rvert = 3$（答對 1 筆， $RR_3 = 33.33\%$）：
- ✅ **加權平均（正確）**： $RR_{CV} = \dfrac{4 \times 0.75 + 3 \times 1.00 + 3 \times (1/3)}{4 + 3 + 3} = \dfrac{3 + 3 + 1}{10} = \mathbf{70.00\%}$，與總答對率 $7/10 = 70.00\%$ 精確相等。
- ❌ **簡單平均（有誤差）**： $(75.00\% + 100.00\% + 33.33\%) / 3 = \mathbf{69.44\%}$（偏差 $-0.56\%$）。僅當每一折筆數完全相等時，簡單平均才等於加權平均。

### 8.3 $M$-fold CV 特性（p.23｜26:02–26:22）

- **特例連結**：
  - $m = 2 \implies$ **Two-sided holdout test**（雙邊保留測試）。
  - $m = n \implies$ **Leave-one-out cross validation (LOOCV)**。
- **$m$ 值的選取原則**：取決於所選模型的**計算量（computation load）**——模型訓練越慢， $m$ 選越小（實務常見 $m = 5$ 或 $m = 10$）。

### 8.4 分層切分（Stratified Partitioning）（p.24）🔴｜影片 26:24–27:57

![p.24 Stratified Partitioning for Cross Validation](img/cv/p24.png)

> 老師：「你在切個數的時候呢，每一個 fold 裡面每一個 class 的比例要盡量接近於原來資料 class 的比例……如果你不這樣切，有時候萬一你切到一個 fold 你根本 class 2 裡面很少甚至沒有，做 evaluation 的時候就會比較不穩定。」（26:33–27:57）

- **定義（`Quiz!` 考點）**：**分層切分（Stratified partitioning）**要求**每一折（fold）中各類別樣本數的比例，都盡可能與原始完整資料集的類別比例相同**。
- **投影片圖示範例**：
  - 原始資料共有 Class 1 的 **6 筆**（橘點）與 Class 2 的 **9 筆**（紅點），原始類別比例為 $6:9 = \mathbf{2:3}$。
  - 切為 3 折（Fold 1、Fold 2、Fold 3）時，**每一折皆分配 2 筆 Class 1 ＋ 3 筆 Class 2**，完美維持 $2:3$ 比例。

📝 **口誤註記與不整除算例（Python 驗算）**：
- **老師口誤提醒**：影片 26:54–27:05 老師口頭說成「Class 1 有 9 筆、Class 2 有 6 筆（9:6）」，把兩類別的數量說反了；請以投影片原圖為準（Class 1 共 6 筆、Class 2 共 9 筆，比例 `Class size ratio = 2:3`）。
- **不整除時的做法**：若總資料為 Class 1 = 7 筆、Class 2 = 10 筆（原始 Class 1 占比 $7/17 = 41.18\%$）要切 3 折，可分配為 Fold 1（3:4，占比 $42.86\%$）、Fold 2（2:3，占比 $40.00\%$）、Fold 3（2:3，占比 $40.00\%$），使各折比例最接近原資料集。

📝 **作答範本（若 Quiz 問什麼是 Stratified CV 及為何使用？）**：Stratified $M$-fold CV 是在將資料分成 $m$ 折時，確保每一折內各類別樣本數的比例盡可能接近原始資料集的類別比例。優點是避免隨機切分造成某些折缺少特定類別（特別在類別不平衡時），讓交叉驗證的效能估計更穩定可靠。

---

## 9. Leave-one-out Cross Validation（LOOCV）（p.25–27）🔴🎤｜影片 27:58–31:44

### 9.1 LOOCV 概念與公式（p.25）🔴｜影片 27:58–28:14

![p.25 Leave-one-out CV: Concept](img/cv/p25.png)

- **定義（`Quiz!` 標籤指向「Data partitioning」）**：即 $M$-fold CV 的極端特例——令 $m = n$（資料總筆數），每一折剛好只含 1 筆資料 $D_i = \{(\mathbf{x}_i, y_i)\}$。
- **數學公式**：
  - 資料集 $D = \{(\mathbf{x}_1, y_1), (\mathbf{x}_2, y_2), \dots, (\mathbf{x}_n, y_n)\}$
  - $F_{D - (\mathbf{x}_j, y_j)}(\bullet)$：移除第 $j$ 筆資料後，由其餘 $n-1$ 筆資料所建構的模型。
  - Inside-test 與 Outside-test 辨識率：
    $$RR_{\text{inside}} = \frac{\displaystyle\sum_{j=1}^{n} \sum_{(\mathbf{x}_i, y_i) \in D - (\mathbf{x}_j, y_j)} \bigl(y_i == F_{D - (\mathbf{x}_j, y_j)}(\mathbf{x}_i)\bigr)}{n \cdot (n - 1)}$$
    $$RR_{\text{outside}} = \frac{\displaystyle\sum_{i=1}^{n} \bigl(y_i == F_{D - (\mathbf{x}_i, y_i)}(\mathbf{x}_i)\bigr)}{n}$$

### 9.2 LOOCV 流程圖（p.26）★｜影片 28:17–28:56

![p.26 Leave-one-out CV: Block Diagram](img/cv/p26.png)

> 老師：「把第 $k$ 筆資料先把它遮起來，除了第 $k$ 筆以外其他資料都送進來建出一個模型出來，然後再把第 $k$ 筆資料丟進去 evaluate……因為事實上這只有一筆，如果你算 accuracy 的話，這個 $RR_k$ 呢通常不是 0 就是 100%，100% 就是它對的，0% 就是它錯的。」（28:25–28:52）

- 單筆驗證結果 $RR_k \in \{0\%, 100\%\}$（只有對或錯）。
- 整體 LOOCV 辨識率（**Outside test**，因每折大小皆為 $1$，直接算術平均即可）：
  $$RR_{\text{LOOCV}} = \frac{\displaystyle\sum_{k=1}^{n} RR_k}{n}$$

📝 **手算對照範例：1-NNC 的 Inside Test vs LOOCV（Python 驗算）**：
設 5 筆一維分類資料 $D = \{(1, A), (2, A), (3.5, B), (5.5, B), (6.5, B)\}$，採 1-NNC（歐氏距離最近鄰）：
- **Inside test**：每筆資料離自己距離為 $0$，全部預測正確 $\implies RR_{\text{inside}} = 5/5 = \mathbf{100\%}$。
- **LOOCV**：逐一留出 1 筆，用其餘 4 筆找最近鄰：

| 輪次 $k$ | 留出樣本 $(\mathbf{x}_k, y_k)$ | $D - \{(\mathbf{x}_k, y_k)\}$ 中的最近鄰 | 預測類別 | 單筆 $RR_k$ |
|---|---|---|---|---|
| 1 | $(1, A)$ | $(2, A)$，距離 $1$ | $A$ | $100\%$ |
| 2 | $(2, A)$ | $(1, A)$，距離 $1$（比 $(3.5, B)$ 的距離 $1.5$ 近） | $A$ | $100\%$ |
| 3 | $(3.5, B)$ | $(2, A)$，距離 $1.5$（比 $(5.5, B)$ 的距離 $2$ 近） | $A$（誤判） | $0\%$ |
| 4 | $(5.5, B)$ | $(6.5, B)$，距離 $1$ | $B$ | $100\%$ |
| 5 | $(6.5, B)$ | $(5.5, B)$，距離 $1$ | $B$ | $100\%$ |

- **結果**： $RR_{\text{LOOCV}} = (100\% + 100\% + 0\% + 100\% + 100\%)/5 = 4/5 = \mathbf{80\%}$（而 $RR_{\text{inside}}$ 在 5 輪共 $5 \times 4 = 20$ 次訓練集內評測中仍為 $20/20 = 100\%$）。可見 LOOCV 能準確揭露邊界點 $(3.5, B)$ 的泛化誤差，且結果**完全確定（deterministic）、不依賴隨機切分**！

### 9.3 LOOCV 特性、加速與最終模型建構（p.27）🔴🎤｜影片 28:59–31:44

![p.27 Leave-one-out CV: Characteristics](img/cv/p27.png)

> 老師：「就是它的好處呢這 quiz 也可能會考一下，就是我把每一個資料都用到最精緻啊……跟 data partition 沒有關係……那 drawback 但是很慢（slow），因為你有一千筆資料你就是要 construct 一千個 model。」（29:09–29:42）
> 老師：「最重要你會發覺說……其實你要找的是模型的 complexity，你不是真的要找那個模型……所以最後 use the selected model structure，把整個 dataset（training + validation）丟進去裡面，就得到最後的 model，再拿 test set 去測最後的 model 有多好。」（30:24–31:44）

本頁包含**三大必背考點**：

1. **LOOCV 的優點與缺點**：
   - **優點（Strength）**：將資料集利用到極致（每次幾乎用全部 $n-1$ 筆訓練，且與隨機切分無關），得出**最可靠的準確率估計（reliable accuracy estimate）**。
   - **缺點（Drawback）**：必須執行模型建構 **$n$ 次 $\implies$ 運算非常慢（Slow!）**。
2. **如何加速 LOOCV（To speed up LOOCV）**：
   - 先用全體資料建構一個**可重複使用的共通部分（common part）**，每輪只以增量更新（incremental update）扣除被留出那 1 筆資料的影響，而不必從頭重建模型。
   - 範例：針對 **QC（Quadratic Classifier）** 或 **NBC（Naïve Bayes Classifier）**，先算出全域均值（global mean）與共變異數（covariance），每輪扣除單筆樣本的貢獻即可。
3. **做完 CV 後如何建構最終模型（How to construct the final model after CV?）**：
   - **核心觀念**：CV 產出的 $m$ 個（或 $n$ 個）模型只是用來評估並**挑選最佳模型結構／複雜度**（例如多項式階數 $d=3$），**並不是從這 $m$ 個模型中隨便挑一個當最終模型**！
   - **正確作法**：確定最佳模型結構／複雜度後，使用該結構在**完整可用資料集（training set + validation set 全部合併）**上**重新訓練出最終模型**，最後再以獨立的 test set 測試。

📝 **作答範本（p.27 綜合問答題）**：
- **Q1：LOOCV 優缺點？** 優點是資料利用率最高且結果不受隨機切分影響，能得到最可靠的準確率估計；缺點是需重建模型 $n$ 次，計算成本高、速度慢。
- **Q2：如何加速 LOOCV？** 先以全部資料計算可共用的統計量／共通模型（如 QC、NBC 的全域均值與共變異數），每輪僅移除單筆留出樣本的影響來更新模型並驗證。
- **Q3：做完 CV 後如何產生最終模型？** 以 CV 選出的最佳模型結構／複雜度，將所有 training set 與 validation set 合併重新訓練出最終模型，最後才送入 test set 進行最終評測。

---

## 10. 交叉驗證的應用與實例（p.28–30）｜影片 31:48–36:00

### 10.1 六大應用場景（p.28｜31:48–32:53）

1. **特徵選擇（Feature selection）**：於分類／迴歸中挑選最具區辨力的特徵子集。
2. **決定模型複雜度（Model complexity determination）**：
   - 多項式擬合的階數決定（Order determination in polynomial fitting）。
   - VQ-based 1-NNC（向量量化 1-近鄰分類器）的原型個數（Number of prototypes，以 K-means 群數控制複雜度：prototype 越多，模型越複雜）。
3. **跨模型效能比較（Performance comparison among different models）**。
4. **超參數調整（Meta parameter tuning）**。
5. **異常點偵測（Outlier detection）**：**特別適合用 LOOCV**（若留出某筆樣本後模型變化劇烈或該筆誤差極大，該筆可能是 outlier）。
6. **AutoML**：自動搜尋模型結構與超參數時，需靠 CV 客觀評分。

### 10.2 實例一：特徵選擇（p.29｜32:58–33:59）

![p.29 CV Example: Feature Selection](img/cv/p29.png)

- **設定**：**Wine dataset**（義大利三個產區的葡萄酒，13 個理化特徵如酸鹼度、透光度、Flavanoids 等）＋ **Naïve Bayes Classifier (NBC)** ＋ **Sequential Forward Selection (SFS，循序前向選擇)** ＋ **LOOCV**。
- **結果**：只需選出少數特徵（圖中紅點標示的 `Flavanoids, Alcohol, Hue, Proline` 等 4 個特徵），即可達到最高驗證辨識率 **97.75%**，比全部 13 個特徵更精簡且準確率更高。

📝 **圖表數字驗算（Python 驗算）**：
- 圖表標題寫 `91 models, best RR=97.75%`：
  - **為何共評估 91 個模型？** $d = 13$ 個特徵做 SFS，第 1 輪試 13 個單一特徵、第 2 輪固定最佳 1 個後試剩餘 12 個……直到第 13 輪試最後 1 個，總模型數為：
    $$13 + 12 + 11 + \dots + 1 = \frac{13 \times 14}{2} = \mathbf{91}$$
  - **為何最佳辨識率為 97.75%？** UCI Wine 資料集共 $n = 178$ 筆樣本，LOOCV 答對 174 筆時： $174 / 178 = 0.977528\dots \approx \mathbf{97.75\%}$！

### 10.3 實例二：多項式擬合階數決定（p.30｜34:02–36:00）

![p.30 CV Example: Order Determination in Polynomial Fitting](img/cv/p30.png)

> 老師：「training 隨著 model 越來越複雜，它是一路往下掉；但對 validation 來講，它是降低了以後又往上爬高……所以最好的 order 在這一點，order 等於 2 可以達到最好的效果，just right。」（35:30–35:59）

- **設定**：美國人口普查資料（**US Census dataset**，橫軸為年份 1790–1990，縱軸為人口數百萬）做年份多項式擬合，以 **LOOCV** 計算不同階數（order 0 到 18）的 RMSE。
- **右圖曲線解讀（必看經典 U 型驗證誤差曲線）**：
  - **藍線（Training RMSE）**：隨多項式階數提高，**單調遞減**（模型越複雜，擬合訓練點越貼近）。
  - **綠線（Validating RMSE）**：階數 0 → 2 急速下降，在 **order = 2** 達最低點（紅圈標示 `Min. of validating RMSE`），超過 2 階後開始震盪爬升，到 18 階暴衝破 $10^4$（嚴重 Overfitting）。
- **結論**：客觀選出 **Best order = 2**（just right）。

---

## 11. LOOCV 加速實作與使用 CV 的陷阱（p.31–32）★｜影片 36:04–39:04

### 11.1 LOOCV 運算效率提升（p.31）★｜影片 36:04–36:51

- **目標**：加速 LOOCV 的效能評估（承接 p.27 ★★★ 考點）。
- **通用流程（Common scenario）**：
  1. 以**全部資料集**建構一個共通模型（Construct a common model for all dataset）。
  2. 更新此模型，**移除單筆 I/O pair 的影響**（Update the model to remove the effect of an I/O pair）。
  3. 用這筆被移除的 I/O pair 評估更新後的模型（Use the I/O pair to evaluate the updated model）。
  4. 重複上述流程，直到所有 I/O pairs 皆評估完畢。
- **適用分類器**：
  - **K-nearest-neighbor classifiers（KNN）**（只需算一次全體成對距離矩陣，評估第 $k$ 筆時忽略自己與自己的距離 0 即可！）
  - **Naïve Bayes classifiers（NBC）**
  - **Quadratic classifiers（QC）**
  - **SVM** 等

📝 **投影片筆誤更正 & 增量更新推導（Python 驗算）**：
- **投影片步驟 4 筆誤**：原投影片寫 `4. Go back to step 1 until all I/O pairs are done.`，若每輪都回到 **step 1**（重建全體共通模型）就完全失去加速意義！實際上步驟 1 只需執行一次，迴圈應回到 **step 2**（從同一個共通模型依序移除下一筆資料的影響）。
- **NBC / QC 移除單筆樣本的增量更新公式（以單維均值與樣本變異數為例）**：
  預先以全體 $n$ 筆算出總和 $S = \sum_{i=1}^n x_i$ 與平方和 $Q = \sum_{i=1}^n x_i^2$（ $O(n)$ 一次完成）。移除第 $k$ 筆 $x_k$ 後，僅需 $O(1)$ 時間即可更新：
  $$\mu_{-k} = \frac{S - x_k}{n - 1}, \qquad s_{-k}^2 = \frac{(Q - x_k^2) - (n - 1)\mu_{-k}^2}{n - 2}$$
  **驗算例子**：資料 `[2, 4, 6, 8, 10]`（ $n=5, S=30, Q=220$），移除 $x_1 = 2$ 得 $\mu_{-1} = (30-2)/4 = \mathbf{7.0}$， $s_{-1}^2 = ((220-4) - 4 \times 49)/3 = (216 - 196)/3 = 20/3 \approx \mathbf{6.6667}$，與直接重算 `[4, 6, 8, 10]` 的結果完全一致！如此將總複雜度由 $O(n^2)$ 降至 $O(n)$。

### 11.2 使用 CV 的警語與陷阱（p.32）★｜影片 36:54–39:04

> 老師：「不要把這個 validation 的 accuracy 你想要把它拉得很高……你可以把類神經網路 hidden layer 加很多層、變很多 meta parameter 改來改去調來調去……會出現什麼危機呢？變成 indirectly training on the left-out data，就變成 indirectly training on the validation data。」（37:41–38:22）
> 老師：「你用一個 feature selection 在一個 random dataset 裡面去跑一遍……你亂猜就是 50% 的辨識率……但你真的拿這 dataset 去做 feature selection，它也是辨識率會到達 70、會到達 80，所以那根本完全是騙人的。」（38:32–38:56）

1. **即使使用 CV，仍容易發生 Overfitting 的兩大條件**：
   - **資料集很小（Dataset is small）**。
   - **特徵維度很高（Feature dimension is high）**。
2. **過度調校的陷阱**：
   - 切勿為了把 validation accuracy 衝到極高而反覆增減超參數／挑選特徵；這會讓你陷入**間接在留出資料（驗證集）上訓練（indirectly training on the left-out data）**的危機，造成嚴重的「對驗證集過擬合」。
3. **經典反例（純隨機資料集上的特徵選擇）**：
   - 在標籤與特徵完全無關的二元隨機資料集上，真實泛化準確率應為 **50%**；但若在高維特徵中不斷挑選使 CV 分數最高的特徵，驗證準確率會被硬拉高到 **70%～80%**，完全是假象（選擇偏差，selection bias）。這也是為什麼仍需保留完全未碰觸的 **test set** 做最終把關！

📝 **數值模擬驗證（Python 實測）**：
以亂數種子產生 $n = 30$ 筆（正負各 15 筆）、 $d = 50$ 維彼此獨立的標準常態純雜訊特徵，對每個單一特徵分別以最近質心分類器做 LOOCV：雖然理論真實準確率必為 **50.00%**，但單純挑出 50 個特徵中 LOOCV 最高者（特徵 #6），其驗證辨識率竟高達 $21/30 = \mathbf{70.00\%}$！若再進一步做多特徵組合搜尋（SFS），虛高的驗證準確率還會繼續攀升，證實老師的警語。

---

## 12. 參考資料與計算時間練習題（p.33–34）🔇｜影片未講解

> 🔇 老師於 36:54 講完 p.32 即結束錄影，p.33 與 p.34 為後續新增頁面，影片中未講解；以下為 p.34 計算題的完整推導、驗算與延伸公式。

### 12.1 參考資料（p.33）🔇

- *Cross-Validation: Unveiling Model Performance*: `https://statusneo.com/cross-validation-unveiling-model-performance/`

### 12.2 練習題：交叉驗證的運算時間（p.34）★🔇

![p.34 Exercise: Computing Time for Cross Validation](img/cv/p34.png)

- **題目原意**：
  - 對含 $n$ 筆 I/O pairs 的資料集進行**建模（building a model）**需要 **$2n$ 秒**。
  - 對含 $m$ 筆 I/O pairs 的資料集進行**評估（evaluating the model）**需要 **$m$ 秒**。
  - 現有一組共 **$N = 100$ 筆** I/O pairs 的資料集，請問：
    1. 執行 **10-fold cross validation** 的總耗時為何？
    2. 執行 **leave-one-out cross validation (LOOCV)** 的總耗時為何？
- **投影片答案**：(1) **1,900 sec**；(2) **19,900 sec**。

📝 **完整推導與 Python 驗算**：

1. **第一題：10-fold CV（ $N = 100, K = 10$）**
   - 資料均分為 10 折，每折大小為 $100 / 10 = 10$ 筆。
   - **每一輪（共 10 輪）**：
     - 訓練資料量： $n_{\text{train}} = 100 - 10 = 90$ 筆 $\implies$ 建模時間 $= 2 \times 90 = 180$ 秒。
     - 驗證資料量： $m_{\text{val}} = 10$ 筆 $\implies$ 評估時間 $= 1 \times 10 = 10$ 秒。
     - 單輪耗時： $180 + 10 = 190$ 秒。
   - **10 輪總時間**：
     $$T_{10\text{-fold}} = 10 \times (2 \times 90 + 10) = 10 \times 190 = \mathbf{1,900\text{ 秒}}$$

2. **第二題：Leave-one-out CV（ $N = 100, K = 100$）**
   - 資料分為 100 折，每折剛好 $1$ 筆。
   - **每一輪（共 100 輪）**：
     - 訓練資料量： $n_{\text{train}} = 100 - 1 = 99$ 筆 $\implies$ 建模時間 $= 2 \times 99 = 198$ 秒。
     - 驗證資料量： $m_{\text{val}} = 1$ 筆 $\implies$ 評估時間 $= 1 \times 1 = 1$ 秒。
     - 單輪耗時： $198 + 1 = 199$ 秒。
   - **100 輪總時間**：
     $$T_{\text{LOOCV}} = 100 \times (2 \times 99 + 1) = 100 \times 199 = \mathbf{19,900\text{ 秒}}$$

3. **通用化公式（考試改數字速算）**：
   設總資料筆數為 $N$（可被 $K$ 整除），建模單筆係數為 $a$（本題 $a=2$）、評估單筆係數為 $b$（本題 $b=1$），執行 $K$-fold CV 時：
   - 總訓練資料人次 $= K \cdot \left(N - \frac{N}{K}\right) = N(K - 1)$
   - 總驗證資料人次 $= K \cdot \frac{N}{K} = N$（無論 $K$ 為何，每筆資料皆剛好被驗證 1 次！）
   - **總耗時公式**：
     $$T(N, K) = a \cdot N(K - 1) + b \cdot N = N\bigl(a(K - 1) + b\bigr)$$
   代入本題 $a=2, b=1$ 得 $T(N, K) = N(2K - 1)$：

   | 方法 | 折數 $K$ | 每折訓練量 | 每折驗證量 | 單折耗時 | CV 總耗時 $N(2K-1)$ | 若再加建最終模型（ $+2N = 200$ 秒） |
   |---|---|---|---|---|---|---|
   | Two-side holdout (2-fold) | $2$ | $50$ | $50$ | $150$ 秒 | $300$ 秒 | $500$ 秒 |
   | 5-fold CV | $5$ | $80$ | $20$ | $180$ 秒 | $900$ 秒 | $1,100$ 秒 |
   | **10-fold CV（本題 1）** | **$10$** | **$90$** | **$10$** | **$190$ 秒** | **$1,900$ 秒** | $2,100$ 秒 |
   | **LOOCV（本題 2）** | **$100$** | **$99$** | **$1$** | **$199$ 秒** | **$19,900$ 秒** | $20,100$ 秒 |

   - **考題陷阱提醒**：本題僅問「執行 CV 本身的時間」，故不包含 CV 結束後用全體 $N=100$ 筆重訓最終模型的 $2 \times 100 = 200$ 秒；若考試題目明確要求「包含建構最終模型（including building the final model）」，記得額外加上 $2N$ 秒！

---

## 13. 各種效能評估方法總比較（考前速查表）

📝 **整理對照（綜合 p.13–27 與 p.34）**：

| 方法 | 訓練次數 | 單次訓練資料量 | 單次驗證資料量 | 受切分影響 | 主要優點 | 主要缺點 / 適用時機 |
|---|---|---|---|---|---|---|
| **Inside test** | $1$ | $n$ | $n$（同一組） | 無 | 極快；可作真實 RR **上限**與**除錯** | 過度樂觀（1-NNC 必 100%），不可當最終效度 |
| **One-side holdout** | $1$ | $\lvert A \rvert$ | $\lvert B \rvert$ | 高 | 只需訓練 1 次 | 受切分影響大；適合訓練極慢的模型（如 DNN） |
| **Two-side holdout (2-fold)** | $2$ | $\lvert A \rvert$、 $\lvert B \rvert$ | $\lvert B \rvert$、 $\lvert A \rvert$ | 仍高 | 每筆資料皆參與訓練與驗證 1 次 | 仍受切分影響；適合訓練成本較高之模型 |
| **$M$-fold CV（常搭配 Stratified）** | $m$ | $\approx \frac{m-1}{m} n$ | $\approx \frac{n}{m}$ | 低 | 估計穩健，可在速度與可靠度間取捨 | 需建 $m$ 個模型； $m$ 視模型計算量決定（常見 5 或 10） |
| **LOOCV（ $m = n$）** | $n$ | $n - 1$ | $1$ | 無（確定性） | 資料利用最充分、估計最可靠、適合偵測 outlier | 需建 $n$ 個模型最慢；可透過共通統計量增量移除加速（KNN、NBC、QC、SVM） |
