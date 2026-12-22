# Hierarchical Clustering（階層式分群）筆記

> 來源：`Hierarchical Clustering.pptx`（共 6 頁）＋ `Hierarchical Clustering.srt`（影片約 15:21）
> 講者：張智星教授｜1111 週的 pre-class reading（課前預習影片）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔴 | 投影片上有「Quiz!」標籤 |
| 📝 | Claude 補充的推導、算例或更正，不是投影片原文 |

> ⚠️ 這支影片中老師**沒有**口頭提到哪裡會考。
> 但今年 11/11 上課時張老師說 K-means 與 Hierarchical Clustering 是 pre-class reading，「我們的 final 裡面，可能就會出現一些類似的題目」（演講影片 00:58–01:01）。

---

## 🔴 考點總覽

| 優先 | 投影片 | 要會什麼 | 依據 |
|---|---|---|---|
| ★★★ | p.2 🔴 | Agglomerative clustering 的 3 個步驟；看得懂右邊 7 筆資料的合併樹 | Quiz 標籤（標在三步驟下方） |
| ★★ | p.3 | 四種群間距離的定義與公式 | 📝 沒有 Quiz 標籤，但 p.2 步驟 2 的「most similar」就是靠它定義，p.4–5 也都建立在上面 |
| ★ | p.4–5 | Single vs. complete linkage 的結果特性；dendrogram 怎麼切出群數 | 沒有 Quiz 標籤 |
| ★ | p.6 | K-means 與 Hierarchical clustering 的比較 | 沒有 Quiz 標籤 |

---

## 1. 兩種階層式分群（p.2）｜影片 00:00–00:41

| 類型 | 名稱 | 方向 |
|---|---|---|
| Bottom-up | **Agglomerative clustering**（聚合式） | 由下往上，一路合併 |
| Top-down | Divisive clustering（分裂式） | 由上往下，一路切開 |

最常用的是 bottom-up，因為概念最簡單，實作也比較容易。

## 2. Agglomerative clustering 的步驟（p.2）🔴｜影片 00:41–02:53

![p.2 Hierarchical Clustering](img/hier/p02.png)

1. **Begin with n clusters, each containing one sample**
   一開始有 n 群，每群只有一筆資料。
2. **Merge the most similar two clusters into one**
   把**最相似**（距離最近）的兩群合併成一群。距離怎麼定義見第 3 節。
3. **Repeat the previous step until done**
   重複步驟 2，直到只剩一群。

**投影片右邊的例子（n = 7）**，由下往上看：

| 第幾次合併 | 合併的兩群 | 合併後的群數 | 當時的各群 |
|---|---|---|---|
| 起始 | — | 7 | {1} {7} {5} {6} {3} {2} {4} |
| 1 | {5} + {6} | 6 | {1} {7} {5,6} {3} {2} {4} |
| 2 | {1} + {7} | 5 | {1,7} {5,6} {3} {2} {4} |
| 3 | {3} + {5,6} | 4 | {1,7} {3,5,6} {2} {4} |
| 4 | {2} + {4} | 3 | {1,7} {3,5,6} {2,4} |
| 5 | {1,7} + {3,5,6} | 2 | {1,3,5,6,7} {2,4} |
| 6 | {1,3,5,6,7} + {2,4} | 1 | {1,2,3,4,5,6,7} |

- 老師口述了前兩次（「我發覺 5 和 6 最接近」「1 和 7 最接近」，01:21–01:38），後面幾次只說「這兩個最接近」，表中第 3–6 次是照投影片的樹讀出來的。
- 📝 n 筆資料總共要合併 $n-1$ 次（這裡 7 筆合併 6 次），每次群數減 1。

## 3. 群與群之間的距離（p.3）｜影片 02:53–06:20

![p.3 Distance between Clusters](img/hier/p03.png)

設 $C_i$、 $C_j$ 是兩群， $a\in C_i$、 $b\in C_j$， $d(a,b)$ 是兩點的距離。

| 方法 | 別名 | 公式 | 白話 |
|---|---|---|---|
| Single-linkage algorithm | minimum method | $D_{\min}(C_i,C_j)=\min\limits_{a\in C_i,\,b\in C_j}d(a,b)$ | 兩群中**最近**的兩點距離 |
| Complete-linkage algorithm | maximum method | $D_{\max}(C_i,C_j)=\max\limits_{a\in C_i,\,b\in C_j}d(a,b)$ | 兩群中**最遠**的兩點距離 |
| Average-linkage algorithm | average method | $D_{\text{ave}}(C_i,C_j)=\dfrac{1}{\lvert C_i\rvert\lvert C_j\rvert}\sum\limits_{a\in C_i}\sum\limits_{b\in C_j}d(a,b)$ | 所有跨群點對距離的**平均** |
| Ward's method | minimum-variance method | $D_{\text{ward}}(C_i,C_j)=\sum\limits_{x\in C_i\cup C_j}\lVert x-\mu\rVert^2,\ \mu=\text{mean}(C_i\cup C_j)$ | 兩群合起來之後的**群內變異**（每點到合併後平均的距離平方和） |

老師的例子（03:07–06:12）： $C_i$ 有 5 個點、 $C_j$ 有 4 個點。

- Average：跨群的點對共有 5 × 4 = **20** 種，把 20 個距離加起來除以 20。
- Ward：兩群合起來共 5 + 4 = **9** 個點，先算 9 點的平均 μ，再把每一點到 μ 的距離平方加起來。

⚠️ 逐字稿把 Ward's method 聽成「Worst Method」。
📝 很多教科書的 Ward's method 用的是「合併後的群內平方和**增加了多少**」，跟投影片寫的「合併後的群內平方和」略有不同。考試照投影片的公式寫。

## 4. Single-linkage 的動畫（p.4）｜影片 06:27–09:48

![p.4 Animation of Hierarchical Clustering (1/2)：Single-linkage](img/hier/p04.png)

- 每次把距離最近的兩群連起來。常常會有一兩個比較孤單的點，留到最後才被連上。
- **AKA the minimum spanning tree!**
  把平面上 n 個點用一棵樹（tree：所有點都連在一起、中間沒有 loop）連起來，每次都連最近的 cluster，最後形成的就是 minimum spanning tree（最小生成樹）。
- **Dendrogram（樹狀圖）**：
  - 由下往上，一次連起兩群。
  - 連接處的**高度**＝那兩群之間的距離，越往上越高。
  - 在某個高度**水平切一刀**，切到幾條直線就是分成幾群（08:21–08:58）。
- **「小者恆小、大者恆大！」**：各群的大小差異很大。大群越長越大；被遺忘的孤立點最後才併進來，切開來會看到幾個很大的群和幾個很小的群（09:01–09:27）。
- 程式：Machine Learning Toolbox 中的 `hierClusteringAnim.m`。

## 5. Complete-linkage 的動畫（p.5）｜影片 09:48–11:34

![p.5 Animation of Hierarchical Clustering (2/2)：Complete-linkage](img/hier/p05.png)

- 群相連時看的是**最大**距離。
- **「勢均力敵、齊頭並進！」**：很多小群一起往前長，再慢慢合併。各群的大小比較平均。
- 兩種結果哪個比較好，老師說「這裡也說不清楚」：分群後要評估好壞，跟應用有很大的關係，不同應用有不同的評估方式（10:51–11:03）。
- 跑同一支程式，把參數 `single` 改成 `complete` 就能得到這張圖。

| | Single linkage（minimum） | Complete linkage（maximum） |
|---|---|---|
| 群間距離 | 最近兩點 | 最遠兩點 |
| 結果特性 | 小者恆小、大者恆大（群大小差異大） | 勢均力敵、齊頭並進（群大小較平均） |
| 補充 | 等同 minimum spanning tree | — |

## 6. K-means vs. Hierarchical clustering（p.6）｜影片 11:34–15:16

![p.6 Comparisons](img/hier/p06.png)

| | K-means clustering | Hierarchical clustering |
|---|---|---|
| Algorithm | 較難，有目標函數要最小化 | 較簡單，用 heuristics（啟發式規則）合併群 |
| Objects for clustering | 高維空間中的**點**（要有座標才能寫目標函數） | **任何物件**，只要能定義兩者的距離 |
| Computation | 較慢（要反覆迭代） | 較快 |
| No. of clusters | 固定（事先給定，例如 5 群） | 可變（從 n 群一路合併到 1 群，所有群數的結果一次得到） |
| Visualization | 2D / 3D 資料畫 scatter plot（4D、5D 就不容易看） | Dendrogram |

- 「任何物件」的例子（12:49–13:11）：歌曲每首長度不同、講話每句長度不同，很難表示成高維空間中的一點；但只要能定義兩首歌或兩句話的距離，就能用 hierarchical clustering。原始的 K-means 只能用在每個物件都是高維空間中的一點（調整後也可以，但那是另一回事）。
- Dendrogram 很好用，不管科學還是人文領域，很多分類結果最後都用 dendrogram 呈現，讓人一看就懂。
- 📝 「Computation: Fast」是投影片的說法。實際上 agglomerative clustering 要存 n×n 的距離矩陣，資料量很大時記憶體與計算量都不小。考試照投影片作答即可。
