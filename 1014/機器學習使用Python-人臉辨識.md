# 機器學習使用 Python — 人臉辨識（Face Recognition）筆記

> 來源：`機器學習使用Python-人臉辨識.pptx`（共 13 頁）＋ `機器學習使用Python-人臉辨識.srt`（影片約 16:48）
> 講者：婁敦傑（Tun Chieh Lou，張智星教授指導，臺大資工系 MIR Lab）｜「機器學習使用 Python」實作教學補充影片（推測錄製於 2021 年）

## 標註說明

| 標記 | 意義 |
|---|---|
| 🔇 | 投影片有，但影片中沒有逐頁講解 |
| 📝 | Claude 補充的推導、公式、算例、更正或推測考點，不是投影片原文 |

> ⚠️ **錄影年份與課程性質說明**：本單元由張智星教授指導之 MIR Lab 成員婁敦傑主講，為「機器學習使用 Python」實作教學補充影片，並非張老師正課錄影。投影片本身未含日期欄位，但 p.6–p.8 引用 2021 年課程教材（`3dcv2021`），且 `.pptx` 檔案最後修改日期為 2021-04-20，推測為 **2021 年**錄製的往年教學影片。投影片與逐字稿全程**未提及考試、Quiz 或作業**；是否列入本學期評量範圍，請以張老師當學期課堂公告為準。

---

## 考試相關

1. **投影片考試標記**：逐頁檢視全部 13 頁文字與圖片，**沒有**「Quiz!」標籤或其他考試標記。
2. **影片口頭提及**：完整檢視 16:48 逐字稿，講者**沒有**提及任何考試、Quiz 或作業要求。
3. **📝 依張老師出題原則推測之重點**：張智星教授於課堂上提過「只要是數學都是容易考的東西，如果是那些觀念題反而不容易考」。若本單元被納入考題，最可能考的**手算、維度推導與核心流程**整理如下：

| 推測重點（📝） | 投影片 | 要會什麼 | 對應影片時間 |
|---|---|---|---|
| 卷積運算與輸出維度 | p.4–p.5 | 給定輸入矩陣與 $K \times K$ 濾波器，手算點對點相乘再相加的卷積結果，並用 $O = \lfloor (N + 2P - K)/S \rfloor + 1$ 推算 Feature Map 尺寸與 LeNet-5 逐層維度 | 02:41–04:39 |
| 池化層手算與特性比較 | p.7 | 對指定特徵圖手算 $2 \times 2$ Max Pooling 與 Average Pooling（並區分無 padding 與邊界補零／`ceil_mode` 尺寸），說明兩者特性差異 | 05:40–07:16 |
| 人臉辨識流程與相似度計算 | p.9、p.11 | 寫出三步驟流程（Face detection $\rightarrow$ Face alignment $\rightarrow$ Feature extraction），並手算特徵向量的 Cosine Similarity、 $L_1$ 距離、 $L_2$ 距離，依門檻值判定是否為同一人 | 08:00–10:42、14:08–15:20 |
| 特徵點對齊與遷移學習 | p.10–p.11 | 說明利用 68 個臉部特徵點將雙眼轉水平的對齊原理；比較 VGG-Face（4096 維）與 Dlib（128 維）特徵向量，以及凍結預訓練 CNN、僅以 128 維特徵訓練分類器（如 `MLPClassifier`）的做法 | 11:35–12:02、15:09–16:23 |

---

## 1. 單元大綱（p.1–p.2）｜影片 00:00–00:39

> 講者：「首先我會稍微說明一下到底什麼是人臉辨識，接下來會介紹機器學習中對於影像很重要的模型 Convolutional Neural Network 也就是 CNN……第三個部分我們會跟大家說明一下人臉辨識的整個流程，最後會有一小段的 demo，跟大家說明要如何使用程式以及套件去進行人臉辨識。」（00:08–00:39）

本單元共分四個部分：
1. **Introduction**：人臉辨識的定義與為何需要 CNN。
2. **Convolutional Neural Network（CNN）**：卷積層、池化層、全連接層與常見視覺應用。
3. **Face Recognition**：人臉辨識三步驟流程、相似度比對與 Dlib 套件介紹。
4. **Demo**：使用 Python（`dlib`、`cv2`、`face_recognition`、`sklearn`）實作人臉特徵點偵測、相似度比對與屬性分類。

---

## 2. 人臉辨識簡介（p.3）｜影片 00:46–02:36

![p.3 Introduction](img/ml_face/p03.png)

> 講者：「就是希望我們在給予一段影片或是一張照片的時候，機器能夠將人臉給框了出來，那如果資料庫有這個人臉相關的一些資訊的話，它也可以在螢幕上給我顯示。」（00:55–01:08）
> 講者：「因為他們看到一張照片的時候，對他們來說實際上可能就只是一堆 0–255 的數字，這些 pixel，他們沒辦法知道他的眼睛，或是要知道它們 pixel 跟 pixel 相關的一些資訊。」（02:07–02:19）

- **定義（參考維基百科）**：人臉辨識系統是一種能從數位影像（digital image）或影片影格（video frame）中擷取人臉，並與人臉資料庫進行比對的技術。
- **圖示範例**：模型先在畫面中框出兩個人臉並標註姓名（Adam、Rebecca）；在原簡報動態圖中，當使用者再拿出歐巴馬（Obama）的照片時，系統同樣能偵測並標註姓名（01:11–01:34）。
- **為什麼需要 CNN 提取人臉特徵？**
  - 人類會直接觀察眼睛、鼻子、嘴巴與臉部輪廓來辨識身分。
  - 對機器而言，輸入影像只是大量介於 $0\text{–}255$ 之間的像素（pixel）數值矩陣，無法直接理解五官位置與像素間的空間關聯，因此必須透過 **CNN** 等專門處理影像空間結構的架構來擷取人臉特徵。

📝 **補充說明：**
- 逐字稿 `02:10` 將像素範圍「0–255」誤轉為「0-25」；標準 8-bit 灰階或 RGB 單通道像素值範圍為 $0$（黑）至 $255$（白／最亮）。
- p.3 原投影片內嵌的是 `face_recognition` 專案的動態 GIF，匯出靜態圖片時僅呈現首幀（Adam 與 Rebecca），故未顯示講者在 `01:23` 提到的歐巴馬畫面。

---

## 3. 卷積神經網路 CNN 架構（p.4）｜影片 02:41–03:33

![p.4 Convolutional neural network (CNN)](img/ml_face/p04.png)

> 講者：「CNN 基本上會有三種不同的 layer 所組成，分別是 convolution、pooling 以及 fully connected……當我們給予它一張 input，可能是 $32 \times 32$ 或是任何你的 image，透過 CNN 的這個架構，我希望可以 output 出一個一維的向量，那這個向量就代表了這張圖片的資訊，可能是它的一些特徵，以人臉來說可能是它的臉的輪廓的一些特徵。」（02:41–03:33）

- **CNN 的三大基本層**：
  1. **卷積層（Convolution layers）**：利用濾波器滑動掃描影像以擷取局部空間特徵。
  2. **池化層（Pooling layers）**：壓縮特徵圖尺寸並保留顯著特徵（投影片文字寫 `max pooling layers`，但圖中 LeNet-5 實際使用 `Avgpooling`）。
  3. **全連接層（Fully-connected layers）**：將高階空間特徵攤平並整合成**一維特徵向量**，或接上分類輸出層。
- **經典範例 — LeNet-5**（LeCun et al., *Gradient-Based Learning Applied to Document Recognition*, 1998）：
  - 結構依序為：`INPUT (32×32)` $\rightarrow$ `C1 Conv` $\rightarrow$ `S2 Subsampling` $\rightarrow$ `C3 Conv` $\rightarrow$ `S4 Subsampling` $\rightarrow$ `C5 Full connection (120)` $\rightarrow$ `F6 Full connection (84)` $\rightarrow$ `OUTPUT (10)`。
  - 在人臉辨識中，核心目的就是讓輸入影像經過 CNN 後，轉成一個能代表該人臉特徵的**一維向量（feature vector / embedding）**。

📝 **補充驗算：LeNet-5 逐層輸出尺寸與參數量**

套用無補零（ $P=0$）的輸出尺寸公式 $O = \lfloor (N - K)/S \rfloor + 1$，驗算 p.4 圖中每一層的維度變化：

| 層名稱 | 運算設定（圖中標註） | 輸出維度驗算 | 輸出形狀 | 參數量（含偏置 bias） |
|---|---|---|---|---|
| INPUT | 單通道灰階輸入 | — | $1 @ 32 \times 32$ | $0$ |
| C1 | 6 個 $5 \times 5$ 卷積核（ $S=1, P=0$） | $(32 - 5)/1 + 1 = 28$ | $6 @ 28 \times 28$ | $6 \times (1 \times 5 \times 5 + 1) = 156$ |
| S2 | $2 \times 2$ AvgPooling（ $S=2$） | $28 / 2 = 14$ | $6 @ 14 \times 14$ | 傳統無權重為 $0$（原論文含縮放與偏置共 $12$） |
| C3 | 16 個 $5 \times 5$ 卷積核（ $S=1, P=0$） | $(14 - 5)/1 + 1 = 10$ | $16 @ 10 \times 10$ | 若全連接 $6 \rightarrow 16$： $16 \times (6 \times 25 + 1) = 2{,}416$（原論文稀疏連接為 $1{,}516$） |
| S4 | $2 \times 2$ AvgPooling（ $S=2$） | $10 / 2 = 5$ | $16 @ 5 \times 5$ | 傳統無權重為 $0$（原論文為 $32$） |
| C5 | 攤平（ $16 \times 5 \times 5 = 400$）接全連接 120 | $(5 - 5)/1 + 1 = 1$ | $120$ | $120 \times (400 + 1) = 48{,}120$ |
| F6 | 全連接層 $120 \rightarrow 84$ | — | $84$ | $84 \times (120 + 1) = 10{,}164$ |
| OUTPUT | 10 類輸出（原論文為 RBF / Gaussian connections） | — | $10$ | 原論文為 $84 \times 10 = 840$（若為一般 FC 含偏置則為 $850$） |

---

## 4. 卷積層 Convolution Layer（p.5–p.6）｜影片 03:37–05:36

### 4.1 卷積運算數值範例（p.5）｜影片 03:37–04:39

![p.5 Convolution layer 數值運算](img/ml_face/p05.png)

> 講者：「我們會將這個 kernel 去跟原本的 input image 做一個點對點的相乘，然後再相加，最後我們就會形成另外一張 feature map。舉例來說就是這邊的 $3 \times 3$，這個 kernel 會做 $0 \times 0$，這邊的 $0$ 會乘這邊的 $0$，然後這個 $0$ 會乘它的 $1$……相乘完的結果再把它相加，最後會是 $0$。」（04:07–04:32）

- **運算方式**：取一個小型濾波器（filter / kernel / feature detector，圖中為 $3 \times 3$），在輸入影像（圖中為 $7 \times 7$）上滑動，每次對覆蓋到的局部區塊與濾波器做**逐元素相乘（element-wise multiplication）再全部相加**，結果填入輸出 **Feature Map** 的對應位置。
- 投影片英文第一點僅寫了 `Element-wise multiplication`，省略了「相加（summation）」步驟；講者在口頭講解中已明確補上「點對點的相乘，然後再相加」（04:11–04:14）。

📝 **補充公式與完整驗算（p.5 數值範例）：**

1. **2D CNN 卷積公式**（實務上不翻轉核矩陣，數學上稱為互相關 cross-correlation）：
   $$(I \ast K)(i, j) = \sum_{u=0}^{K_h - 1} \sum_{v=0}^{K_w - 1} I(i \cdot S + u,\; j \cdot S + v)\; K(u, v)$$
2. **輸出特徵圖尺寸公式**：給定輸入 $N \times N$、核大小 $K \times K$、補零（padding） $P$、步幅（stride） $S$：
   $$O = \left\lfloor \frac{N + 2P - K}{S} \right\rfloor + 1$$
   代入 p.5 數值（ $N=7, K=3, P=0, S=1$）： $O = \lfloor (7 + 0 - 3)/1 \rfloor + 1 = 5$，故輸出為 **$5 \times 5$** Feature Map。
3. **驗算 p.5 完整 $5 \times 5$ Feature Map**：
   將 p.5 圖中的 $7 \times 7$ Input Image 與 $3 \times 3$ Feature Detector 逐格計算（索引從 $0$ 起算）：
   - **左上角 $(0, 0)$**（講者示範）：
     $$\begin{bmatrix}0 & 0 & 0\\ 0 & 1 & 0\\ 0 & 0 & 0\end{bmatrix} \odot \begin{bmatrix}0 & 0 & 1\\ 1 & 0 & 0\\ 0 & 1 & 1\end{bmatrix} \implies \text{總和} = 0$$
   - **位置 $(0, 1)$**：左上區塊往右移一格，僅 $(1, 0)$ 位置 $1 \times 1 = 1 \implies 1$。
   - **正中央 $(2, 2)$**：覆蓋輸入第 $2\text{–}4$ 列、第 $2\text{–}4$ 行 $\begin{bmatrix}0 & 0 & 0\\ 0 & 1 & 0\\ 0 & 0 & 0\end{bmatrix}$，唯一非零的中心點對上核的中心 $0 \implies \text{總和} = \mathbf{0}$。
   - **最大值位置 $(3, 1)$**：覆蓋輸入第 $3\text{–}5$ 列、第 $1\text{–}3$ 行 $\begin{bmatrix}0 & 0 & 1\\ 1 & 0 & 0\\ 0 & 1 & 1\end{bmatrix}$，與核的 $4$ 個 $1$ 完全重合 $\implies \text{總和} = \mathbf{4}$（代表該局部圖樣與此偵測器最吻合！）。

   完整 $5 \times 5$ 輸出矩陣為：

   $$
   \text{Feature Map} = \begin{bmatrix}
   0 & 1 & 0 & 0 & 0 \\
   0 & 1 & 1 & 1 & 0 \\
   1 & 0 & \mathbf{0} & 2 & 1 \\
   1 & 4 & 2 & 1 & 0 \\
   0 & 0 & 1 & 2 & 1
   \end{bmatrix}
   $$
   > 注意：對照 p.7 圖中的 $5 \times 5$ Feature Map，其餘 24 格皆與上表完全一致，唯獨正中央 $(2, 2)$ 一格在 p.7 寫成 `1`（為原始網路教學圖的筆誤，詳見第 5 節說明）。

---

### 4.2 多組濾波器（Filter Bank）與特徵擷取（p.6）｜影片 04:40–05:36

![p.6 Convolution layer 多組濾波器](img/ml_face/p06.png)

> 講者：「實際上是我們剛剛提到的這個 feature detector，其實 feature detector 是我們可以去設計的……我們會有很多種 detector，就是會有很多不一樣的直的、斜的、橫的，那透過這樣的 convolution，我們就會有很多不一樣的 feature map。」（04:50–05:27）

- **多組濾波器（Filter Bank）**：同一張輸入影像可以同時與多種不同方向／形狀的濾波器（如偵測直線、橫線、斜線邊緣的濾波器）做卷積，進而產生多張各自凸顯不同局部特徵的 Feature Map。
- **從特徵圖進一步濃縮**：後續層會再對這些 Feature Map 做進一步的卷積與池化，將低階邊緣特徵組合成更高階的形狀與語意特徵。

📝 **觀念釐清（講者口頭比喻 vs. 投影片重點）：**
- 講者在 `04:54–05:17` 用「我們可以去設計一個抓直線特徵的 detector」來說明濾波器的直覺作用；這對應的是**傳統影像處理**（如手工設計 Sobel、Gabor filter）。
- 在**深度學習 CNN** 中，正如 p.6 黃色註解框所標示的 **`Model learn these filters itself in deep learning (CNN)`**，濾波器裡的權重數值並不是人工手寫，而是由模型在訓練過程中透過反向傳播（backpropagation）自動學習出來的。

---

## 5. 池化層 Pooling Layer（p.7）｜影片 05:40–07:16

![p.7 Pooling layer](img/ml_face/p07.png)

> 講者：「如果是 Max Pooling 的話，我們就是挑選裡面最大的那一個值，那像 0 1 0 1，那最大就是 1……如果是 Average Pooling 的話，我們就會把這裡面所有的值再取一個平均，那 0 1 0 1 看起來這邊應該會是 0.5。那其實做 pooling 的用意，其實我們是希望能夠把一張 feature map 把它壓縮，壓縮就是把它變得更小張……同時也把它的一些特徵給保留下來。」（06:07–07:04）

- **池化的核心目的**：對 Feature Map 進行**降採樣（壓縮尺寸）**，減少參數量與計算量、增加對微小平移的容忍度，同時盡量保留關鍵特徵不遺漏。
- **兩種常見池化方式比較**：

| 池化方式 | 運算規則 | 特性與優缺點（投影片重點） | 適用情境 |
|---|---|---|---|
| **Average Pooling**（平均池化） | 取視窗內所有數值的算術平均 | 平滑影像（smooths out the image），但**銳利特徵可能無法被凸顯**（sharp features may not be identified） | 需要保留整體區域平均強度資訊、背景分布平滑的任務 |
| **Max Pooling**（最大池化） | 取視窗內的最大值 | 挑選較亮的像素／最強的反應值（select the brighter pixels），能凸顯顯著邊緣與局部特徵 | **背景較暗、只關注亮部顯著特徵**的影像任務 |

- 實務上要選 Max Pooling 或 Average Pooling，需依具體任務（task）與文獻實驗調整（07:10–07:16）。

📝 **補充公式、尺寸差異與完整手算驗算（p.7 範例）：**

1. **公式（以 $k \times k$ 視窗為例）**：
   $$\text{MaxPool}(R) = \max_{(u,v) \in R} x_{u,v}, \qquad \text{AvgPool}(R) = \frac{1}{\lvert R \rvert} \sum_{(u,v) \in R} x_{u,v}$$
2. **為何 $5 \times 5$ 特徵圖做 $2 \times 2$ 池化，投影片輸出畫成 $3 \times 3$？**
   - 若步幅 $S=2$ 且**不補零（標準 floor 模式）**，輸出尺寸為 $\lfloor (5 - 2)/2 \rfloor + 1 = \mathbf{2}$，應得 **$2 \times 2$**（最右行與最下列會被捨棄）。
   - 投影片畫出 **$3 \times 3$**，代表採用了**右側與底側各補 1 格零（等同變成 $6 \times 6$）**或 **`ceil_mode=True`**（ $\lceil (5 - 2)/2 \rceil + 1 = \mathbf{3}$），讓邊界殘餘的 $2 \times 1$、 $1 \times 2$、 $1 \times 1$ 區塊也被納入計算。
3. **依 p.7 所給 $5 \times 5$ Feature Map 完整驗算（ $2 \times 2$ 視窗、 $S=2$）**：
   - **左上角區塊** $\begin{bmatrix}0 & 1\\ 0 & 1\end{bmatrix}$：Max $= 1$，Avg $= (0+1+0+1)/4 = 0.5$（與講者口算完全相符）。
   - **標準無補零（ $2 \times 2$ 輸出）**：
     $$\text{MaxPool}_{2\times 2} = \begin{bmatrix}1 & 1\\ 4 & 2\end{bmatrix}, \qquad \text{AvgPool}_{2\times 2} = \begin{bmatrix}0.5 & 0.5\\ 1.5 & 1.5\end{bmatrix}$$
   - **對應投影片 $3 \times 3$ 網格（右側與底側補零 / `ceil_mode`）**：
     - **Max Pooling**（因元素皆非負，補零與 `ceil_mode` 結果完全相同）：
       $$\text{MaxPool}_{3\times 3} = \begin{bmatrix}1 & 1 & 0\\ 4 & 2 & 1\\ 0 & 2 & 1\end{bmatrix}$$
     - **Average Pooling**：
       - 若採 **補零成 $6 \times 6$ 再一律除以 $4$**： $\begin{bmatrix}0.5 & 0.5 & 0\\ 1.5 & 1.5 & 0.25\\ 0 & 0.75 & 0.25\end{bmatrix}$
       - 若採 **`ceil_mode`（邊界區塊僅除以實際格子數）**： $\begin{bmatrix}0.5 & 0.5 & 0\\ 1.5 & 1.5 & 0.5\\ 0 & 1.5 & 1\end{bmatrix}$
4. **與 p.5 的 1 格差異註記**：若改用 p.5 正確卷積結果（中心 $(2,2)=0$ 而非 p.7 圖中的 `1`），區塊 $(1,1)$ 由 $\begin{bmatrix}1 & 2\\ 2 & 1\end{bmatrix}$ 變為 $\begin{bmatrix}0 & 2\\ 2 & 1\end{bmatrix}$，**Max Pooling 仍為 $2$ 不變**，但 Average Pooling 的該格會由 $1.5$ 變為 $1.25$。

---

## 6. CNN 相關應用（p.8）｜影片 07:22–07:55

![p.8 CNN 相關應用](img/ml_face/p08.png)

> 講者：「當然我們還是會針對不同的 task，可能 CNN 會做一些延伸，或是去改變它的一些架構，但基本上它的出發點都是跟 CNN 有關的。」（07:46–07:55）

| 英文名稱（投影片） | 中文說明 | 任務簡述 |
|---|---|---|
| **Depth Estimation** | 深度估計 | 從單張（或雙目）RGB 影像預測每個像素離鏡頭的距離深度圖 |
| **Semantic segmentation** | 語意分割 | 對影像中**每一個像素**進行類別標註（如道路、車輛、行人、建築） |
| **Detection & Classification** | 物件偵測與分類 | 以邊界框（bounding box）定位多個物體並辨識其類別（如 `car`、`truck`、`traffic light`） |
| **Image retrieval** | 影像檢索 | 依輸入圖片特徵在資料庫中搜尋外觀或語意最相似的圖片 |
| **Human pose estimation** | 人體姿態估計 | 偵測人體關節關鍵點（圖中標示 0–17 號關節）並連接骨架 |
| **Image caption** | 影像描述生成 | 輸入圖片後自動生成自然語言敘述（圖例：*"A white teddy bear sitting in the grass"*） |

📝 **口誤小註記**：講者在 `07:41` 口頭稱第五項為「3D 的 Pose」，而投影片圖示實際呈現的是 2D 平面 18 關鍵點的人體骨架估計（另外講者在影片中未唸到第六項 `image caption`）。

---

## 7. 人臉辨識完整流程與相似度比對（p.9）｜影片 08:00–10:42

![p.9 人臉辨識流程](img/ml_face/p09.png)

> 講者：「實際上在做人臉辨識的時候，我們會有三個步驟：第一個步驟是 Face Detection，第二個步驟是 Alignment，第三個步驟才是剛剛所提到的 Feature Extraction。」（08:25–08:36）
> 講者：「最簡單的方法就是我們去算一些 similarity，你可能可以用一些 L1 norm、L2 norm 或是這邊提到的 Cosine Similarity 都可以。假設它今天的 Cosine Similarity 可能是 0.99，那就代表這兩個人非常的相像；那假設它可能是 Cosine Similarity 只有 0.5，那代表這兩個人就可能不會是同一個人。那實際上這個 similarity 的數值要怎麼定，就是會根據你的模型，然後根據你訓練的時候去自己定義的。」（10:11–10:42）

### 7.1 三大核心步驟

1. **Face Detection（人臉偵測）**
   - 場景照片中常包含複雜背景或多張人臉，必須先將每張人臉準確框選並裁切出來，才能避免背景雜訊干擾後續特徵擷取（08:40–09:05）。
2. **Face Alignment（人臉對齊）**
   - 拍照時常因頭部傾斜或拍攝角度造成眼睛、五官不正；透過對齊動作將人臉校正至較正向面對鏡頭的姿態，可顯著提升特徵擷取的一致性與準確度（09:11–09:50）。
3. **Feature Extraction（特徵擷取）**
   - 將前處理完成的人臉輸入預訓練的深度 CNN 模型（圖中以 **VGG-FACE** 為例），擷取全連接層輸出（圖中為 **`fc7 feature`，維度 4096**）作為該人臉的一維特徵向量（08:12–08:22、09:53–09:56）。

### 7.2 訓練階段與測試階段（對照圖示）

- **TRAINING STAGE**：以人臉資料集（圖中為 `CASIA-WebFace`）搭配不同前處理方式（Original、2D aligned 等）訓練 **VGG-FACE** CNN 模型。
- **TESTING STAGE**：將測試人臉通過 VGG-FACE 抽取 `fc7`（4096 維）特徵向量，與資料庫（圖中為 `PaSC frames`）中各張已知人臉的特徵向量計算 **Cosine Similarity**，選出最相似且高於門檻值（threshold）者作為辨識結果。

### 7.3 📝 相似度與距離公式整理及算例驗算

設兩張人臉的特徵向量分別為 $\mathbf{u} = (u_1, \dots, u_d)$ 與 $\mathbf{v} = (v_1, \dots, v_d) \in \mathbb{R}^d$：

| 度量名稱 | 數學公式 | 值域與判別方向 | 尺度不變性 |
|---|---|---|---|
| **Cosine Similarity**（餘弦相似度） | $\displaystyle \cos(\mathbf{u}, \mathbf{v}) = \frac{\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert_2 \,\lVert \mathbf{v} \rVert_2} = \frac{\sum_{i=1}^d u_i v_i}{\sqrt{\sum u_i^2}\sqrt{\sum v_i^2}}$ | $[-1, 1]$，**越接近 $1$ 越相似**（同方向） | **有**（只看向量夾角，不受等比例縮放影響） |
| **$L_1$ 距離**（曼哈頓距離） | $\displaystyle d_{L_1}(\mathbf{u}, \mathbf{v}) = \lVert \mathbf{u} - \mathbf{v} \rVert_1 = \sum_{i=1}^d \lvert u_i - v_i \rvert$ | $[0, \infty)$，**越接近 $0$ 越相似** | 無 |
| **$L_2$ 距離**（歐氏距離） | $\displaystyle d_{L_2}(\mathbf{u}, \mathbf{v}) = \lVert \mathbf{u} - \mathbf{v} \rVert_2 = \sqrt{\sum_{i=1}^d (u_i - v_i)^2}$ | $[0, \infty)$，**越接近 $0$ 越相似** | 無（但若先做 $L_2$ 正規化後則與餘弦相似度單調等價） |

> 📝 **單位向量上的等價關係推導**：若特徵向量皆先做 $L_2$ 正規化（ $\hat{\mathbf{u}} = \mathbf{u}/\lVert \mathbf{u}\rVert_2$， $\hat{\mathbf{v}} = \mathbf{v}/\lVert \mathbf{v}\rVert_2$），則：
> $$\lVert \hat{\mathbf{u}} - \hat{\mathbf{v}} \rVert_2^2 = \lVert \hat{\mathbf{u}} \rVert_2^2 + \lVert \hat{\mathbf{v}} \rVert_2^2 - 2\,\hat{\mathbf{u}}\cdot \hat{\mathbf{v}} = 2\bigl(1 - \cos(\mathbf{u}, \mathbf{v})\bigr)$$
> 因此在單位超球面上，**最小化 $L_2$ 距離與最大化 Cosine Similarity 完全等價**。

**📝 驗算算例（比較同人、尺度縮放同人、不同人）：**

假設查詢人臉特徵為 $\mathbf{q} = (2, 3, 6)$（ $\lVert \mathbf{q} \rVert_2 = \sqrt{4+9+36} = 7$），資料庫中有三個候選特徵向量，設定餘弦相似度門檻 $\tau = 0.90$：

| 比對對象 | 向量 $\mathbf{v}$ | $\lVert \mathbf{v} \rVert_2$ | 內積 $\mathbf{q}\cdot\mathbf{v}$ | Cosine Similarity | $L_1$ 距離 | $L_2$ 距離 | 依 Cosine 門檻 $0.90$ 判定 |
|---|---|---|---|---|---|---|---|
| 同一人（同尺度） | $\mathbf{s} = (3, 2, 6)$ | $7$ | $48$ | $48/49 \approx \mathbf{0.9796}$ | $2$ | $\sqrt{2} \approx 1.4142$ | **同一人** |
| 同一人（長度放大 2 倍） | $2\mathbf{s} = (6, 4, 12)$ | $14$ | $96$ | $96/98 = 48/49 \approx \mathbf{0.9796}$ | $11$ | $\sqrt{53} \approx 7.2801$ | **同一人** |
| 不同人 | $\mathbf{d} = (6, 3, 2)$ | $7$ | $33$ | $33/49 \approx \mathbf{0.6735}$ | $8$ | $\sqrt{32} \approx 5.6569$ | **不同人** |

- **算例重點**：當特徵向量大小（norm）受到倍率縮放時（比較 $2\mathbf{s}$ 與 $\mathbf{d}$），未正規化的 $L_1$（ $11 > 8$）與 $L_2$（ $7.28 > 5.66$）會誤判 $2\mathbf{s}$ 比不同人還遠，而 **Cosine Similarity 維持完全不變（ $0.9796$）**，正確識別為同一人。

---

## 8. Dlib 套件與 68 個臉部特徵點（p.10）｜影片 10:49–12:09

> 講者：「它（Dlib）其實是一個有關 Machine Learning 以及 Image Recognition 的 library，它除了人臉辨識，我記得還有一些物件偵測的一些 library。那它主要是說，它可以幫助我們去把人臉的 68 個 feature points 抓出來……最簡單的 alignment 就是我們可以透過這個 68 個 feature，去把人的眼睛的位置給抓出來，我們可以把這個眼睛的位置把它轉成水平的，這個就是一個最簡單的 alignment。」（11:22–12:02）

- **Dlib 簡介**：成熟的機器學習與影像辨識函式庫（底層以 C++ 實作），包含人臉偵測、特徵點定位、人臉辨識與物件偵測等模組。
- **68 個臉部特徵點（68 Facial Landmarks）**：
  - 涵蓋眉毛、眼睛、鼻子、嘴巴與下巴臉部輪廓（13:50–13:54）。
  - 投影片講者備忘稿註明：`Landmark_68 : Ensemble of Regression Trees`（即 Kazemi & Sullivan, CVPR 2014 提出的迴歸樹集成演算法，速度極快）。
- **利用雙眼位置做簡易 Face Alignment**：從 68 點中取出左眼與右眼座標，將雙眼連線旋轉成**水平**，即可完成最基礎的 2D 人臉對齊。
- **官方資源**：
  - Dlib 官網：`http://dlib.net`
  - 預訓練模型下載：`http://dlib.net/files/`

📝 **補充公式與算例：雙眼水平旋轉對齊（2D Face Alignment）**

在影像座標系（ $x$ 向右、 $y$ 向下）中，設左眼中心座標為 $(x_L, y_L)$、右眼中心座標為 $(x_R, y_R)$，兩眼連線與水平軸的夾角為：
$$\theta = \operatorname{atan2}(y_R - y_L,\; x_R - x_L)$$
- **範例**：若左眼位於 $(100, 120)$、右眼位於 $(180, 140)$，則 $\Delta x = 80$、 $\Delta y = 20$，傾斜角 $\theta = \operatorname{atan2}(20, 80) \approx 0.2450\text{ rad} \approx \mathbf{14.04^\circ}$（右眼較低，代表頭部順時針傾斜約 $14.04^\circ$）。以雙眼中點 $(140, 130)$ 為中心逆時針旋轉 $14.04^\circ$ 即可將雙眼拉平。

---

## 9. Python 實作 Demo 與遷移學習（p.11）｜影片 12:13–16:23

> 講者：「其實剛剛提到的 Dlib，它其實背後是用 C++ 去寫的，那有另外一個套件就是 `face_recognition`，它其實是在使用 Python 上會更方便，那它基本上其實也是去呼叫 Dlib 啦。」（12:40–12:59）
> 講者：「Dlib 跟 `face_recognition` 在把圖片轉換成一維向量的時候，它是把它表示成用 128 維的向量去做表示。」（15:13–15:20）
> 講者：「假設想分辨他可能是亞洲人或是歐洲人的話，其實我們就不必要重新 train 一個模型，我們可能去訓練一個 classifier 就好。那我這邊是用 sklearn 的 MLPClassifier 為例，就是我們將我們的圖片全部都轉換成一個 128 維的向量當作 input，以及自己是亞洲人或歐洲人自己去標註，就可以去訓練。」（15:39–16:13）

*(註：p.11 投影片畫面僅顯示 `DEMO` 字樣，影片中講者直接切換至程式碼編輯器與執行結果畫面進行示範，以下依逐字稿整理完整實作內容。)*

### 9.1 使用套件與角色分工（12:21–13:02）

| 套件 | 角色與說明 |
|---|---|
| `dlib` | 核心機器學習與影像辨識函式庫（C++ 底層），提供人臉偵測、68 點預測與 128 維特徵模型 |
| `cv2`（OpenCV） | 讀取圖片與儲存輸出圖片 |
| `face_recognition` | 封裝 `dlib` 的 Python 高階套件，語法更直觀易用（底層仍呼叫 `dlib`） |

### 9.2 程式碼對應人臉辨識三步驟（13:08–13:34、15:09–15:20）

1. **Detector（人臉偵測器）**：定位影像中的人臉邊界框。
2. **Predictor（68 特徵點預測器）**：預測眉毛、眼睛、鼻子、嘴巴與臉部輪廓共 68 個特徵點，可用雙眼位置做簡易對齊（13:50–14:01）。
3. **Face Recognition Model（CNN 模型）**：透過 `get_128_descriptor` 類函式將人臉轉成 **128 維一維特徵向量**。

### 9.3 相似度比對實測結果（14:08–15:01）

講者載入四張圖片（以金城武為基準照片），計算兩兩特徵向量的 Cosine Similarity，設定判定門檻（threshold）約為 **$0.9$**：

| 比對組合 | Cosine Similarity 實測值 | 與門檻（約 $0.9$）比較 | 系統判定 |
|---|---|---|---|
| 金城武（基準照）vs. 金城武（近期相像照） | **$0.95$** | $0.95 \ge 0.9$ | **同一人** |
| 金城武（基準照）vs. 金城武（較早期照片） | 數值下降，但仍 $> 0.9$ | 高於門檻 | **同一人** |
| 金城武（基準照）vs. 另一位長相近似者\* | **$0.86$** | $0.86 < 0.9$ | **不同人** |

*\*註：逐字稿 `14:55` 記為「金3金乘5」，疑為口語提及「金山金城武」等對照人物（因影片畫面未附，僅能就逐字稿語意推測）。*

### 9.4 延伸實作：以預訓練 128 維向量訓練屬性分類器（15:29–16:23）

- **核心概念（遷移學習 / 特徵萃取）**：若想做新的分類任務（例如分辨「亞洲人」或「歐洲人」），**不必**從頭重新訓練 VGG-FACE 或大型 CNN 主幹網路。
- **作法**：
  1. 用現成人臉 CNN（如 Dlib 模型）把每張訓練人臉轉成 **128 維特徵向量**作為輸入特徵 $X$。
  2. 自行標註類別標籤 $y$（例如 `0 = 亞洲人`、`1 = 歐洲人`）。
  3. 僅在後端接一個輕量分類器訓練即可——講者採用 scikit-learn 的 **`MLPClassifier`**（多層感知器分類器；逐字稿 `15:51` 誤轉為「SK 的 NLP Classifier」）。

📝 **補充比較與參考程式骨架：**

1. **投影片中兩套預訓練模型特徵維度比較**：

| 模型 | 出現位置 | 特徵層與維度 | 備註 |
|---|---|---|---|
| **VGG-FACE** | p.9 | `fc7` 層，**4096 維** | 較早期的深度 VGG 架構，特徵向量維度較高 |
| **Dlib Face Recognition** | p.11 Demo | ResNet 輸出，**128 維** | 維度緊湊（僅 VGG-FACE 的 $1/32$），計算與儲存效率更高 |

2. **依逐字稿流程整理之 Python 參考骨架**（📝 非影片逐字抄錄，供複習程式結構用）：

```python
import cv2
import dlib
import numpy as np
from sklearn.neural_network import MLPClassifier

# Step 1–3: 載入偵測器、68 點預測器、128 維人臉辨識模型
detector = dlib.get_frontal_face_detector()
predictor = dlib.shape_predictor("shape_predictor_68_face_landmarks.dat")
facerec = dlib.face_recognition_model_v1("dlib_face_recognition_resnet_model_v1.dat")

def get_128_descriptor(img_path):
    img = cv2.cvtColor(cv2.imread(img_path), cv2.COLOR_BGR2RGB)
    face = detector(img, 1)[0]              # Step 1: Face detection
    shape = predictor(img, face)            # Step 2: 68 landmarks (可用於對齊)
    desc = facerec.compute_face_descriptor(img, shape)  # Step 3: 128-d vector
    return np.array(desc)

# Cosine Similarity 比對
def cosine_sim(u, v):
    return float(np.dot(u, v) / (np.linalg.norm(u) * np.linalg.norm(v)))

# 延伸：以 128 維向量訓練下游屬性分類器（如亞洲人 vs. 歐洲人）
# clf = MLPClassifier(hidden_layer_sizes=(64,), max_iter=500)
# clf.fit(X_128d, y_labels)
```

---

## 10. 更多人臉辨識延伸應用（p.12）🔇｜影片未逐條切頁講解

*(註：影片從 p.11 Demo 的「亞洲人／歐洲人屬性分類」直接跳至 p.13 Reference，未逐頁講解 p.12 的五項應用，以下補齊各項定義與差異。)*

📝 **五種延伸應用比較表：**

| 應用名稱（投影片） | 中文名稱 | 任務模式 | 核心做法與典型範例 |
|---|---|---|---|
| **Face Verification** | 人臉驗證 | **1 對 1（1:1）** | 判斷兩張人臉是否為同一人（比較單對向量的相似度是否大於門檻）；例：手機 Face ID 解鎖、通關證件核對 |
| **Face Cluster** | 人臉分群 | **非監督式分群** | 沒有預先姓名標籤，將所有 128 維特徵向量以分群演算法（如 K-means、層次分群、Chinese Whispers）聚成不同人物群組；例：手機相簿自動依人物分類 |
| **Face Search** | 人臉搜尋／辨識（Identification） | **1 對多（1:N）** | 給定一張查詢人臉，在大型資料庫中找出最相似的 Top-1 或 Top-K 候選人；例：員工門禁刷臉簽到、尋人系統 |
| **Face Tracking** | 人臉追蹤 | **跨影格時序關聯** | 在連續影片影格中追蹤同一張人臉的移動軌跡，常結合偵測與特徵相似度以維持 ID 一致性；例：即時直播特效、監控追蹤 |
| **Face attribute classification** | 人臉屬性分類 | **監督式多屬性分類** | 以人臉特徵向量預測性別、年齡、種族、情緒表情、是否戴眼鏡／口罩等屬性（即第 9.4 節 `MLPClassifier` 亞洲人／歐洲人分類範例） |

---

## 11. 參考資料（p.13）｜影片 16:28–16:48

> 講者：「像如果大家有興趣的話，也可以去看一下比較著名的像 FaceNet 或是一些其他的 paper。那如果覺得那個可能太難的話，就是可以看這些實際的 code 是怎麼執行的就可以了。」（16:32–16:43）

- `https://github.com/wondonghyeon/face-classification` — 📝 人臉特徵分類實作範例專案。
- `https://github.com/ageitgey/face_recognition/` — 📝 Adam Geitgey 維護的知名 Python `face_recognition` 套件（底層呼叫 Dlib，亦為 p.3 示範圖來源）。
- `http://dlib.net` — Dlib 官方網站與預訓練模型。
- *"FaceNet: A Unified Embedding for Face Recognition and Clustering"* — 📝 Schroff et al., CVPR 2015（提出以 **Triplet Loss** 直接學習 128 維歐氏空間嵌入向量，使同人距離近、不同人距離遠）。
- `https://github.com/davidsandberg/facenet` — 📝 David Sandberg 的 TensorFlow 版 FaceNet 開源實作。
- *"Deep Face Recognition"* — 📝 Parkhi et al., BMVC 2015（即 p.9 所使用的 **VGG-FACE** 原論文）。
