# **建立兩版本**
```
.cache/
│
├── hawkeye_xgb_model_V1.pkl
├── hawkeye_xgb_model_V2_TimeBucket.pkl
│
├── 特徵工程完成後中繼資料_V1.pkl
├── 特徵工程完成後中繼資料_V2_TimeBucket.pkl
│
├── hawkeye_feature_importance_V1.csv
└── hawkeye_feature_importance_V2_TimeBucket.csv
```

# **新增特徵欄位所放位置**
```
│
├── 開始特徵工程.py
│
└── packages/
    └── bok-hawkeye-lib/
        └── src/
            └── bok_hawkeye_lib/
                └── core/
                    └── feature_engineering/
                        ├── feature_engineering.py
                        ├── Time_bucket.py       ← 新增
                        ├── Flow.py
                        ├── Session.py
                        └── ...
```
# **流程順序**
```
原始交易資料 CSV
        ↓
開始資料前處理.py
        ↓
開始特徵工程.py
        ↓
產生 Time_bucket
        ↓
特徵工程完成後中繼資料.pkl
        ↓
train_fraud_model_validation.py
        ↓
模型訓練與評估
```


# **整體專案架構**


```
workspace/
│
├── .cache/
│   ├── hawkeye-raw-data-25072601/
│   │   └── 原始 CSV
│   │
│   ├── V1/
│   │   ├── model.pkl
│   │   └── feature_data.pkl
│   │
│   └── V2_TimeBucket/
│       ├── model.pkl
│       ├── feature_data.pkl
│       └── feature_importance.csv
│
├── code/
│   ├── 開始資料前處理.py
│   ├── 開始特徵工程.py
│   ├── train_fraud_model_validation.py
│   ├── train_fraud_model_production.py
│   ├── score_hawkeye_model.py
│   └── score_hawkeye_model_def_ver.py
│
├── packages/
├── .venv/
├── README.md
└── pyproject.toml

```




# Relation to HAWKEYE_MODEL
```mermaid
flowchart TD
    A[開始：資料 & 特徵工程] --> B[Step 1: 處理樣本不平衡]
    B -->|計算 負樣本/正樣本 比例| C[設定 scale_pos_weight]
    C -->|測試多個值 建議值 ±50%| D[觀察 AUC / Recall / F1]
    
    D --> E[Step 2: 調整超參數]
    E -->|核心參數| F[max_depth, min_child_weight, gamma]
    E -->|學習率&樹數| G[learning_rate, n_estimators]
    E -->|子樣本比例| H[subsample, colsample_bytree]
    F --> I[GridSearchCV / RandomizedSearchCV]
    G --> I
    H --> I
    I --> J[選出最佳模型]
    
    J --> |這邊目前暫定不能動|K[Step 3: 閾值調整 ]
    K -->|precision_recall_curve| L[計算不同 threshold 下的 Precision/ Recall/ F1]
    L -->|np.argmax f1_scores| M[找到最佳 threshold]
    M --> N[更新 optimal_threshold]
    
    N --> O[Step 4: 業務需求導向調整]
    O -->|偏 Recall| P[目標提高召回率，多抓高風險客戶名單數]
    O -->|偏 Precision| Q[減少誤報，降低正常客戶被誤判]
    
    P --> R[最終模型輸出]
    Q --> R
```


