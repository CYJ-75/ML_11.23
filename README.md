# ML_11.23
# 糖尿病一年後病程指標迴歸（Linear Regression vs. ANN）

以 `scikit-learn` Diabetes 資料集（n = 442）比較線性迴歸與單隱藏層類神經網路（`nnet`，線性輸出）在連續型病程進展預測上的表現，並透過 60 / 20 / 20 切分進行架構選擇與防洩漏評估。

## 資料與前處理
* 樣本與特徵：442 筆、10 個預測變數（`age`、`sex`、`bmi`、`bp`、`s1`–`s6`），目標變數為 `progression`
* 資料切分：60% 訓練集、20% 驗證集、20% 測試集（`set.seed(20261025)`）
* 防洩漏縮放：特徵與目標變數的標準化參數皆僅由訓練集估計；完成架構選擇後，以訓練集＋驗證集重新擬合最終模型並僅評估測試集一次

## 檔案與輸出結構
* 主程式（R / `nnet`）：執行資料切分、驗證集架構搜尋、最終模型訓練、圖表與模型儲存（`Results_糖尿病迴歸/`）
* `01_ann_validation_model_selection.csv`：隱藏層節點數（3、6、10）驗證集 RMSE 比較
* `02_heldout_test_metrics.csv`：測試集 RMSE、MAE、Test_R2
* `03_test_predictions.csv`：測試集實際值與兩模型預測值
* `04_observed_vs_predicted.png`：預測值 vs. 實際值對照圖
* `05_residuals.png`：殘差圖
* `06_models.rds`、`00_結果摘要.txt`：保存模型物件與文字摘要

## 驗證集架構選擇（ANN）
| Hidden_Units | Validation_RMSE |
| :---: | :---: |
| 3 | 52.65467 |
| 6 | 65.50967 |
| 10 | 81.91700 |

* 選定架構：隱藏層節點數 **3**（`decay = 0.01`、`maxit = 900`、`linout = TRUE`）

## 最終測試集效能比較
| Model | RMSE | MAE | Test_R2 |
| :--- | :---: | :---: | :---: |
| Linear Regression | 55.97052 | 47.36943 | 0.52650 |
| ANN | 59.52852 | 48.12356 | 0.46438 |

## 關鍵重點
* 在此切分與超參數設定下，ANN 隨隱藏層節點增加出現明顯驗證誤差上升（過擬合傾向），最終測試集表現由 Linear Regression 勝出。
* 聲明：僅供統計建模教學使用，不作臨床預測或醫療判斷。
