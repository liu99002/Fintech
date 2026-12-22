# 機器學習使用 Python — 基本範例說明（機器學習實例說明）筆記

> 來源：`機器學習使用Python-基本範例說明.pptx`（共 24 頁）＋ `機器學習使用Python-基本範例說明.srt`（影片約 19:44）
> 講者：蔡淑芬（Tsai Shu Fen，台大資工系 MIR Lab 張智星教授研究團隊）｜Python 機器學習實作範例教學（往年錄影，投影片日期 `2021/4/20`）

## 標註說明

| 標記 | 意義 |
|---|---|
| 📝 | 補充的公式推導、驗算算例、套件更新說明或投影片／口頭錯誤更正，不是投影片原文 |

> ⚠️ **錄影性質與考試提醒**：本投影片封面日期為 **`2021/4/20`**，屬於往年錄製的 Python 實作範例補充影片（示範以 scikit-learn 實作 Iris 分類完整流程，並補充中文 BERT 文本分類）。影片中講者提到「老師在課堂上有教到了 KNN」（09:13）、「老師在上課講的是直的是真實資料，橫的是預測資料」（11:05）、「老師在課堂上有講到……ROC 的繪製」（15:02）與「上一週……講師告訴我們……BERT」（16:17），皆為當年課程進度的對應；當學期實際考試範圍仍以張智星教授課堂公告為準。

---

## 考試相關

1. **投影片考試標記**：全份 24 頁投影片皆**無**任何 `Quiz!` 標籤（已檢查文字抽取與全部 24 頁縮圖，皆無文字型或圖片型考試標記）。
2. **影片中提及考試與作業情形**：全片沒有宣告必考題，也沒有指派作業；僅在講解 p.17 混淆矩陣時，特別提醒**段考作答時務必標清楚行列方向**：
   > 講者：「但是我們所以會建議同學，如果你在段考的時候有遇到要寫這個混淆矩陣的話，建議你一定要把你的資料，是真實資料還是預測資料的行跟列寫清楚，才不會影響到你的作答答案。」（11:20–11:35）
3. **📝 推測最可能考的重點**：依張智星教授「只要是數學都是容易考的東西，如果是那些觀念題反而不容易考」的出題原則，本單元屬實作教學，但有數個與正課緊密銜接的**數學計算與作答陷阱**最值得考前掌握：

| 推測重點（📝） | 對應投影片 | 要會什麼（可直接作答） | 關鍵提醒 |
|---|---|---|---|
| **混淆矩陣與 Precision / Recall / F1 / Accuracy 計算** | p.16–p.17 | 給定多類別或二元混淆矩陣，計算各類 Precision、Recall、 $F_1$、整體 Accuracy、macro avg 與 weighted avg | 張老師慣例（**直行＝真實、橫列＝預測**）與 Python `sklearn`（**橫列＝真實、直行＝預測**）相反；作答必標示行列名稱！此外 p.17 投影片框錯欄且講者口頭將 Precision/Recall 說反，務必以正確定義為準 |
| **K-fold 交叉驗證與 LOO 概念** | p.16, p.18, p.19 | 說明 $k$-fold CV 步驟（切 $k$ 份、輪流取 1 份驗證、其餘 $k-1$ 份訓練，取 $k$ 次平均）及 LOO（ $k=N$）的差異與計算 | 搭配 p.19 理解調整超參數 $K$ 時「 $K$ 太大或太小都不一定較準」 |
| **ROC 曲線與 AUC** | p.20 | 說明 ROC 軸（橫軸 FPR、縱軸 TPR）、原生適用二元分類，並由折點計算幾何 AUC | 了解 `iris.data[50:, :]` 只取後兩類的原因 |
| **類別編碼選擇** | p.8–p.9 | 區分有序離散值（Label Encoding）與無序離散值（One-Hot Encoding）及不當使用 Label Encoding 的問題 | 無序類別（如國家）用 Label Encoding 會誤引入 $0 < 1 < 2$ 的假大小關係 |
| **餘弦相似度計算** | p.23 | 寫出 $\cos\theta = \frac{\mathbf{v}_1 \cdot \mathbf{v}_2}{\lVert \mathbf{v}_1 \rVert \lVert \mathbf{v}_2 \rVert}$ 並判斷兩向量相似度與分類結果 | `scipy.spatial.distance.cosine` 回傳的是餘弦**距離** $1 - \cos\theta$，非相似度 |

---

## 1. 機器學習定義、七大步驟與 scikit-learn 簡介（p.1–p.3）｜影片 00:00–00:54

> 講者：「機器學習呢就是透過給已知的資料，給機器經由訓練學習之後，可以預測未知的資料。」（00:10–00:17）

### 1.1 機器學習七大步驟（p.2）

| 步驟 | 名稱 | 本投影片對應章節 |
|---|---|---|
| 第一步 | 收集資料 | p.4–p.5（公開資料集、載入 Iris） |
| 第二步 | 準備資料 | p.6–p.11（DataFrame、離群值／缺失值檢查、類別編碼、視覺化） |
| 第三步 | 選擇模型 | p.12（scikit-learn 演算法選擇地圖） |
| 第四步 | 訓練機器 | p.13–p.15（切分訓練／測試集、套用分類器 `fit` 與 `predict`） |
| 第五步 | 評估分析 | p.16–p.18, p.20（混淆矩陣、分類報告、交叉驗證、ROC/AUC） |
| 第六步 | 調整參數 | p.19（迴圈調整 KNN 的 $K$ 值並以 10-fold CV 比較） |
| 第七步 | 預測推論 | 投影片無獨立章節頁，實作已融入 p.14–p.15（`knn.predict`）與 p.23（BERT `predict_labels`） |

### 1.2 為何使用 scikit-learn（p.2–p.3）

- 若每個步驟皆自行手刻程式，會有兩大問題（00:27–00:40）：
  1. 除錯（debug）耗時過長，失去時效性。
  2. 中間程式寫錯會直接影響結果正確性。
- **scikit-learn**（簡稱 `sklearn`）：基於 Python 的開源機器學習套件，建構於 **NumPy**、**SciPy** 與 **Matplotlib** 等數值與繪圖套件之上，涵蓋絕大多數主流機器學習演算法（官網：`http://scikit-learn.org/stable/index.html`）。

---

## 2. 第一步：收集資料與 Iris 資料集（p.4–p.5）｜影片 00:54–03:16

![p.5 Iris dataset 介紹與載入程式碼](img/ml_basic/p05.png)

### 2.1 資料來源（p.4｜00:54–01:47）

- 實務研究可自行採集資料（講者以自己參與的台大醫院巴金森氏症研究為例：錄製病患與健檢長者的影像，進行語音與臉部分析，00:59–01:13）。
- 若無法實地採集，可運用四大公開資料集資源：
  1. **UCI Machine Learning Repository**（加州大學 Irvine 分校機器學習資料集；影片錄影當時列出 585 個資料集，01:34）
  2. **Kaggle 網站**
  3. **KDnuggets** 整理的資料集資源
  4. **scikit-learn 內建 dataset**（`sklearn.datasets`）

### 2.2 鳶尾花資料集（Iris Dataset）（p.5｜01:47–03:16）

- 經典生物資訊資料集，共 **150 筆**資料（3 個品種各 50 筆），包含 **4 個數值特徵**（單位皆為公分 cm）與 **1 個類別標籤**：
  1. **花萼長度**（Sepal Length，索引 `0`）
  2. **花萼寬度**（Sepal Width，索引 `1`）
  3. **花瓣長度**（Petal Length，索引 `2`）
  4. **花瓣寬度**（Petal Width，索引 `3`）
  5. **類別**（Class）：分為三種——`0`: **Setosa**（山鳶尾）、`1`: **Versicolor**（變色鳶尾）、`2`: **Virginica**（維吉尼亞鳶尾）。

```python
from sklearn import datasets
import pandas as pd

iris_datas = datasets.load_iris()

print(iris_datas.data)    # 特徵矩陣，shape = (150, 4)
print(iris_datas.target)  # 類別標籤陣列，shape = (150,)，值為 0, 1, 2
```

- 註：影片 02:28–02:49 與 02:52–03:16 講者重覆講述了一次 `load_iris()` 載入流程，內容一致。

---

## 3. 第二步：準備資料與資料檢視（p.6–p.7）｜影片 03:16–04:45

### 3.1 建立 Pandas DataFrame（p.6）｜影片 03:16–03:33

![p.6 第二步：準備資料 DataFrame 整理](img/ml_basic/p06.png)

直接印出 `iris_datas.data` 僅為 NumPy 陣列，不易閱讀；實務上會轉為 Pandas `DataFrame` 並搭配 `.shape`（檢視筆數與欄數）與 `.head()`（預設印出前 5 筆）：

```python
iris = pd.DataFrame(
    iris_datas.data,
    columns=['SepalLength', 'SepalWidth', 'PetalLength', 'PetalWidth']
)
iris.shape   # (150, 4)
iris.head()
```

📝 **補充（投影片拼字提醒）**：p.6 截圖程式碼將花萼 `Sepal` 誤拼為 `'SpealLength'`、`'Spealwidth'`（且後續 p.7、p.10、p.11 皆沿用該拼法）；正確英文拼字應為 `SepalLength`、`SepalWidth`（與 p.5 文字一致）。

---

### 3.2 異常值與缺失值檢查（p.7）｜影片 03:33–04:45

![p.7 觀察是否有異常資料：盒狀圖與 describe](img/ml_basic/p07.png)

#### （1）盒狀圖（Boxplot）觀察異常值（Outlier）

```python
import matplotlib.pyplot as plt
import seaborn as sns

plt.title("boxplot practice")
df = iris.values
data = df[:, :]

sns.boxplot(data=data)  # 繪製盒狀圖，x 軸 0~3 依序對應四個特徵
plt.show()
```

- 講者指出 x 軸 `1`（花萼寬度）處出現明顯的 **outlier**（離群值），實務上可評估是否刪除離群值後再進行分類（03:41–03:48）。

#### （2）敘述統計表 `iris.describe()` 檢查缺失值

| 統計量 | SepalLength | SepalWidth | PetalLength | PetalWidth |
|---|---:|---:|---:|---:|
| `count` | 150.000000 | 150.000000 | 150.000000 | 150.000000 |
| `mean` | 5.843333 | 3.057333 | 3.758000 | 1.199333 |
| `std` | 0.828066 | 0.435866 | 1.765298 | 0.762238 |
| `min` | 4.300000 | 2.000000 | 1.000000 | 0.100000 |
| `25%`（ $Q_1$） | 5.100000 | 2.800000 | 1.600000 | 0.300000 |
| `50%`（中位數） | 5.800000 | 3.000000 | 4.350000 | 1.300000 |
| `75%`（ $Q_3$） | 6.400000 | 3.300000 | 5.100000 | 1.800000 |
| `max` | 7.900000 | 4.400000 | 6.900000 | 2.500000 |

- 首先檢查 **`count`**（總筆數）：四欄皆為 `150` 代表資料齊全；若某欄僅 `148` 筆，即代表遺失 2 筆（04:00–04:20）。
- **缺失值（Missing Value）的兩種處理方式**（04:23–04:40）：
  1. **填補法**：以該欄位的**平均數**（數值型）或**眾數**（類別型，逐字稿誤辨為「重數」）填補缺失值。
  2. **刪除法**：直接刪除包含缺失值的完整該筆資料。

📝 **補充（Tukey 盒狀圖離群值判準與驗算）**：
盒狀圖預設以四分位距 $\text{IQR} = Q_3 - Q_1$ 定義正常範圍 $[Q_1 - 1.5\,\text{IQR},\; Q_3 + 1.5\,\text{IQR}]$，超出範圍即標記為菱形離群點。以 p.7 表格的 `SepalWidth`（欄 `1`）驗算：
- $Q_1 = 2.80$、 $Q_3 = 3.30$ $\implies$ $\text{IQR} = 3.30 - 2.80 = 0.50$
- 下界 $= 2.80 - 1.5 \times 0.50 = 2.05$；上界 $= 3.30 + 1.5 \times 0.50 = 4.05$
- 經 Python 檢查 Iris 全部 150 筆，共有 **4 個離群值**：下方 `2.0`（1 筆，圖中橘箱下方菱形點），以及上方 `4.1, 4.2, 4.4`（3 筆，即投影片橘框圈出處）。另 `iris.describe()` 所有數值皆已用 Python 驗算與投影片小數點後六位完全吻合。

---

## 4. 類別文字編碼：Label Encoding 與 One-Hot Encoding（p.8–p.9）｜影片 04:45–06:00

機器學習模型無法直接讀取文字（如國家名稱），必須將類別文字轉換為數值。

### 4.1 Label Encoding（p.8）｜影片 04:45–05:30

![p.8 文字類別改為數字：LabelEncoder](img/ml_basic/p08.png)

```python
import numpy as np
import pandas as pd
from sklearn.preprocessing import LabelEncoder

country = ['Japan', 'Australia', 'Ireland', 'Australia', 'Ireland', 'Japan']
age = [25, 30, 45, 35, 22, 36]
salary = [20000, 32000, 59000, 60000, 43000, 52000]
dic = {'Country': country, 'Age': age, 'Salary': salary}
data = pd.DataFrame(dic)

labelencoder = LabelEncoder()
data_le = pd.DataFrame(dic)
data_le['Country'] = labelencoder.fit_transform(data_le['Country'])
```

- `LabelEncoder` 會依英文字母排序自動賦予整數：`Australia → 0`、`Ireland → 1`、`Japan → 2`。
- **缺點**（05:14–05:30）：年齡 22 歲與 45 歲確實存在大小順序，但國家本身**沒有大小順序**；用 Label Encoding 轉成 `0, 1, 2` 會讓模型誤以為 `Japan (2) > Ireland (1) > Australia (0)`，甚至以為 `Australia + Japan` 的平均等於 `Ireland`。

---

### 4.2 One-Hot Encoding / Dummies（p.9）｜影片 05:30–06:00

![p.9 Label Encoding vs. One-Hot Encoding](img/ml_basic/p09.png)

#### 編碼選擇原則（p.9）

| 原始資料性質 | 適用編碼方式 | 範例 |
|---|---|---|
| **有序離散值**（Ordinal） | **Label Encoding** | 衣服尺寸（S/M/L）、學歷等級、評分等級 |
| **無序離散值**（Nominal） | **One-Hot Encoding（Dummies）** | 國家名稱、血型、顏色、商品類別 |

```python
data_dum = pd.get_dummies(data)
pd.DataFrame(data_dum)
```

- One-Hot Encoding 會將每個類別展開為獨立的二元欄位：屬於該類別填 `1`，其餘填 `0`，藉此消除不存在的數值大小關係。

📝 **補充（p.9 截圖差異與實務提醒）**：
1. p.8 程式碼中建立的國家為 `Japan`，但 p.9 的結果截圖欄位卻顯示 **`Country_Taiwan`**（應為沿用另一份範例截圖所致；講者 05:45 口頭仍依 p.8 說「日本的地方才有 1」，並於 05:52 將 Australia 誤讀為 Austria）。若對 p.8 的 `data` 實際執行 `pd.get_dummies(data)`，會得到 `Country_Australia`、`Country_Ireland`、`Country_Japan` 三欄（新版 Pandas 預設回傳布林值 `True`/`False`，可加 `dtype=int` 轉為 `0`/`1`）。
2. 若後續搭配**線性迴歸或羅吉斯迴歸**，為避免完全共線性（虛擬變數陷阱，dummy variable trap），實務上常加上 `drop_first=True` 少留一欄。

---

## 5. 資料視覺化：直方圖與散佈圖（p.10–p.11）｜影片 06:00–06:36

### 5.1 直方圖（p.10）｜影片 06:00–06:09

![p.10 透過直方圖視覺化特徵分布](img/ml_basic/p10.png)

```python
iris.hist()
```

- 一行指令即可繪出 DataFrame 所有數值特徵的直方圖，快速觀察分布型態：
  - `PetalLength`、`PetalWidth` 呈明顯雙峰／分群（左側低值區對應 Setosa），代表區辨力高。
  - `SepalWidth` 近似鐘形單峰分布，不同品種數值重疊度高。

---

### 5.2 散佈圖（p.11）｜影片 06:09–06:36

![p.11 散佈圖程式碼與花萼／花瓣特徵分布](img/ml_basic/p11.png)

> 講者：「在這裡花瓣的部分好像看起來也很容易分類，但是如果你用花萼的長度跟花萼的寬度的話，這裡就會有一些比較接近、比較密集的資料比較難處理。」（06:17–06:28）

講者說的**分類難易結論是正確的**：
- **花瓣（Petal Length vs. Petal Width）**三品種分群清楚，特別是 Setosa 與另兩類完全分離，Versicolor 與 Virginica 也幾乎線性可分。
- **花萼（Sepal Length vs. Sepal Width）**只有 Setosa 可明顯分開，Versicolor 與 Virginica 彼此大量交錯重疊，較難僅憑花萼分類。

📝 **補充（重要更正：p.11 程式碼 bug 導致兩張散佈圖的標題與軸標籤完全對調！）**：
檢視 p.11 左側程式碼的迴圈條件：
```python
for each in [0, 2]:
    ...
    plt.title('SpealLength and SpealWidth') if each else plt.title('PetalLength and PetalWidth')
    plt.xlabel('SpealLength(cm)') if each else plt.xlabel('PetalLength(cm)')
    plt.ylabel('SpealWidth(cm)') if each else plt.ylabel('PetalWidth(cm)')
```
在 Iris 資料集中，欄 `0, 1` 是 **Sepal**（範圍 4.3–7.9 cm、2.0–4.4 cm），欄 `2, 3` 是 **Petal**（範圍 1.0–6.9 cm、0.1–2.5 cm）。但 Python 中 `0` 為 `False`、`2` 為 `True`，造成：
- **`each = 0`**（實際畫的是 **Sepal**，即**下圖** x 軸 4.3–7.9、y 軸 2.0–4.4）走了 `else`，被錯標成 `PetalLength and PetalWidth`！
- **`each = 2`**（實際畫的是 **Petal**，即**上圖** x 軸 1.0–6.9、y 軸 0.1–2.5）走了 `if`，被錯標成 `SpealLength and SpealWidth`！
- 另外 `p_list`、`c_list` 放在迴圈外未清空，導致第二次繪圖（上圖）的圖例重複出現兩組 Setosa/Versicolor/Virginica。
- **正確寫法**：條件應改為 `if each == 0` 標 `SepalLength / SepalWidth`，`else` 標 `PetalLength / PetalWidth`，並將 `p_list = []`、`c_list = []` 移入 `for each in [0, 2]:` 內部。切勿被投影片寫反的圖標題誤導！

---

## 6. 第三步：選擇模型（p.12）｜影片 06:36–08:04

![p.12 scikit-learn algorithm cheat-sheet 演算法選擇地圖](img/ml_basic/p12.png)

不知道該選哪種模型時，可依 scikit-learn 官方的 **algorithm cheat-sheet** 循路徑判斷：

1. **樣本數是否 $> 50$？**
   - 否 $\rightarrow$ `get more data`（先收集更多資料，06:52–06:54）。
2. **要預測類別（category）還是連續數值（quantity）？**
   - **預測類別 ＋ 有標籤（labeled data）** $\rightarrow$ **分類（Classification，監督式學習）**：
     - $< 100\text{K}$ 樣本：先試 `Linear SVC` $\rightarrow$ 若為文字資料用 `Naive Bayes`，否則試 `KNeighborsClassifier`，若表現不佳再試 `SVC` 或 `Ensemble Classifiers`（如隨機森林）。
     - $\ge 100\text{K}$ 樣本：`SGD Classifier` 或 `kernel approximation`。
   - **預測類別 ＋ 無標籤（unlabeled data）** $\rightarrow$ **分群（Clustering，非監督式學習）**：
     - 已知群數： $< 10\text{K}$ 用 `KMeans`（不佳再試 `Spectral Clustering`、`GMM`）； $\ge 10\text{K}$ 用 `MiniBatch KMeans`。
     - 未知群數： $< 10\text{K}$ 用 `MeanShift`、`VBGMM`。
   - **預測連續數值** $\rightarrow$ **迴歸（Regression）**：
     - $< 100\text{K}$ 且僅少數特徵重要：`Lasso`、`ElasticNet`；否則用 `RidgeRegression`、`SVR(kernel='linear')`，不佳改試 `SVR(kernel='rbf')`、`EnsembleRegressors`。
     - $\ge 100\text{K}$：`SGD Regressor`。
   - **非預測類別／數值，僅觀察結構** $\rightarrow$ **降維（Dimensionality Reduction）**：`Randomized PCA`、`Isomap`、`Spectral Embedding`、`LLE` 等。

- **有標籤 vs. 無標籤直覺舉例（07:19–07:58）**：
  - 輸入 1000 張照片，每張都告訴機器「是貓／不是貓」 $\rightarrow$ **有標籤，做分類（Classification）**。
  - 1000 張照片直接輸入、不給答案 $\rightarrow$ **無標籤，做分群（Clustering）**，機器僅能將特徵相近的樣本聚在一起。

---

## 7. 第四步：訓練機器與常見分類模型（p.13–p.15）｜影片 08:04–10:31

### 7.1 切分訓練集與測試集（p.13）｜影片 08:04–09:05

![p.13 第四步：訓練機器 train_test_split](img/ml_basic/p13.png)

```python
iris_X = iris_datas.data
iris_y = iris_datas.target

from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(iris_X, iris_y, test_size=0.2)
print(y_test)
```

- **切分比例**：Iris 共 150 筆，`test_size=0.2` 代表取 20% 作為測試資料：
  - **訓練資料（`X_train`, `y_train`）**： $150 \times 0.8 = \mathbf{120}$ 筆
  - **測試資料（`X_test`, `y_test`）**： $150 \times 0.2 = \mathbf{30}$ 筆
- **生活比喻（08:33–09:02）**：老師想測學生有沒有真的學會，不會把 10 題全教完才拿原題考，而是先藏起 2 題（測試集），用前 8 題教導練習（訓練集），最後拿沒見過的 2 題測驗泛化能力。

📝 **補充**：
1. 影片 08:25 講者口誤稱「把 20 筆資料先藏起來」，實際應為 **20% 即 30 筆**（投影片文字「測試資料共 30 筆」正確）。
2. `train_test_split` 預設每次會隨機打亂切分，若需重現相同結果應加上 `random_state=42`；若希望訓練／測試集維持與原資料相同的類別比例，可加 `stratify=iris_y`。

---

### 7.2 常見分類模型與 scikit-learn 統一介面（p.14）｜影片 09:05–10:03

![p.14 常見分類模型與 KNN 範例](img/ml_basic/p14.png)

#### 五種常見分類器 API（p.14）

| 模型（中文） | scikit-learn 匯入語法 |
|---|---|
| 決策樹（Decision Tree） | `from sklearn.tree import DecisionTreeClassifier` |
| 隨機森林（Random Forest） | `from sklearn.ensemble import RandomForestClassifier` |
| 支援向量機（SVM） | `from sklearn.svm import SVC` |
| $K$ 近鄰演算法（KNN） | `from sklearn.neighbors import KNeighborsClassifier` |
| 羅吉斯迴歸（Logistic Regression） | `from sklearn.linear_model import LogisticRegression` |

#### 標準訓練與預測四步驟（以 KNN 為例）

```python
from sklearn.neighbors import KNeighborsClassifier

knn = KNeighborsClassifier()        # 1. 建立模型實例（預設 n_neighbors=5）
knn.fit(X_train, y_train)           # 2. 以訓練集擬合模型
predictions = knn.predict(X_test)   # 3. 對測試集進行預測
predictions                         # 4. 查看預測標籤陣列
```

- **更換模型極為方便**（09:39–09:59）：scikit-learn 所有監督式分類器皆共用 `.fit(X_train, y_train)`、`.predict(X_test)`、`.score(X_test, y_test)` 介面，改用決策樹只需將匯入與建構子替換成 `DecisionTreeClassifier()` 即可。

📝 **補充（特徵標準化提醒）**：本範例中 Iris 四個特徵單位皆為公分、尺度相近，因此未做標準化。但在一般資料集（例如特徵 A 範圍 $0\text{–}1$、特徵 B 範圍 $0\text{–}100000$）使用距離導向模型（KNN、SVC）時，應先做 **Z-score 標準化** $z = \frac{x - \mu}{\sigma}$：
```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
X_train_std = scaler.fit_transform(X_train)  # 只在訓練集 fit 計算均值與標準差
X_test_std = scaler.transform(X_test)        # 測試集沿用訓練集的均值與標準差，避免資料洩漏
```

---

### 7.3 比較測試及預測結果（p.15）｜影片 10:03–10:31

![p.15 比較測試集真實標籤與預測結果](img/ml_basic/p15.png)

```python
# 測試集真實結果（30 筆）
y_test      = [1, 0, 1, 0, 1, 0, 2, 2, 1, 2, 2, 1, 2, 0, 0, 2, 0, 0, 0, 0, 1, 1, 1, 2, 0, 0, 2, 2, 0, 2]
# KNN 預測結果（30 筆）
predictions = [1, 0, 1, 0, 1, 0, 2, 2, 1, 2, 2, 1, 2, 0, 0, 2, 0, 0, 0, 0, 2, 1, 1, 2, 0, 0, 2, 2, 0, 2]
```

📝 **補充（Python 逐筆驗算）**：
- 經逐項比對這 30 筆資料，僅**索引 20（第 21 筆，紅圈標示處）**預測錯誤：真實類別為 `1`（Versicolor），模型誤判為 `2`（Virginica）；其餘 29 筆皆正確，準確率 $= \frac{29}{30} \approx 96.67\%$。
- 講者 10:19 說「其中這兩個數字有誤」，係指上下被圈起來的那一對數字（`1` vs. `2`）不一致，並非錯兩筆。
- 此外，本頁 30 筆測試集的各類筆數為 `{0: 12, 1: 8, 2: 10}`，與下一頁 p.16–p.17 的 `{0: 8, 1: 12, 2: 10}`（錯 2 筆）不同，因為未設 `random_state` 且 p.16 更換了 KNN 參數。

---

## 8. 第五步：評估分析、混淆矩陣與交叉驗證（p.16–p.18）｜影片 10:31–14:19

### 8.1 評估分析程式碼與 KNN 參數設定（p.16）｜影片 10:31–11:02、13:56–14:19

![p.16 第五步：評估分析程式碼與分類報告](img/ml_basic/p16.png)

```python
from sklearn.model_selection import cross_val_score, LeaveOneOut
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import confusion_matrix, classification_report  # 投影片截圖省略了此行匯入

knn = KNeighborsClassifier(n_neighbors=20, p=2, weights='distance')
knn.fit(X_train, y_train)

print('knn.score:', knn.score(X_test, y_test))
knn_predictions = knn.predict(X_test)

print(confusion_matrix(y_test, knn_predictions))
print('\n')
print(classification_report(y_test, knn_predictions))

scores = cross_val_score(knn, X_test, y_test, cv=LeaveOneOut(), scoring='accuracy')
```

#### 程式碼核心元件說明

- **`KNeighborsClassifier(n_neighbors=20, p=2, weights='distance')`**：
  - `n_neighbors=20`：取距離最近的 $K=20$ 個鄰居投票。
  - `p=2`：閔可夫斯基距離（Minkowski distance）的次方數 $p=2$，即**歐氏距離**（Euclidean distance）；若 `p=1` 則為曼哈頓距離（Manhattan distance）。
  - `weights='distance'`：以距離倒數 $w_i = 1 / d_i$ 加權投票（預設 `'uniform'` 為每個鄰居等權 1 票）。
- **`knn.score(X_test, y_test)`**：直接回傳測試集上的分類準確率（Accuracy）。
- **`confusion_matrix(y_test, knn_predictions)`**：印出 $C \times C$ 混淆矩陣。
- **`classification_report(y_test, knn_predictions)`**：印出各類別的 `precision`、`recall`、`f1-score`、`support`，以及整體 `accuracy`、`macro avg`、`weighted avg`。

📝 **補充（公式、KNN 距離加權算例與 `cross_val_score` 提醒）**：
1. **閔可夫斯基距離公式**：
   $$d_p(\mathbf{x}, \mathbf{y}) = \left( \sum_{j=1}^{D} \lvert x_j - y_j \rvert^p \right)^{1/p}$$
   當 $p = 2$ 時即為歐氏距離 $d_2(\mathbf{x}, \mathbf{y}) = \sqrt{\sum_{j=1}^{D} (x_j - y_j)^2}$。
2. **驗算例（`weights='uniform'` vs. `weights='distance'`）**：
   設測試點 $\mathbf{x} = (5.0, 3.0)$， $K = 3$ 個最近鄰為 $A=(5.0, 3.4)$（類別 0）、 $B=(6.0, 3.0)$（類別 1）、 $C=(5.0, 2.0)$（類別 1）。
   - 歐氏距離： $d_A = 0.40$、 $d_B = 1.00$、 $d_C = 1.00$。
   - 若採 **`weights='uniform'`**：類別 0 得 1 票、類別 1 得 2 票 $\implies$ 預測**類別 1**。
   - 若採 **`weights='distance'`**：類別 0 權重 $= 1/0.40 = 2.50$；類別 1 權重 $= 1/1.00 + 1/1.00 = 2.00$ $\implies$ 預測**類別 0**。
3. **`cross_val_score` 寫法提醒**：p.16 最後一行將 `(X_test, y_test)` 傳入 `cross_val_score`，在實務上並不恰當——交叉驗證應該對**完整資料集 `(X, y)`**（如 p.19 寫法）或**訓練集 `(X_train, y_train)`** 進行，而不是只在 30 筆測試集上做（會浪費 120 筆訓練資料）。此外，p.16 未執行 `print(scores.mean())`，圖中輸出的矩陣與報表皆來自上面的 `confusion_matrix` 與 `classification_report`。

---

### 8.2 混淆矩陣與 Precision / Recall / F1-score 詳解（p.17）｜影片 11:02–13:11

![p.17 混淆矩陣與精確率／召回率計算說明](img/ml_basic/p17.png)

#### （1）段考必注意：行列方向慣例差異（11:02–11:35）

> 講者：「老師在上課講的是**直的是真實資料，橫的是預測資料**；那我們現在 Python 跑出來的結果呢，是**橫的是真實資料，直的是預測資料**。這兩個都是正確的，但是我們所以會建議同學，如果你在段考的時候有遇到要寫這個混淆矩陣的話，建議你一定要把你的資料是真實資料還是預測資料的行跟列寫清楚，才不會影響到你的作答答案。」（11:05–11:35）

| 來源 | 橫列（Row）代表 | 直行（Column）代表 |
|---|---|---|
| **張智星教授課堂慣例** | 預測結果（Predicted） | 真實資料（Actual / True） |
| **Python `sklearn.metrics.confusion_matrix(y_true, y_pred)`** | **真實資料（Actual / True）** | **預測結果（Predicted）** |

以下依 **Python `sklearn` 輸出（p.16–p.17）** 列示本題混淆矩陣（共 30 筆）：

| 真實 ＼ 預測 | 預測 0（Setosa） | 預測 1（Versicolor） | 預測 2（Virginica） | 真實總數（`support`） |
|---|---:|---:|---:|---:|
| **真實 0（Setosa）** | **8** | 0 | 0 | 8 |
| **真實 1（Versicolor）** | 0 | **11** | 1 | 12 |
| **真實 2（Virginica）** | 0 | 1 | **9** | 10 |
| **預測總數** | 8 | 12 | 10 | **30** |

#### （2）📝 各項分類指標定義與本題完整驗算

對單一類別 $c$（將類別 $c$ 視為正類、其餘類別視為負類），令 $\text{TP}_c$ 為真實為 $c$ 且預測為 $c$ 的筆數、 $\text{FP}_c$ 為非 $c$ 卻被誤判為 $c$ 的筆數、 $\text{FN}_c$ 為真實為 $c$ 卻被漏判為他類的筆數：

$$\text{Precision}_c = \frac{\text{TP}_c}{\text{TP}_c + \text{FP}_c} = \frac{\text{正確預測為 } c \text{ 的筆數}}{\text{所有預測為 } c \text{ 的筆數（看預測方向）}}$$

$$\text{Recall}_c = \frac{\text{TP}_c}{\text{TP}_c + \text{FN}_c} = \frac{\text{正確預測為 } c \text{ 的筆數}}{\text{所有真實為 } c \text{ 的筆數（看真實方向）}}$$

$$F_{1,c} = \frac{2 \cdot \text{Precision}_c \cdot \text{Recall}_c}{\text{Precision}_c + \text{Recall}_c}$$

$$\text{Accuracy} = \frac{\sum_{c} \text{TP}_c}{N}$$

套入本題矩陣驗算（全部經 Python 核對與 p.16 報表一致）：

| 類別 | $\text{TP}$ | Precision（直行） | Recall（橫列） | $F_1$-score | `support` |
|---|---:|---:|---:|---:|---:|
| 0（Setosa） | 8 | $8/8 = 1.0000 \to 1.00$ | $8/8 = 1.0000 \to 1.00$ | $1.00$ | 8 |
| 1（Versicolor） | 11 | $11/(11+1) = 0.9167 \to 0.92$ | $11/(11+1) = 0.9167 \to 0.92$ | $0.92$ | 12 |
| 2（Virginica） | 9 | $9/(1+9) = 0.9000 \to 0.90$ | $9/(1+9) = 0.9000 \to 0.90$ | $0.90$ | 10 |

- **整體準確率（`accuracy`）**： $\frac{8 + 11 + 9}{30} = \frac{28}{30} \approx 0.9333 \to \mathbf{0.93}$
- **宏平均（`macro avg`，各類等權平均）**： $\frac{1.0000 + 11/12 + 0.9000}{3} \approx 0.9389 \to \mathbf{0.94}$
- **加權平均（`weighted avg`，依 `support` 加權）**： $\frac{8 \times 1.00 + 12 \times \frac{11}{12} + 10 \times 0.90}{30} = \frac{28}{30} \approx 0.9333 \to \mathbf{0.93}$

#### （3）📝 重大錯誤提醒：p.17 投影片與講者口頭的三處錯誤（考試極易踩雷！）

本題混淆矩陣剛好是**對稱矩陣**（ $\text{CM}_{1,2} = \text{CM}_{2,1} = 1$），導致每個類別的 Precision、Recall、 $F_1$ 數值完全一樣，掩蓋了以下三處嚴重錯誤：

1. **投影片表格框錯欄位**：左上報表中，橘框原意要標示類別 1 的 **precision**，卻框到了 **recall** 欄的 `0.92`；藍框原意要標示類別 2 的 **recall**，卻框到了 **f1-score** 欄的 `0.90`。
2. **藍框文字筆誤**：投影片藍框寫「真實資料有 **11 筆**資料是 virginica 品種，有 9 筆分為 virginica、1 筆分錯，因此 recall = 9/10 = 0.90」—— $9 + 1 = \mathbf{10}$ 筆，不是 11 筆。
3. **講者口頭將 Precision 與 Recall 定義完全說反（12:28–13:07）**：
   - 投影片文字框本身的方向是**對的**（Precision 看直向預測結果；Recall 看橫向真實資料）。
   - 但講者 12:28–12:41 講 Precision 時卻說「看真實的資料，本來的變色鳶尾有 11+1=12 筆」（這其實是 **Recall** 的定義）；12:45–13:07 講 Recall 時卻說「從它的預測資料去看，維吉尼亞鳶尾有 10 筆被預測出來」（這其實是 **Precision** 的定義）。
   - 務必牢記口訣：**Precision 的分母永遠是「預測為該類的總數」；Recall 的分母永遠是「真實為該類的總數」**，不要記「橫看／直看」，因為一旦矩陣轉置（如換成張老師的畫法），橫直方向就會互換！

#### （4）📝 非對稱混淆矩陣驗算例（避免被對稱矩陣誤導）

假設將測試結果改為非對稱混淆矩陣（橫列＝真實、直行＝預測）：
$$\begin{bmatrix} 8 & 0 & 0 \\ 0 & 10 & 2 \\ 0 & 0 & 10 \end{bmatrix}$$
其中 2 筆真實為類別 1 的樣本被誤判為類別 2，但類別 2 無任何誤判。逐項計算：
- **類別 1**：真實共 $10 + 2 = 12$ 筆，預測共 $10 + 0 = 10$ 筆
  - $\text{Precision}_1 = \frac{10}{10} = \mathbf{1.0000}$（凡預測為 1 者全中）
  - $\text{Recall}_1 = \frac{10}{12} \approx \mathbf{0.8333}$（漏抓 2 筆真實為 1 者）
  - $F_{1,1} = \frac{2 \times 1.0000 \times \frac{10}{12}}{1.0000 + \frac{10}{12}} = \frac{20}{22} \approx \mathbf{0.9091}$
- **類別 2**：真實共 $0 + 10 = 10$ 筆，預測共 $2 + 10 = 12$ 筆
  - $\text{Precision}_2 = \frac{10}{12} \approx \mathbf{0.8333}$（預測為 2 者混入 2 筆誤判）
  - $\text{Recall}_2 = \frac{10}{10} = \mathbf{1.0000}$（所有真實為 2 者全找出）
  - $F_{1,2} = \frac{2 \times \frac{10}{12} \times 1.0000}{\frac{10}{12} + 1.0000} = \frac{20}{22} \approx \mathbf{0.9091}$
- **整體準確率**： $\frac{8+10+10}{30} = \frac{28}{30} \approx \mathbf{0.9333}$

---

### 8.3 交叉驗證（Cross Validation）（p.18）｜影片 13:11–14:19

![p.18 交叉驗證 10-fold CV 圖解](img/ml_basic/p18.png)

- **目的**：避免僅依賴單一次隨機切分訓練集與測試集而產生評估偏差，將原始資料分成多份輪流驗證並取平均得分。
- **$k$-fold Cross Validation 步驟**（以 $k = 10$ 為例）：
  1. 將資料均分為 10 等份。
  2. 第 1 輪：保留第 1 份作為驗證集（Validation Set），其餘 9 份作為訓練集（Training Set），計算該輪準確率。
  3. 第 2 輪：改保留第 2 份驗證、其餘 9 份訓練；依此類推共執行 10 輪。
  4. 最終得分為 10 輪驗證準確率的算術平均：
     $$\text{Final Accuracy} = \frac{1}{k} \sum_{i=1}^{k} \text{Accuracy}_i$$
- **Leave-One-Out（LOO，留一法）**（14:06–14:16，對應 p.16 的 `cv=LeaveOneOut()`）：
  - 是 $k$-fold CV 在 $k = N$（總筆數）時的特例：每次只留 **1 筆**驗證、其餘 $N - 1$ 筆訓練，共跑 $N$ 輪。
  - **適用時機**：當**資料量很小**時（14:12），LOO 幾乎用盡所有樣本訓練，評估最充分利用資料；但資料量大時計算成本極高。

📝 **補充**：投影片稱「這個數值的準確度沒有偏差」，更精確的表述應為**大幅降低因單次隨機切分造成的估計偏差與變異**（並非完全零偏差；若同一套 CV 分數同時用來挑選超參數，如 p.19 挑最佳 $K$ 值，回報的最高 CV 分數仍可能略偏樂觀）。

---

## 9. 第六步：調整參數與 ROC 曲線繪製（p.19–p.20）｜影片 14:19–16:15

### 9.1 以交叉驗證調整 KNN 的 $K$ 值（p.19）｜影片 14:19–14:59

![p.19 第六步：調整參數 KNN K 值與交叉驗證準確率](img/ml_basic/p19.png)

```python
import matplotlib.pyplot as plt
from sklearn import datasets
from sklearn.model_selection import cross_val_score
from sklearn.neighbors import KNeighborsClassifier

k_range = range(1, 31)
k_score = []
iris = datasets.load_iris()
X = iris.data
y = iris.target

for k in k_range:
    knn = KNeighborsClassifier(n_neighbors=k)
    scores = cross_val_score(knn, X, y, cv=10, scoring='accuracy')
    k_score.append(scores.mean())

plt.figure()
plt.plot(k_range, k_score)
plt.xlabel('Value of k for KNN')
plt.ylabel('CrossValidation accuracy')
plt.show()
```

- **核心觀察**（14:46–14:59）：不同的鄰居個數 $K$ 會明顯影響分類準確率； $K$ 取越大並不一定越準確。

📝 **補充（Python 實測核對與偏差–變異權衡）**：
- 以 Python 重跑 p.19 完整程式（scikit-learn 對分類任務預設使用 Stratified 10-fold CV），所得曲線與投影片折線圖完全一致：
  - **最高 10-fold CV 平均準確率 `0.9800`（98%）** 落在 **$K \in \{13, 18, 20\}$** 三個峰值（講者 14:48 指出 $K = 13$ 處達到更高準確率）。
  - **最低點 `0.9533`** 落在 $K = 2$ 以及 $K \in \{28, 29, 30\}$。
- **為何 $K$ 不可過小或過大**：
  - $K$ 過小（如 $K = 1$）：決策邊界高度彎曲、對雜訊與離群點極為敏感（低偏差、高變異，易過擬合）。
  - $K$ 過大（如 $K \ge 28$）：鄰域涵蓋過多異類樣本、決策邊界過度平滑（高偏差、低變異，易欠擬合）。

---

### 9.2 ROC 曲線與 AUC 繪製（p.20）｜影片 14:59–16:15

![p.20 ROC 曲線繪製程式碼與 AUC 結果](img/ml_basic/p20.png)

- **為何前段未畫 ROC？**（15:10–15:21）：ROC 曲線原生適用於**二元分類（2 類）**，而完整 Iris 有 3 類；因此本頁從第 50 列切片到最後（`[50:]`），僅取後兩類——**Versicolor（類別 1）**與**Virginica（類別 2）**，共 100 筆資料（`test_size=0.2` 即 80 筆訓練、20 筆測試）。

```python
from sklearn import datasets
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import plot_roc_curve  # 新版 sklearn >= 1.2 已改為 RocCurveDisplay
import matplotlib.pyplot as plt             # 投影片截圖省略了此行

iris = datasets.load_iris()
irisX = iris.data[50:, :]   # 取索引 50~149，共 100 筆（類別 1 與 2）
irisy = iris.target[50:]

X_train, X_test, y_train, y_test = train_test_split(irisX, irisy, test_size=0.2)

knn = KNeighborsClassifier(n_neighbors=3)
knn.fit(X_train, y_train)
predictions = knn.predict(X_test)

knn_disp = plot_roc_curve(knn, X_test, y_test)
plt.show()
```

- 呼叫 `plot_roc_curve` 繪製 ROC 曲線的同時，會自動計算並於圖例標示 **AUC**（Area Under Curve，圖中為 `AUC = 0.90`，16:10–16:13）。

📝 **補充（ROC/AUC 定義、幾何面積驗算與新版 API 更新）**：
1. **ROC 座標軸公式**：隨分類機率門檻（threshold）由高到低變動，繪出各門檻下的點：
   $$\text{TPR（真陽性率，縱軸）} = \frac{\text{TP}}{\text{TP} + \text{FN}} = \text{Recall}, \qquad \text{FPR（偽陽性率，橫軸）} = \frac{\text{FP}}{\text{FP} + \text{TN}}$$
   - 理想分類器曲線貼近左上角 $(0, 1)$， $\text{AUC} = 1.0$；隨機猜測為對角線， $\text{AUC} = 0.5$。
   - 本題 `irisy` 標籤為 `{1, 2}`，scikit-learn 預設以較大值 `2`（Virginica）作為正類（`pos_label=2`）。
2. **本頁 ROC 曲線 AUC 幾何驗算**：
   觀察 p.20 圖中 4 個頂點依序為 $(0, 0) \to (\frac{1}{6}, 0.75) \to (\frac{1}{6}, 1.0) \to (1, 1)$（對應 20 筆測試集中負類 12 筆、正類 8 筆，其中 $\frac{2}{12} = \frac{1}{6} \approx 0.167$、 $\frac{6}{8} = 0.75$）。其線下面積為左側直角三角形加上右側矩形：
   $$\text{AUC} = \frac{1}{2} \times \frac{1}{6} \times 0.75 + \left(1 - \frac{1}{6}\right) \times 1.0 = \frac{1}{16} + \frac{5}{6} = \frac{43}{48} \approx 0.8958 \approx \mathbf{0.90}$$
   與圖例顯示的 `AUC = 0.90` 完全吻合！
3. **API 更新提醒**：`plot_roc_curve` 自 **scikit-learn 1.2 起已移除**，現行版本應改寫為：
   ```python
   from sklearn.metrics import RocCurveDisplay
   RocCurveDisplay.from_estimator(knn, X_test, y_test)
   plt.show()
   ```
   另 p.20 截圖中的 `classification_report, confusion_matrix` 與 `target_names = iris['target_names']` 並未被後續程式碼使用。

---

## 10. 延伸實作：以 BERT 建立中文文本分類器（p.21–p.24）｜影片 16:15–19:44

### 10.1 BERT 環境建立與伺服器啟動（p.21–p.22）｜影片 16:15–18:14

- **為何需要 OpenCC 繁轉簡？**（16:25–16:37）：此範例使用的預訓練模型 `chinese_L-12_H-768_A-12` 主要以簡體中文語料訓練，因此先透過 `opencc` 將繁體中文輸入轉為簡體中文，再送入 BERT 編碼。
- **Step 1：以 Anaconda 建立專屬虛擬環境（p.21，只需建立一次）**：

```bash
# 建立 Python 3.6 虛擬環境（需配合 TensorFlow 1.14）
conda create --name py36 python=3.6
activate py36

# 安裝 TensorFlow 1.14、bert-as-service、OpenCC 與 Jupyter Notebook
conda install tensorflow=1.14
pip install bert-serving-server
pip install bert-serving-client
pip install opencc-python-reimplemented
conda install jupyter notebook
```

- **Step 2：啟動 BERT 伺服器（p.22，每次使用前執行）**：

```bash
activate py36
cd C:\Users\10411\Desktop\chinese_L-12_H-768_A-12
bert-serving-start -model_dir . -num_worker=1
```

- 若 Windows 防火牆跳出權限視窗請點選允許；當終端機出現 **`all set, ready to serve request!`** 即表示伺服器已就緒，可接受客戶端連線（p.22）。

📝 **補充（環境現況提醒）**：`bert-serving-server`（依賴 Python 3.6 與 TensorFlow 1.14）屬 2019–2021 年代架構，現已停止維護且不支援新版 Python／TensorFlow；現代實作中文句向量與文本分類通常直接改用 Hugging Face 的 **`transformers`** 或 **`sentence-transformers`**（無需額外架設伺服器，亦有多種原生支援繁體中文的預訓練模型）。

---

### 10.2 BERT 向量編碼與餘弦相似度文本分類（p.23–p.24）｜影片 18:14–19:44

![p.23 BERT 中文文本分類器程式碼與輸出結果](img/ml_basic/p23.png)

> 參考來源（投影片所附文章）：Medium「超級簡單！使用 BERT 來建一個文本分類器」

#### 程式碼核心流程（p.23）

```python
from bert_serving.client import BertClient
from scipy import spatial
from numpy import argmax
from opencc import OpenCC

cc = OpenCC('t2s')   # 繁體轉簡體（Traditional to Simplified）
bc = BertClient()    # 連線取得本地 BERT 伺服器資源

def cosine_sim(v1, v2):
    return 1 - spatial.distance.cosine(v1, v2)

classes = ["我想請假", "如何借會議室", "我的電腦壞了"]  # 對應類別 0, 1, 2

sents_n_labels = [
    ("要如何請假", 0),
    ("有哪些假可以請", 0),
    ("哪間會議室是空的", 1),
    ("會議室哪一間現在可以用", 1),
    ("電腦打不開", 2),
    ("筆電速度很慢", 2),
]

sents = [cc.convert(t[0]) for t in sents_n_labels]
labels = [t[1] for t in sents_n_labels]
classes = [cc.convert(s) for s in classes]

classes_enc = bc.encode(classes)  # 將 3 個類別句轉成數值向量（各 768 維）

def predict_label(v):
    cos_sim = []
    for i, c in enumerate(classes_enc):
        cos_sim.append(cosine_sim(v, c))
    return argmax(cos_sim)        # 取相似度最高者的索引作為預測類別

def predict_labels(vs):
    op = []
    for v in vs:
        op.append(predict_label(v))
    return op

print("True Label:", labels)
print("Predict Label:", predict_labels(bc.encode(sents)))
```

- **執行結果**：
  - `True Label:    [0, 0, 1, 1, 2, 2]`
  - `Predict Label: [0, 0, 1, 1, 2, 2]`（6 句測試問句全數預測正確，準確率 100%）
- **分類邏輯（最近原型分類／零樣本語意比對）**：不需重新訓練 BERT 權重，僅將 3 個類別代表句與測試問題句都透過 BERT 轉成高維句向量，再計算測試句向量與每個類別向量的**餘弦相似度**，挑選分數最高（夾角最小）的類別作為預測結果。

📝 **補充（餘弦相似度公式、講者口誤導正與算例驗算）**：
1. **餘弦相似度與餘弦距離公式**：
   給定兩非零向量 $\mathbf{v}_1, \mathbf{v}_2 \in \mathbb{R}^d$：
   $$\text{cosine\_sim}(\mathbf{v}_1, \mathbf{v}_2) = \cos\theta = \frac{\mathbf{v}_1 \cdot \mathbf{v}_2}{\lVert \mathbf{v}_1 \rVert_2 \,\lVert \mathbf{v}_2 \rVert_2} \in [-1, 1]$$
   而 `scipy.spatial.distance.cosine(v1, v2)` 回傳的是**餘弦距離** $d_{\text{cos}} = 1 - \cos\theta \in [0, 2]$，因此程式碼以 `1 - spatial.distance.cosine(v1, v2)` 還原為餘弦相似度；夾角 $\theta$ 越小， $\cos\theta$ 越接近 $1$，代表語意越相近。
2. **導正講者口頭敘述（18:55–19:22）**：影片中講者稱「這三種都會分別有各自的 cos 值，問題輸進去也會算出一個 cos 值，看哪個最接近」，這在數學上並不正確——**單一向量本身沒有獨立的 $\cos$ 值**！實際上程式碼 `cosine_sim(v, c)` 是將問題向量 $\mathbf{v}$ **成對地**與三個類別向量 $\mathbf{c}_0, \mathbf{c}_1, \mathbf{c}_2$ 分別計算兩向量間的夾角餘弦值，再以 `argmax(cos_sim)` 選出**最大**的餘弦相似度對應類別。
3. **Python 驗算小例**：
   設簡化的 3 維句向量中，問題句為 $\mathbf{v}_q = (1, 2, 0)$，三個類別向量分別為 $\mathbf{c}_0 = (2, 3, 0)$、 $\mathbf{c}_1 = (0, 1, 2)$、 $\mathbf{c}_2 = (-1, 0, 1)$：
   - $\text{sim}(\mathbf{v}_q, \mathbf{c}_0) = \frac{1(2) + 2(3) + 0(0)}{\sqrt{5}\sqrt{13}} = \frac{8}{\sqrt{65}} \approx \mathbf{0.9923}$（餘弦距離 $0.0077$）
   - $\text{sim}(\mathbf{v}_q, \mathbf{c}_1) = \frac{0 + 2 + 0}{\sqrt{5}\sqrt{5}} = \frac{2}{5} = \mathbf{0.4000}$（餘弦距離 $0.6000$）
   - $\text{sim}(\mathbf{v}_q, \mathbf{c}_2) = \frac{-1 + 0 + 0}{\sqrt{5}\sqrt{2}} = \frac{-1}{\sqrt{10}} \approx \mathbf{-0.3162}$（餘弦距離 $1.3162$）
   - `argmax([0.9923, 0.4000, -0.3162]) = 0`，故預測屬於類別 `0`。
