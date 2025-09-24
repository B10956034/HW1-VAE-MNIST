# HW1-VAE-MNIST

作業目標： 
  ● 理解並實作變分自編碼器（VAE）的結構與訓練流程 
  ● 使用 PyTorch 框架建構模型 
  ● 利用 MNIST 手寫數字資料集進行訓練與測試 
  ● 觀察模型對手寫數字的重建效果 
  
作業內容： 
1. 資料準備 
  ○ 使用 MNIST 資料集作為輸入資料 
  ○ https://github.com/fgnt/mnist 
  ○ 需包含四個必要檔案： 
    ■ train-images-idx3-ubyte.gz 
    ■ train-labels-idx1-ubyte.gz 
    ■ t10k-images-idx3-ubyte.gz 
    ■ t10k-labels-idx1-ubyte.gz 
2. 模型設計 
  ○ Encoder 將輸入 28x28 圖像（展平為784維向量）轉換為潛在空間的均值（mu）
與對數方差（logvar） 
  ○ 使用 reparameterization trick 產生潛在變數 z 
  ○ Decoder 將 z 解碼回圖像空間，重建輸入圖像 
3. 訓練設定 
  ○ 使用 Adam 優化器 
4. 輸出結果 
  ○ 訓練過程中每個 epoch 顯示平均損失 
  ○ 訓練完成後，將測試集的部分圖像與重建結果以圖形方式顯示或存檔

注意事項： 
  ● MNIST 資料集可以手動下載，避免自動下載失敗問題 
  ● 遇到 OpenMP 警告可用環境變數 KMP_DUPLICATE_LIB_OK=TRUE 解決 
  ● 建議在有 GUI 的環境下執行以方便圖形顯示，或改成存檔模式
