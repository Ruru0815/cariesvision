# CariesVision ｜ 齲齒影像分析

[開啟線上展示](https://ruru0815.github.io/cariesvision/) · [實驗結果](https://ruru0815.github.io/cariesvision/#results) · [研究方法](https://ruru0815.github.io/cariesvision/#method)

非商業課堂實作。這個網站可在手機或電腦瀏覽器中執行，展示牙科 X 光影像的自動定位、ViT 局部分類與 LIME 視覺解釋。

## 如何操作

1. 按「使用範例」，選一張咬翼片或全口環景片。也可以匯入已去識別、未畫記號的灰階 JPG、PNG 或 WebP 影像，檔案上限 20 MB。
2. 按「開始分析」。選取候選位置可查看局部影像和 LIME 色塊。內建範例另提供參考標註對照。
3. 「實驗結果」顯示整批測試資料的指標、ViT 與 CNN 比較、誤判及漏判案例。可匯出 CSV。

環景片支援寬高比 0.90 至 2.70。接近正方形的影像通過灰階、紋理與邊緣檢查後，系統會按原比例縮放並使用環景片模型。窄幅影像的定位準確度尚未驗證。

影像分析在瀏覽器內執行。網站不會將選取的影像傳到伺服器。匯出的 PNG 含原片，請妥善保管。請勿在公開儲存庫或議題中張貼個人影像。

**僅供課堂教學。模型可能誤判及漏判，無法用於醫療診斷。** 環景片只搜尋中央牙弓區。框線提示候選位置，LIME 解釋分類分數，兩者均無法確定病灶邊界。

## 實驗範圍

全片定位和整張彩色近照分類使用不同資料與評估方式。以 PanoraDent 的 189 張測試片做定位評估，命中 70 個標註，共 186 個標註，精確率 34.7%，召回率 37.6%。在另 23 張 Dental OPG 測試片上，參考標註主要涵蓋整顆牙，精確率 15.9%，召回率 38.5%。瀏覽器縮放可能影響結果。

[論文重現實驗](https://doi.org/10.1109/AI-SI66213.2025.11341353)採用 [teethdecay](https://www.kaggle.com/datasets/snginh/teethdecay) 候選資料集與 [Google ViT-B/16](https://huggingface.co/google/vit-base-patch16-224) 的固定編碼器。原論文的完整檔案清單及切分方式未獲確認，屬於部分重現。按影像切分的 252 張測試照中，ViT 正確率 88.9%，CNN 正確率 82.9%。同一原圖可能有不同版本同時出現在訓練及測試組。其他切分的結果也可在頁面中查看。

公開版保留已計算的近照實驗結果與 LIME 色塊，未附近照原圖。持有對應版本資料的使用者可以在「實驗結果」按「載入近照」，選擇原始 teethdecay.zip 或課堂範例檔。重新整理即移除本機載入的近照。

## 資料來源及授權

- Kybic、Tichý、Kunt（2023），[Dental caries in bitewing radiographs，V1](https://doi.org/10.17632/4fbdxs7s7w.1)，[CC BY-NC 3.0](https://creativecommons.org/licenses/by-nc/3.0/)。非商業教學使用，包含咬翼片範例、裁切區域、標記整合、模型訓練及視覺疊圖。
- Kohinoor 等人（2026），[PanoraDent，V1](https://doi.org/10.17632/2w8ppb94s4.1)，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。包含兩張環景片範例，另做縮放、灰階處理、訓練及標註對照。
- Rahman 等人（2024），[Dental OPG XRAY Dataset，V4](https://doi.org/10.17632/c4hhrkxytw.4)，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。使用配對成功的原片及齲齒標註進行縮放、共同訓練與評估。
- 方法參考 [Vision Transformer](https://arxiv.org/abs/2010.11929) 與 [LIME](https://arxiv.org/abs/1602.04938)。

此儲存庫提供靜態展示版本。下載 index.html 後可離線開啟，模型參數和 X 光範例已內嵌。
