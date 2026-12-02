# AI 變異判讀實作（Google Colab）

給**醫學生**的 AI 生物資訊入門實作：不需要自己寫程式，只要在 Google Colab 一格一格執行，改改最上方的參數（變異、蛋白質編號、序列、組織／細胞條件），就能親手操作目前最常被討論的 AI 變異判讀工具，並看到它們的輸出、限制與彼此是否一致。

課程是「AI 生物資訊技術臨床運用」（兩小時）的實作部分，重點不在於哪個模型最準，而是讓學生看到：**這些分數從哪裡來、怎麼算、能不能相信**。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Po-yuLin/MedicalAICourse_GeneticVariantClassification/blob/main/notebooks/AI_variant_classification.ipynb)　← 開啟後請先「檔案 → 在雲端硬碟中儲存副本」

---

## 關於這個專案的製作方式（AI 使用聲明）

**本專案的所有內容，是由 Claude Sonnet 5.5（Anthropic 開發的 AI 模型）實際動手完成的**，包括：

- Jupyter notebook 的全部程式碼（資料查詢、評分函式、3D 結構與熱圖繪製、API 呼叫與錯誤處理）
- notebook 內所有教學說明文字與版面
- 本 README

**作者（講師）只負責提出課程設計與需求，並在多輪對話中給予修改意見**，沒有自行撰寫程式。

因此請特別留意：

- 內容由 AI 產生，**可能含有錯誤**；使用前請自行在你的環境完整跑過一次。
- 作者撰寫時**無法實際測試**第 3 節的 GPU 運算（ESM1b）與第 4 節的 AlphaGenome API 呼叫（包含 4B 的 AlphaGenome 2）；其餘部分是在模擬網路回應的環境下測試。AlphaGenome 的函式名稱與 condition 編號可能隨 SDK 版本改變。

---

## 課程結構

| 節 | 工具 | 你輸入什麼 | 你會看到什麼 | 環境 | 需要 API key |
|---|---|---|---|---|---|
| 0 | 環境與共用工具 | — | 安裝套件、檢查各服務是否正常 | CPU | 否 |
| 1 | Ensembl VEP、myvariant.info | 一個變異（rsID 或 hg38 座標） | ClinVar、族群頻率、SIFT／PolyPhen／REVEL／AlphaMissense 並排的「變異護照」 | CPU | 否 |
| 2 | AlphaFold DB + AlphaMissense | UniProt 編號 | 3D 結構（依致病性或 pLDDT 上色）、20×L 熱圖 | CPU | 否 |
| 3 | ESM1b（本機運算） | 蛋白質序列 + 變異 | 每個替換的 LLR 分數、與 AlphaMissense 對照、打亂序列對照 | **T4 GPU** | 否 |
| 4 | AlphaGenome | 染色體位置、ref/alt、組織 | REF 與 ALT 的預測軌跡 | CPU | 是（免費、非商業） |
| 4B | AlphaGenome 2 | 同上，加上細胞條件（condition） | 同一個變異在不同細胞類型的預測 | CPU | 是 |
| 5 | 收尾 | — | 「查資料」與「自己跑模型」的差別、常見問題、引用 | — | — |

教學上的幾個設計：

- **每一節一個模型**，從「查預先算好的資料」（第 1、2 節）到「自己在 GPU 上跑模型」（第 3 節）再到「呼叫雲端 API」（第 4 節），讓學生分得清這三種用法。
- **可以改輸入**：每一格最上方的參數（變異、UniProt 編號、序列、組織）都可以直接修改。
- **有對照組**：ESM1b 與 AlphaMissense 互相對照；打亂序列對照則檢查模型是真的「讀懂」序列，還是只是在猜。
- **有重試與快取**：公開服務偶爾限速，程式已加入重試；講師可匯出快取檔，避免上課時被限速。

## 環境需求

- 設計給 **Google Colab**。第 3 節需要 `Runtime → Change runtime type → T4 GPU`，其他節用 CPU 即可。
- 第 4 節需要 AlphaGenome API key：到 <https://www.alphagenomedocs.com> 申請，存進 Colab 左側 🔑 **Secrets**，名稱 `ALPHAGENOME_API_KEY`，並開啟 Notebook access。
- 第一次載入 ESM1b 需下載約 2.6 GB，要幾分鐘。

## 資料夾

```
notebooks/   AI_variant_classification.ipynb（學生與老師共用同一份）
LICENSE      GPL-3.0
```

## 給想使用這份教材的老師

### 上課前
1. 把整個資料夾放到你自己的 GitHub repo，並把 README 與 notebook 開頭 Colab 按鈕網址裡的 `<你的GitHub帳號>/<repo名稱>` 換成你的。
2. **用學生會用的帳號，在真實 Colab 完整跑一次**，尤其是第 3 節（GPU）與第 4 節（API）。
3. 課前一天跑 0-3「上課前檢查」，確認各服務正常；必要時匯出 `cache.zip` 給學生還原，避免現場被限速。
4. 請學生**課前**先申請好 AlphaGenome API key；API 會限速，建議每人一次只跑一個變異。

### 投影
- 建議把瀏覽器放大到 150%（`Ctrl` ＋ `+`）。Markdown 說明文字與程式碼的字體 notebook 無法放大，請用瀏覽器縮放，或到 Colab「工具 → 設定 → 編輯器」調整程式碼字體。

## 重要限制與使用條款

- 這些工具**僅供研究與學習，不可用於臨床決策**。AlphaGenome 的使用條款也明確這樣規定。
- **請不要輸入真實病人的變異**：輸入會送到第三方公開服務（Ensembl、myvariant.info、AlphaGenome 等）。練習請用公開的範例變異。
- 各資料庫與模型的授權與使用條款不同（例如 REVEL、AlphaGenome 僅限非商業；AlphaMissense 分數請見 AlphaFold DB 的說明），商業或臨床用途前請逐一確認。
- 座標必須是 **GRCh38／hg38**；蛋白質位置請用 **UniProt 標準異構體**的編號（1 起算）。

## 授權

- **程式碼**採用本 repo 的 **GPL-3.0** 授權。
- **資料與模型**不包含在上述授權內，仍受各自來源的條款約束（Ensembl、UniProt、AlphaFold DB、myvariant.info、ClinVar、gnomAD、AlphaGenome 等）。

## 引用與回饋

使用或改作這份教材時，請引用 notebook 第 5 節列出的原始論文與資料來源，並建議標註本專案由 Claude Sonnet 5.5 協助製作。發現錯誤或有改進建議，歡迎開 Issue。
