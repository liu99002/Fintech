# Feature Selection by Python（Python 特徵選取實作）筆記

> 來源：`Feature selection by Python.pptx`（共 17 頁）＋ `Feature selection by Python.srt`（影片約 10:22）
> 講者：蔡淑芬（Shu Fen Tsai，指導教授：張智星，臺大資工 MIR Lab）｜Python 實作教學補充影片（投影片與程式截圖日期：2021/10/07）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔇 | 投影片有內容，但影片中未口頭講解 |
| 📝 | 補充的數學推導、算例驗算、考點推測或投影片細節更正，非投影片原文 |

> ⚠️ **錄影性質與年份說明**：本影片為 **2021/10/07** 由張智星教授實驗室（MIR Lab）成員蔡淑芬錄製的 Python 實作示範影片（p.6、p.7、p.10、p.11 程式執行時間戳記均為 `2021-10-07`），並非當年度張老師課堂授課錄影。影片未提及任何考試範圍，實際期中／期末考範圍仍以當學期課堂公告為準。

---

## 考試相關

1. **投影片標記**：整份 17 頁投影片（含文字與逐頁圖片檢視）**皆無**「Quiz!」或任何考試標記。（註：p.10 的橘色方框與箭頭僅用來強調 `forward=False` 是 SBS 與 SFS 程式碼的唯一參數差異，並非考點標記。）
2. **影片口頭說明**：全長 10:22 逐字稿中**未提及**考試、小考、期中／期末考或作業。
3. **📝 推測最可能考的部分**（依張智星教授出題原則：「只要是數學都是容易考的東西，如果是那些觀念題反而不容易考」）：

| 推測優先度 | 對應頁碼 | 要會什麼（作答方向） | 推測依據 |
|---|---|---|---|
| ★★★ 📝 | p.5、p.9、p.13 | 給定總特徵數 $n$、目標特徵數 $k$ 與交叉驗證折數 $C$，計算 **SFS、SBS、EFS 各自評估的特徵子集數與總模型訓練次數**（特別是 EFS 的 $2^n - 1$ 與組合數加總） | 屬離散數學與演算法複雜度計算，最符合張老師偏愛數學計算題的出題風格 |
| ★★★ 📝 | p.5、p.9、p.11、p.13 | 給定各特徵子集正確率表，**手算追蹤 SFS、SBS、EFS 的每輪迭代路徑與結果**；並說明為何貪婪法（SFS／SBS）可能得出不同結果且不保證全域最佳 | 結合演算法追蹤與最佳化概念，易出成表格計算＋簡答題 |
| ★★ 📝 | p.7、p.8、p.11、p.16 | 由 $C$ 折交叉驗證分數計算 `avg_score` 與 `std_dev`，並從正確率±標準差折線圖判斷最佳特徵子集 | 涉及平均數、母體標準差公式與實驗圖表判讀 |
| ★ 📝 | p.2、p.4、p.6、p.10、p.14 | 說出特徵選取的目的（去冗餘／不相關特徵、提升正確率、找出關鍵特徵）、Wrapper 流程，以及 `mlxtend` 中 `SequentialFeatureSelector`（`forward`、`floating`、`k_features`）與 `ExhaustiveFeatureSelector`（`min_features`、`max_features`）的參數差異 | 屬觀念與套件 API 題，出題機率低於數學計算題，但為實作與閱讀程式碼的基礎 |

---

## 1. 課程簡介與特徵選取概念（p.1–p.2）｜影片 00:00–01:01

![p.2 Feature Selection 概念與流程圖](img/fs_python/p02.png)

> 講者：「有時，我們會有多餘或不相關的特徵導致影響模型的正確性，又或者導致我們無法找到真正影響結果的重要特徵；因此我們可以透過特徵選取來找到適合的特徵，提高我們模型的正確性。」（00:13–00:33）

- **特徵選取（Feature Selection）的目的**（p.2 上半圖，`00:08–01:01`）：
  1. 剔除多餘（redundant）或不相關（irrelevant）的特徵，避免拖累模型正確率。
  2. 找出真正影響預測結果的重要特徵，提升模型解釋性與泛化表現。
  3. 將篩選後的最終特徵子集（Final Features）送回原始模型評估最終表現。
- **包裝式特徵選取流程（Wrapper Loop）**（p.2 下半圖）：
  - `All Features` → 挑選 `Subset of Features` → 丟入 `ML Algorithm` 訓練與評估 → 輸出 `Performance`。
  - 虛線迴圈代表「依模型表現回饋，反覆調整特徵子集」的搜尋過程。

📝 **補充：特徵選取三大類型定位**

| 類型 | 核心做法 | 代表方法 | 特點 |
|---|---|---|---|
| **Filter（過濾式）** | 獨立於模型之外，以統計分數直接排序篩選 | 變異數門檻、卡方檢定、ANOVA F 值、互資訊 | 速度最快，但忽略特徵間交互作用與特定模型特性 |
| **Wrapper（包裝式）** | **將機器學習模型包進搜尋迴圈**，以驗證表現挑選子集 | **SFS、SBS、EFS（本單元介紹的三種方法）** | 直接針對目標模型最佳化、準確率通常較高，但計算成本較大 |
| **Embedded（嵌入式）** | 在模型訓練過程中自動完成特徵篩選 | L1 正規化（Lasso）、決策樹／隨機森林特徵重要性 | 兼顧效率與模型配適，但受限於特定模型家族 |

---

## 2. 實作環境、資料集與初始化（p.3–p.4）｜影片 01:04–02:13

- **實驗設定（p.3，`01:04–01:45`）**：
  - **資料集**：Iris（鳶尾花資料集，共 150 筆樣本、3 個類別、每類 50 筆 📝）。
  - **4 個原始特徵**（注意 Python 為 0-based 索引 📝）：

| 索引 (`feature_idx`) | 英文特徵名稱 | 中文名稱 |
|---|---|---|
| `0` | `sepal length` | 花萼長度 |
| `1` | `sepal width` | 花萼寬度 |
| `2` | `petal length` | 花瓣長度 |
| `3` | `petal width` | 花瓣寬度 |

  - **使用套件**：`Scikit-learn`（Sklearn）與 `Machine Learning extensions`（Mlxtend）。
  - **分類器**：KNN（K-Nearest Neighbors）。
  - **三種特徵選取方法**：
    1. Sequential Forward Feature Selection（SFS，循序向前特徵選取法）
    2. Sequential Backward Feature Selection（SBS，循序向後特徵選取法）
    3. Exhaustive Feature Selection（EFS，竭盡式／窮舉式特徵選取法）
  - **評估標準（Measurement standard）**：Accuracy（正確率）。

- **初始化程式碼（p.4，`01:47–02:07`）**：

```python
from sklearn.neighbors import KNeighborsClassifier
from sklearn.datasets import load_iris

iris = load_iris()
X = iris.data
y = iris.target
knn = KNeighborsClassifier(n_neighbors=3)
```

- 講者提醒（`02:01–02:07`）：因為使用 KNN 分類器，初始化時須先設定鄰居數 `n_neighbors=3`。

---

## 3. 循序向前特徵選取法 SFS（p.5–p.8）｜影片 02:16–05:27

### 3.1 SFS 演算法原理與計算量（p.5）｜影片 02:16–03:46

![p.5 Sequential Forward Feature Selection 示意圖](img/fs_python/p05.png)

> 講者：「假設你要選三個最重要的特徵，你就會迭代三次……在第一次的迭代的時候，它一次只放一個特徵進去……找出裡面表現最好的……保留特徵二進入到第二次的迭代。」（02:23–02:45）

- **核心思想**：由空集合出發，**每次貪婪地加入 1 個**使模型分數最高的特徵，直到達到目標特徵數 $k$。
- **投影片示意圖流程（共 4 個特徵，目標選 3 個）**：
  1. **Iteration 1（1 特徵）**：分別測試 `{F1}`、`{F2}`、`{F3}`、`{F4}`（共 4 組）→ 假設 `{F2}` 最高，保留 `F2`。
  2. **Iteration 2（2 特徵）**：固定 `F2`，搭配其餘特徵測試 `{F2, F1}`、`{F2, F3}`、`{F2, F4}`（共 3 組）→ 假設 `{F2, F3}` 最高，保留 `F2, F3`。
  3. **Iteration 3（3 特徵）**：固定 `F2, F3`，測試 `{F2, F3, F1}`、`{F2, F3, F4}`（共 2 組）→ 假設 `{F2, F3, F1}` 最高，輸出為最終結果。

📝 **補充：SFS 評估子集數與總訓練次數公式**
- 設總特徵數為 $n$，目標選出 $k$ 個特徵（ $1 \le k \le n$）：
  - 第 $1$ 輪評估 $n$ 個子集、第 $2$ 輪評估 $n-1$ 個、…、第 $k$ 輪評估 $n - k + 1$ 個。
  - **總評估子集數**：
    $$N_{\text{SFS}}(n, k) = \sum_{i=0}^{k-1} (n - i) = n + (n-1) + \dots + (n - k + 1) = \frac{k(2n - k + 1)}{2}$$
  - 若取到全特徵（ $k = n$）： $N_{\text{SFS}}(n, n) = \dfrac{n(n+1)}{2} = O(n^2)$。
  - 若搭配 $C$-fold 交叉驗證（`cv=C`），每評估 1 個子集須訓練驗證 $C$ 次，故**總模型訓練次數**為 $C \times N_{\text{SFS}}(n, k)$。
  - **代入 p.5–p.6 驗算**（ $n=4, k=3, C=5$）：
    - 子集數 $= 4 + 3 + 2 = \dfrac{3(8 - 3 + 1)}{2} = 9$ 個；總訓練次數 $= 9 \times 5 = 45$ 次。

---

### 3.2 SFS 程式碼與訓練輸出（p.6）｜影片 03:52–04:32

![p.6 Sequential Forward Feature Selection 範例程式與輸出](img/fs_python/p06.png)

```python
from mlxtend.feature_selection import SequentialFeatureSelector as SFS

sfs = SFS(knn,
          k_features=3,
          forward=True,
          floating=False,
          verbose=2,
          scoring='accuracy',
          cv=5)

sfs = sfs.fit(X, y)
```

- **關鍵參數說明**：

| 參數 | 本例設定 | 意義 |
|---|---|---|
| `estimator` | `knn` | 包裝在特徵選取迴圈內的分類器／迴歸器 |
| `k_features` | `3` | 欲選取的特徵個數（📝 亦可傳入 `(min_k, max_k)` 元組或 `'best'` 自動挑最佳特徵數） |
| `forward` | `True` | `True` 為向前選取（SFS）；`False` 為向後選取（SBS） |
| `floating` | `False` | 📝 `False` 為標準 SFS／SBS（選出或剔除後不反悔）；`True` 為浮動式（SFFS／SBFS），每步完成後會額外檢查反方向微調是否能提升分數 |
| `verbose` | `2` | 控制執行日誌詳細度（`2` 會印出每輪迭代與平行工作進度） |
| `scoring` | `'accuracy'` | 模型效能評分指標 |
| `cv` | `5` | 5 折交叉驗證（5-fold Stratified CV，分類問題預設分層抽樣 📝） |

- **對照 p.6 輸出日誌**：
  - `Done 4 out of 4` → `Features: 1/3 -- score: 0.9533333333333334`
  - `Done 3 out of 3` → `Features: 2/3 -- score: 0.9533333333333334`
  - `Done 2 out of 2` → `Features: 3/3 -- score: 0.9733333333333334`
  - 每一輪執行的工作數正好為 $4, 3, 2$，與公式 $4+3+2=9$ 完全吻合。

---

### 3.3 自訂特徵名稱與 `sfs.subsets_` 結果（p.7）｜影片 04:36–05:09

![p.7 SFS 自訂特徵名稱與 subsets_ 輸出](img/fs_python/p07.png)

```python
feature_names = ('sepal length', 'sepal width', 'petal length', 'petal width')
sfs = sfs.fit(X, y, custom_feature_names=feature_names)
sfs.subsets_
```

- **`sfs.subsets_` 輸出摘要與驗算**（Iris 共 150 筆，5-fold CV 每折驗證 30 筆，故每折正確率必為 $m/30$ 📝）：

| 特徵數 $k$ | `feature_idx` | `feature_names` | 5 折 `cv_scores`（每折答對數 $/30$ 📝） | `avg_score`（總答對 $/150$ 📝） | `std_dev` ($\text{ddof}=0$ 📝) |
|---|---|---|---|---|---|
| `1` | `(2,)` | `('petal length',)` | `[0.9333, 1.0, 0.9, 0.9333, 1.0]`（28, 30, 27, 28, 30） | `0.953333`（143/150） | `0.040000` |
| `2` | `(2, 3)` | `('petal length', 'petal width')` | `[0.9667, 0.9667, 0.9, 0.9333, 1.0]`（29, 29, 27, 28, 30） | `0.953333`（143/150） | `0.033993` |
| `3` | `(0, 2, 3)` | `('sepal length', 'petal length', 'petal width')` | `[0.9667, 0.9667, 0.9667, 0.9667, 1.0]`（29, 29, 29, 29, 30） | `0.973333`（146/150） | `0.013333` |

- 📝 **細節註記**：
  1. **索引口誤提醒**：講者在 `04:49–04:52` 口述「最重要的是第二個特徵，也就是花瓣的長度」，是將 0-based 索引 `2` 直接讀成「第二個」；依 `feature_names` 順序，索引 `2` 實際上是**第 3 個特徵**（`petal length`）。
  2. **套件版本相容性**：新版 `mlxtend`（0.20+）已移除 `fit()` 中的 `custom_feature_names` 參數，改為將 `X` 轉成帶欄位名稱的 `pandas.DataFrame` 傳入即可自動保留名稱。另外不同版本 `scikit-learn` 對 KNN 同距離平手（tie-breaking）處理略有差異，在現代環境執行 `n_neighbors=3` 時單特徵分數可能與 2021 年截圖微幅不同（但最終 3 特徵最佳子集仍為 `(0, 2, 3)`、分數 `0.9733`）。

---

### 3.4 SFS 結果視覺化（p.8）｜影片 05:13–05:27

![p.8 SFS 結果繪圖程式與圖表](img/fs_python/p08.png)

- **繪圖邏輯**：
  1. 呼叫 `metric_dict = sfs.get_metric_dict()` 取得各輪的統計字典（包含 `avg_score`、`std_dev`、`std_err`、`ci_bound`、`cv_scores`、`feature_idx`、`feature_names` 📝）。
  2. 以 `plt.plot(k_feat, avg, color='blue', marker='o')` 畫出平均正確率折線。
  3. 以 `plt.fill_between(k_feat, upper, lower, alpha=0.2, color='blue', lw=1)` 畫出 `avg_score ± std_dev` 的藍色陰影區間。
  4. 以 `plt.xticks(..., rotation=90)` 將橫軸刻度換成對應特徵名稱並旋轉 90 度避免重疊。

📝 **補充：`avg_score` 與 `std_dev` 計算公式與驗算**
- 給定 $C$ 折交叉驗證正確率 $a_1, a_2, \dots, a_C$，`mlxtend` 採**母體標準差（`ddof=0`）**：
  $$\text{avg\_score} = \bar{a} = \frac{1}{C} \sum_{c=1}^{C} a_c, \qquad \text{std\_dev} = \sqrt{\frac{1}{C} \sum_{c=1}^{C} (a_c - \bar{a})^2}$$
- 以 p.7 的 $k=1$（`petal length`）為例驗算：
  - $a = \left[\frac{28}{30}, \frac{30}{30}, \frac{27}{30}, \frac{28}{30}, \frac{30}{30}\right]$， $\bar{a} = \frac{143}{150} \approx 0.953333$。
  - 離差分別為 $-\frac{3}{150}, +\frac{7}{150}, -\frac{8}{150}, -\frac{3}{150}, +\frac{7}{150}$，平方和 $= \frac{9 + 49 + 64 + 9 + 49}{150^2} = \frac{180}{22500} = 0.008$。
  - $\text{std\_dev} = \sqrt{\frac{0.008}{5}} = \sqrt{0.0016} = 0.04$，故陰影上下界為 $[0.9133,\; 0.9933]$，與 p.8 右圖完全一致。
  - 同理 $k=2$ 區間為 $[0.9193,\; 0.9873]$； $k=3$ 區間為 $[0.9600,\; 0.9867]$，不僅平均分數最高，變異也最小（最穩定）。
- 程式細節註記：p.8（以及 p.12、p.16）中的 `feature_min` 與 `feature_max` 兩行雖有計算，但未實際用於後續繪圖（原本在 `mlxtend` 範例中用於設定 `plt.xlim`）。

---

## 4. 循序向後特徵選取法 SBS（p.9–p.12）｜影片 05:30–07:50

### 4.1 SBS 演算法原理與計算量（p.9）｜影片 05:30–06:43

![p.9 Sequential Backward Feature Selection 示意圖](img/fs_python/p09.png)

> 講者：「這邊的第一次迭代會把全部的特徵都放進去算出它的正確率；再來在第二次迭代的時候，它會剔除掉其中一個……依序的一次剔掉一個去計算它的正確率，算完之後去比較它們的大小。」（05:44–06:09）

- **核心思想**：從**全部特徵集合**出發，每輪嘗試剔除 1 個特徵，保留**剩餘子集分數最高**（也就是被刪特徵最不重要）的組合，直到剩下目標特徵數 $k$。
- **投影片示意圖流程（共 4 個特徵，刪減到剩 2 個）**：
  1. **Iteration 1（4 特徵）**：評估全部特徵 `{F1, F2, F3, F4}`（1 組）。
  2. **Iteration 2（3 特徵）**：分別剔除 F1、F2、F3、F4，測試 `{2,3,4}`、`{1,3,4}`、`{1,2,4}`、`{1,2,3}`（4 組）→ 假設 `{1,3,4}` 最高，剔除 F2。
  3. **Iteration 3（2 特徵）**：從 `{1,3,4}` 分別剔除 1 個，測試 `{3,4}`、`{1,4}`、`{1,3}`（3 組）→ 假設 `{1,4}` 最高，輸出最終結果。

📝 **補充：SBS 評估子集數與總訓練次數公式**
- 設總特徵數為 $n$，目標刪減至 $k$ 個特徵（ $1 \le k \le n$）：
  - 第 1 輪先評估全特徵集合（ $1$ 組），接著依序評估大小為 $n-1, n-2, \dots, k$ 的候選子集，每輪分別需測 $n, n-1, \dots, k+1$ 組。
  - **總評估子集數（含初始全特徵集合）**：
    $$N_{\text{SBS}}(n, k) = 1 + \sum_{m=k+1}^{n} m = 1 + \frac{(n - k)(n + k + 1)}{2}$$
  - 當刪到剩 1 個特徵（ $k = 1$）： $N_{\text{SBS}}(n, 1) = 1 + (n + \dots + 2) = \dfrac{n(n+1)}{2} = O(n^2)$，與 SFS 選到全特徵的總次數相同。
  - **代入投影片驗算**：
    - **p.9 示意圖**（ $n=4 \to k=2$）： $1 + 4 + 3 = 1 + \dfrac{(4-2)(4+2+1)}{2} = 8$ 個子集。
    - **p.10–p.11 程式**（ $n=4 \to k=3, C=5$）： $1 + 4 = 5$ 個子集（`Done 4 out of 4` 加上初始全特徵評估 1 次），總訓練次數 $= 5 \times 5 = 25$ 次。

---

### 4.2 SBS 程式碼與訓練輸出（p.10）｜影片 06:47–07:08

![p.10 Sequential Backward Feature Selection 範例程式與輸出](img/fs_python/p10.png)

```python
from mlxtend.feature_selection import SequentialFeatureSelector as SFS

sbs = SFS(knn,
          k_features=3,
          forward=False,   # 與 SFS 唯一的差別：改為 False 即為 SBS
          floating=False,
          verbose=2,
          scoring='accuracy',
          cv=5)

sbs = sbs.fit(X, y)
```

- 講者重點（`06:51–07:06`）：與 SFS 匯入同一個類別 `SequentialFeatureSelector`，**唯一差別是將 `forward=True` 改成 `forward=False`**，代表從全部特徵往回刪減。
- p.10 輸出顯示：`Done 4 out of 4` → `Features: 3/3 -- score: 0.9533333333333334`（時間戳記 `2021-10-07 00:43:46`）。

---

### 4.3 `sbs.subsets_` 結果與 SFS 差異分析（p.11）｜影片 07:12–07:50

![p.11 SBS 自訂特徵名稱與 subsets_ 輸出](img/fs_python/p11.png)

```python
feature_names = ('sepal length', 'sepal width', 'petal length', 'petal width')
sbs = sbs.fit(X, y, custom_feature_names=feature_names)
sbs.subsets_
```

> 講者：「同學可以從這邊去觀察出來，它不見得跟我們的第一個方法算出來的結果是相同的……也就是說雖然它算出來是比較快的，但是它不見得一定是最後正確的答案。」（07:29–07:47）

- **p.11 `sbs.subsets_` 輸出摘要與驗算**：

| 特徵數 $k$ | `feature_idx` | `feature_names` | 5 折 `cv_scores` | `avg_score` | `std_dev` ($\text{ddof}=0$ 📝) |
|---|---|---|---|---|---|
| `4` | `(0, 1, 2, 3)` | 全部 4 個特徵 | `[0.9667, 0.9667, 0.9667, 0.9667, 1.0]` | `0.973333` | `0.013333` |
| `3` | `(0, 1, 3)` | `('sepal length', 'sepal width', 'petal width')` | `[0.9333, 0.9667, 0.9667, 0.9333, 0.9667]` | `0.953333` | `0.016330` |

📝 **重要釐清：為何 p.11 的 SBS 選出 `(0, 1, 3)`（`0.9533`），而非 p.7／p.14 的 `(0, 2, 3)`（`0.9733`）？**
- **一般觀念正確**：在 $1 < k < n - 1$ 的情況下，SFS 與 SBS 皆屬貪婪演算法（每步做完不可反悔），確實可能得到不同結果，且皆不保證找到全域最佳解（詳見第 6 節反例）。
- **但針對本例 $n=4, k=3$ 須特別留意數學邊界性質**：從 4 個特徵刪掉 1 個時，SBS 會把全部 $\binom{4}{3} = 4$ 種 3 特徵組合都測試一遍（`(1,2,3)`、`(0,2,3)`、`(0,1,3)`、`(0,1,2)`）。因此**只要使用同一個分類器**，SBS 在 $k = n - 1$ 時數學上必然會測到 `(0, 2, 3)`，不可能漏掉唯一最高分的 3 特徵子集！
- **實際原因（經 Python 驗算與截圖時間戳記確認）**：
  - 觀察截圖時間戳記：p.10–p.11 執行時間為 **`00:43:46`–`00:45:05`**，早於 p.6–p.7 的 **`00:51:11`–`00:58:36`**。
  - 經 Python 實測，以 `mlxtend` 官方範例預設的 **`KNeighborsClassifier(n_neighbors=4)`** 執行 5-fold CV 時：
    - 4 特徵 `(0,1,2,3)` 分數恰好為 `[0.9667, 0.9667, 0.9667, 0.9667, 1.0]`（`avg = 0.9733`），與 p.11 逐位一致；
    - 3 特徵子集 `(0,1,3)`、`(0,2,3)`、`(1,2,3)` 三者**平手**同為 `0.9533333333333334`，`mlxtend` 取組合順序最先出現的 `(0,1,3)`（`cv_scores = [0.9333, 0.9667, 0.9667, 0.9333, 0.9667]`，亦與 p.11 完全一致）。
  - 講者稍後改為 `n_neighbors=3`（如 p.4 所示）重跑了 SFS（p.6–p.8）與 EFS（p.14–p.16，注意 p.16 最後一點 4 特徵分數為 `0.9667` 而非 `0.9733`），但未同步重跑 SBS。若統一使用 `n_neighbors=3`，SBS 在 $k=3$ 也會選出 `(0, 2, 3)`（`0.9733`）。

---

### 4.4 SBS 結果視覺化（p.12）🔇｜影片未講解

![p.12 SBS 結果繪圖程式與圖表](img/fs_python/p12.png)

- 本頁於影片中跳過未口頭講解（講者在 p.11 講完 SFS 與 SBS 的缺失後直接進入 p.13 EFS）。
- **圖表與程式說明**：
  - 繪圖架構與 p.8 相同，僅將資料來源改為 `metric_dict = sbs.get_metric_dict()`。
  - 因為 `k_features=3`，`metric_dict` 僅包含鍵值 `3` 與 `4`，圖表呈現兩點連線：
    - 3 特徵 `('sepal length', 'sepal width', 'petal width')`： $0.9533 \pm 0.0163$（陰影帶 $[0.9370,\; 0.9697]$ 📝）
    - 4 特徵 `('sepal length', 'sepal width', 'petal length', 'petal width')`： $0.9733 \pm 0.0133$（陰影帶 $[0.9600,\; 0.9867]$ 📝）
  - 📝 細微差異：左側程式碼寫 `plt.xlabel('Number of Features')`，但右側實際貼圖的橫軸標籤顯示為 `Features`。

---

## 5. 竭盡式特徵選取法 EFS（p.13–p.17）｜影片 07:54–10:22

### 5.1 EFS 演算法原理與計算量（p.13）｜影片 07:54–08:55

![p.13 Exhaustive Feature Selection 示意圖](img/fs_python/p13.png)

> 講者：「如果你有 $n$ 個特徵，那它所需要進行的計算量，就會是 $2$ 的 $n$ 次方減 $1$，那個減 $1$ 的部分就是扣除全部都不取的部分。」（08:48–08:55）

- **核心思想**：**窮舉**所有允許的特徵子集並逐一計算分數，直接挑出全域最佳子集，保證不會錯過最佳組合。
- **4 個特徵全窮舉（p.13 示意圖，`08:09–08:38`）**：
  - 挑 1 個特徵： $\binom{4}{1} = 4$ 組（`{1}`, `{2}`, `{3}`, `{4}`）
  - 挑 2 個特徵： $\binom{4}{2} = 6$ 組（`{1,2}`, `{1,3}`, `{1,4}`, `{2,3}`, `{2,4}`, `{3,4}`）
  - 挑 3 個特徵： $\binom{4}{3} = 4$ 組（`{1,2,3}`, `{1,2,4}`, `{1,3,4}`, `{2,3,4}`）
  - 挑 4 個特徵： $\binom{4}{4} = 1$ 組（`{1,2,3,4}`）
  - **總數**： $4 + 6 + 4 + 1 = 15 = 2^4 - 1$ 組（示意圖假設 `{1, 3, 4}` 最高）。

📝 **補充：EFS 一般區間公式與指數爆炸**
- 若僅搜尋大小介於 `min_features` $= k_{\min}$ 到 `max_features` $= k_{\max}$ 的子集：
  $$N_{\text{EFS}}(n;\; k_{\min}, k_{\max}) = \sum_{r=k_{\min}}^{k_{\max}} \binom{n}{r}$$
- 當 $k_{\min} = 1,\; k_{\max} = n$ 時，由二項式定理 $\sum_{r=0}^{n} \binom{n}{r} = 2^n$ 得：
  $$N_{\text{EFS}}(n;\; 1, n) = \sum_{r=1}^{n} \binom{n}{r} = 2^n - 1 = O(2^n)$$
- **計算量隨 $n$ 指數成長**： $n=4 \Rightarrow 15$； $n=10 \Rightarrow 1{,}023$； $n=20 \Rightarrow 1{,}048{,}575$。當特徵維度高時，EFS 計算量過於龐大而不可行。

---

### 5.2 EFS 程式碼與自訂特徵名稱（p.14–p.15）｜影片 09:00–09:53

![p.14 Exhaustive Feature Selection 範例程式與輸出](img/fs_python/p14.png)

- **p.14 EFS 範例程式碼與輸出（`09:00–09:45`）**：

```python
from mlxtend.feature_selection import ExhaustiveFeatureSelector as EFS

efs = EFS(knn,
          min_features=1,
          max_features=4,
          scoring='accuracy',
          print_progress=True,
          cv=5)

efs = efs.fit(X, y)

print('Best accuracy score: %.2f' % efs.best_score_)
print('Best subset (indices):', efs.best_idx_)
print('Best subset (corresponding names):', efs.best_feature_names_)
```

- **輸出結果**：
  - `Features: 15/15`（共評估全部 15 組子集，搭配 5-fold CV 共訓練 $15 \times 5 = 75$ 次 📝）
  - `Best accuracy score: 0.97`（精確值 `0.973333...`）
  - `Best subset (indices): (0, 2, 3)`
  - `Best subset (corresponding names): ('0', '2', '3')`
- **講者提醒（`09:26–09:34`）**：若要窮舉所有可能組合，須設定 `min_features=1`、`max_features=4`（總特徵數）；若 `max_features` 小於 4，就不會把全部可能性都算出來。

- **p.15 自訂特徵名稱（`09:50–09:53`）**：

```python
feature_names = ('sepal length', 'sepal width', 'petal length', 'petal width')
efs = efs.fit(X, y, custom_feature_names=feature_names)
print('Best subset (corresponding names):', efs.best_feature_names_)
```

- **輸出結果**：`Best subset (corresponding names): ('sepal length', 'petal length', 'petal width')`。
- 📝 註：講者在 `09:50` 口述「一樣可以利用 subset 的部分」，實際程式碼並非呼叫 `subsets_`，而是傳入 `custom_feature_names` 後列印 `efs.best_feature_names_`（註：`efs.subsets_` 同樣存在，可查看全部 15 組子集的細部 CV 分數）。

---

### 5.3 EFS 結果視覺化與結尾（p.16–p.17）｜影片 09:59–10:22

![p.16 EFS 結果繪圖程式與圖表](img/fs_python/p16.png)

- **圖表解讀（`09:59–10:17`）**：
  - 橫軸依序繪出全部 15 個特徵子集（由左至右依特徵數 1 → 2 → 3 → 4 排列），縱軸為 `Accuracy +/- Standard Deviation`。
  - 單獨使用 `sepal length`（約 `0.66`）或 `sepal width`（約 `0.59`）或兩者組合（約 `0.73`）正確率偏低；一旦納入 `petal length` 或 `petal width`，正確率立刻躍升至 `0.94` 以上。
  - 全域最高點出現在第 13 個子集 `('sepal length', 'petal length', 'petal width')`（`0.9733`），高於全部 4 個特徵一起使用（第 15 點，約 `0.9667`），呼應 p.2「剔除不合適特徵反而能提升模型正確率」的核心動機。
- 📝 **投影片程式碼勘誤（就地更正）**：
  1. **變數名稱錯誤**：p.16 第 3 行寫成 `metric_dict = efs1.get_metric_dict()`，但 p.14–p.15 定義的物件名稱為 `efs`（直接執行會出現 `NameError: name 'efs1' is not defined`），應修正為 `efs.get_metric_dict()`（係沿用 `mlxtend` 官方文件變數名 `efs1` 所致）。
  2. **橫軸語意說明**：與 SFS／SBS 以「特徵個數」為字典鍵值不同，`efs.get_metric_dict()` 的鍵值為子集序號 `0, 1, ..., 14`；橫軸每個刻度對應一個具體特徵子集（如右側圖表所顯示的 `Features`，而非程式碼中寫的 `'Number of Features'`）。
- **p.17 結尾（`10:20–10:22`）**：「我的報告到這邊，謝謝大家。」

---

## 6. 📝 考前重點彙整：三種方法比較與驗算例題

### 6.1 SFS vs. SBS vs. EFS 總比較表

| 比較項目 | SFS（循序向前） | SBS（循序向後） | EFS（竭盡式／窮舉式） |
|---|---|---|---|
| **搜尋策略** | 由空集合出發，每輪貪婪加入 1 個特徵 | 由全特徵出發，每輪貪婪剔除 1 個特徵 | 枚舉指定範圍內的所有特徵子集 |
| **Mlxtend 類別與關鍵參數** | `SequentialFeatureSelector(..., k_features=k, forward=True, floating=False)` | `SequentialFeatureSelector(..., k_features=k, forward=False, floating=False)` | `ExhaustiveFeatureSelector(..., min_features=k_min, max_features=k_max)` |
| **子集評估次數** | $\dfrac{k(2n - k + 1)}{2}$ | $1 + \dfrac{(n - k)(n + k + 1)}{2}$ | $\displaystyle\sum_{r=k_{\min}}^{k_{\max}} \binom{n}{r}$（全窮舉為 $2^n - 1$） |
| **最壞複雜度** | $O(n^2)$ | $O(n^2)$ | $O(2^n)$ |
| **保證全域最佳？** | 否（僅 $k=1$ 時等同窮舉單特徵） | 否（僅 $k=n-1$ 時等同窮舉 $n-1$ 特徵） | **是**（在 $[k_{\min}, k_{\max}]$ 範圍內保證最佳） |
| **實務適用情境** | 特徵數 $n$ 大、目標 $k \ll n$ 時最省時 | 特徵數 $n$ 中大、僅需剔除少數冗餘特徵（ $k$ 接近 $n$） | 特徵數 $n$ 很少（例如 $n \le 15$）且需要保證最佳解 |

---

### 6.2 📝 驗算例題 1：評估次數與總訓練次數計算

> **題目**：某資料集共有 $n = 10$ 個特徵，搭配 5-fold CV（ $C = 5$）。
> (a) 若目標選取 $k = 3$ 個特徵，比較 SFS、SBS、與全窮舉 EFS（`min_features=1, max_features=10`）各需評估幾個子集與訓練幾次模型？
> (b) 若目標改為 $k = 7$ 個特徵，SFS 與 SBS 哪一個評估次數較少？

**解答（經 Python 驗算）**：
- **(a) $n = 10,\; k = 3,\; C = 5$**：
  - **SFS**： $N_{\text{SFS}}(10, 3) = 10 + 9 + 8 = \dfrac{3(20 - 3 + 1)}{2} = \mathbf{27}$ 個子集 $\Rightarrow$ 訓練 $27 \times 5 = \mathbf{135}$ 次。
  - **SBS**： $N_{\text{SBS}}(10, 3) = 1 + (10 + 9 + 8 + 7 + 6 + 5 + 4) = 1 + \dfrac{7 \times 14}{2} = \mathbf{50}$ 個子集 $\Rightarrow$ 訓練 $50 \times 5 = \mathbf{250}$ 次。
  - **EFS（全窮舉）**： $N_{\text{EFS}}(10; 1, 10) = 2^{10} - 1 = \mathbf{1{,}023}$ 個子集 $\Rightarrow$ 訓練 $1{,}023 \times 5 = \mathbf{5{,}115}$ 次。（若僅限定 `min_features=3, max_features=3`，則為 $\binom{10}{3} = 120$ 個子集、訓練 $600$ 次。）
- **(b) $n = 10,\; k = 7$**：
  - **SFS**： $N_{\text{SFS}}(10, 7) = \dfrac{7(20 - 7 + 1)}{2} = \mathbf{49}$ 個子集。
  - **SBS**： $N_{\text{SBS}}(10, 7) = 1 + (10 + 9 + 8) = 1 + \dfrac{3 \times 18}{2} = \mathbf{28}$ 個子集。
  - **結論**：當 $k$ 較小（ $k=3$）時 **SFS 較快**；當 $k$ 接近 $n$（ $k=7$）時 **SBS 較快**。

---

### 6.3 📝 驗算例題 2：為何 SFS 與 SBS 可能都錯過全域最佳解？（ $n=4, k=2$ 反例）

> **題目**：設 4 個特徵 $F_1, F_2, F_3, F_4$ 的所有 15 個子集交叉驗證正確率如下表，目標選出 $k = 2$ 個特徵。請分別追蹤 SFS、SBS、EFS 的選擇過程，並說明貪婪法的限制。

| 子集大小 | 各特徵子集與正確率 |
|---|---|
| 1 特徵 | $\{1\}: \mathbf{0.75}$, $\{2\}: 0.60$, $\{3\}: 0.65$, $\{4\}: 0.55$ |
| 2 特徵 | $\{1,2\}: 0.80$, $\{1,3\}: 0.78$, $\{1,4\}: 0.76$, $\{2,3\}: \mathbf{0.95}$, $\{2,4\}: 0.70$, $\{3,4\}: 0.72$ |
| 3 特徵 | $\{1,2,3\}: 0.86$, $\{1,2,4\}: \mathbf{0.90}$, $\{1,3,4\}: 0.82$, $\{2,3,4\}: 0.85$ |
| 4 特徵 | $\{1,2,3,4\}: 0.84$ |

**解答（經 Python 驗算）**：
1. **SFS（ $k=2$）**：
   - 第 1 輪：單特徵最高為 $\{1\}$（ $0.75$）→ 鎖定 $F_1$。
   - 第 2 輪：從 $\{1,2\}(0.80)$、 $\{1,3\}(0.78)$、 $\{1,4\}(0.76)$ 挑最高 → 選出 **$\{1,2\}$（ $0.80$）**。
   - 原因：第 1 輪鎖定 $F_1$ 後無法反悔，永遠不會探索不含 $F_1$ 的 $\{2,3\}$。
2. **SBS（ $k=2$）**：
   - 第 1 輪：全特徵 $\{1,2,3,4\}$（ $0.84$）。
   - 第 2 輪：刪 1 特徵後 $\{1,2,4\}(0.90)$ 最高 → **剔除 $F_3$**。
   - 第 3 輪：從 $\{1,2,4\}$ 刪 1 特徵，比較 $\{1,2\}(0.80)$、 $\{1,4\}(0.76)$、 $\{2,4\}(0.70)$ → 選出 **$\{1,2\}$（ $0.80$）**。
   - 原因：第 2 輪剔除 $F_3$ 後無法加回，永遠無法組成 $\{2,3\}$。
3. **EFS（`min_features=2, max_features=2` 或全窮舉 `1..4`）**：
   - 檢查所有組合，直接找到全域最佳解 **$\{2,3\}$（ $0.95$）**。
4. **作答總結**：SFS 與 SBS 在每一步只看當下局部最佳（greedy）且不回溯（當 `floating=False`），一旦忽略特徵間的**互補交互作用**（例如 $F_2$ 與 $F_3$ 單獨都不強，但搭配起來最強），就可能陷入局部最佳而錯過 EFS 才能保證找到的全域最佳解。
