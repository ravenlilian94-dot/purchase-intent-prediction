# 基于用户行为数据的购买意向预测分析

> 完整走了一遍数据项目全流程：原始日志清洗 → 用户聚合 → 特征工程 → 模型训练 → 可视化分析。严格避免数据泄露，特征重要性给出业务可解释的结论。

## 一、项目结构

```
购买意向预测分析/
│
├── data/
│   ├── UserBehavior.csv              # 原始数据（10万行样本）
│   ├── user_agg_cleaned.csv          # 清洗后用户级数据
│   └── features_22dim.csv            # 特征工程后数据
│
├── notebook/
│   └── 项目_购买意向预测分析.ipynb    # 完整代码
│
├── images/
│   ├── feature_importance_top8.png   # 特征重要性图
│   ├── confusion_matrix.png          # 混淆矩阵
│   └── model_auc_comparison.png      # 模型AUC对比
│
└── README.md                         # 项目说明
```

## 二、数据说明

| 字段 | 说明 |
|---|---|
| user_id | 用户ID |
| item_id | 商品ID |
| category_id | 品类ID |
| behavior_type | 行为类型（pv/fav/cart/buy） |
| timestamp | 时间戳 |

**行为分布：**

| 行为类型 | 数量 | 占比 |
|---|---|---|
| pv（浏览） | 89,709 | 89.7% |
| cart（加购） | 5,446 | 5.4% |
| fav（收藏） | 2,744 | 2.7% |
| buy（购买） | 2,101 | 2.1% |

## 三、特征工程

构建 **17 维安全特征**（严格排除与标签相关的泄露特征）：

| 类别 | 特征 |
|---|---|
| 活跃度特征 | total_pv, total_fav, total_cart, total_actions, unique_items, unique_categories, item_per_category, avg_views_per_item |
| 行为转化特征 | fav_rate, cart_rate, fav_cart_ratio |
| 用户质量特征 | quality_score, category_focus, item_breadth |
| 用户画像特征 | is_heavy_user, is_multi_category_user, intensity_per_category |

**已排除的泄露特征**：total_buy, buy_rate, cart_to_buy_rate, action_to_buy_ratio, loyalty_score, cart_buy_ratio, behavior_funnel_depth, has_fav_before_buy, has_cart_before_buy

## 四、模型对比

| 模型 | AUC | F1-Score |
|---|---|---|
| 逻辑回归 | **0.7354** | 0.6586 |
| 随机森林 | 0.6292 | 0.7660 |
| XGBoost | 0.6751 | 0.7481 |

**最佳模型：逻辑回归（AUC=0.7354）**

## 五、特征重要性 Top 8

| 排名 | 特征 | 重要性 |
|---|---|---|
| 1 | total_actions（总行为数） | 0.0900 |
| 2 | item_breadth（商品广度） | 0.0827 |
| 3 | avg_views_per_item（平均浏览量） | 0.0808 |
| 4 | category_focus（品类专注度） | 0.0781 |
| 5 | item_per_category（每品类商品数） | 0.0741 |
| 6 | quality_score（质量分） | 0.0725 |
| 7 | cart_rate（加购率） | 0.0723 |
| 8 | intensity_per_category（每品类强度） | 0.0714 |

## 六、可视化

### 特征重要性 Top 8
![特征重要性](images/feature_importance_top8.png)

### 混淆矩阵
![混淆矩阵](images/confusion_matrix.png)

### 模型 AUC 对比
![模型AUC对比](images/model_auc_comparison.png)

## 七、项目总结

1. **最优模型**：逻辑回归（AUC=0.7354），简单模型在本数据集上表现优于复杂模型
2. **最强预测因子**：用户总行为数、商品浏览广度、平均每商品浏览量
3. **数据质量意识**：系统排查并排除了 8 项潜在泄露特征，确保评估结果真实可信

**可改进方向**：增加数据量、引入时序特征、特征交叉、Spark 分布式部署

---

**项目时间**：2026.07
**技术栈**：Python, Pandas, Scikit-learn, XGBoost, Matplotlib, Seaborn