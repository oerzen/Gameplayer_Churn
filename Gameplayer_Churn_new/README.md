# 游戏玩家流失预测与生命周期干预策略分析（Gameplayer_Churn_new）

> 重构版：端到端流失分析，补充因果推断（PSM/IPW）、生存分析与 What-if 干预模拟，构建「预测 → 分层 → 干预 → 验证」闭环。

## 项目简介

本子项目是玩家流失预测题目的**重构版**。在旧版「EDA → 建模 → 分层 → 干预」的基础上，重点补充了三个高级模块：① 因果推断（PSM/IPW）量化公会的真实留存效应；② Kaplan-Meier/Cox 生存分析刻画流失时机；③ What-if 干预模拟预估 ROI。同时通过等渗校准与数据泄露排查提升模型可信度。

## 目录结构

```
Gameplayer_Churn_new/
├── 游戏玩家流失预测与生命周期干预策略分析.ipynb   # 主分析 Notebook
├── 可视化分析报告.md                                # 图文分析报告
├── data/churn.csv                                   # 原始玩家行为数据
└── figures/
    ├── 01_target_distribution.png                   # 目标分布
    ├── 02_guild_retention.png                       # 公会与留存
    ├── 03_correlation.png                           # 相关性矩阵
    ├── 04_model_comparison.png                      # 模型对比
    ├── 05_risk_tier.png                             # 风险分层
    ├── 06_lifecycle.png                             # 生命周期
    ├── 07_churn_signals.png                         # 流失早期信号
    └── 08_guild_lifecycle.png                       # 公会生命周期
```

## 数据集说明

| 字段 | 描述 |
|------|------|
| `char_id` | 玩家角色唯一标识 |
| `in_guild` | 是否加入公会（0/1） |
| `total_logins` | 总登录次数 |
| `active_days` | 有活动的独立天数 |
| `max_level` | 达到的最高等级 |
| `avg_daily_hours` | 平均每日游戏时长 |
| `playing_density` | 游戏密度 |
| `retained` | 目标变量：6 个月后是否留存 |

37,354 条记录，无缺失值；`first/last_active_month` 因目标泄露已排除。

## 环境依赖

- Python 3.x
- 核心库：`pandas`、`numpy`、`matplotlib`、`seaborn`、`scipy`
- 机器学习/生存分析/可解释性：`scikit-learn`、`lifelines`、`shap`
- 标准库：`os`、`itertools`、`warnings`

## 运行方式

1. 安装依赖：`pip install pandas numpy matplotlib seaborn scipy scikit-learn lifelines shap`
2. 使用 Jupyter Notebook 打开 `游戏玩家流失预测与生命周期干预策略分析.ipynb`，依次执行。
3. 图表输出到 `figures/`，数据从 `data/churn.csv` 读取。

## 结果结论

- **流失率 78.0%**，`active_days` 为最强预测特征（相关 +0.59）；3 类模型 AUC≈1.0。
- **公会真实因果约 2.1pp**（IPW），观测差异 40.7pp 中 38.6pp 为自选择。
- **生存分析**：公会玩家中位生存 41 天 vs 非公会 1 天。
- **干预模拟**：对 23,256 名高风险玩家干预挽回 3,484 人（+9.3pp）；叠加等级与密度优化挽回 12,564 人（+33.6pp）。

## 项目章节

| 章节 | 主题 | 关键产出 |
|------|------|----------|
| 第 1 章 | 目标分布 | 整体流失率 78.0%、类别不平衡 |
| 第 2 章 | 公会与留存 | 观测差异 40.7pp（49.5% vs 8.8%） |
| 第 3 章 | 特征相关性 | `active_days` 相关 +0.59 为最强信号 |
| 第 4 章 | 流失预测建模 | LR/RF/GB 全特征与可干预特征建模，AUC≈1.0 |
| 第 5 章 | 风险分层与生命周期 | 5 级风险 × 5 阶段，新手期流失率最高 |
| 第 6 章 | 流失早期信号 | 游戏密度 <0.1 高流失、Day-1 流失占 55.8% |
| 第 7 章 | 因果推断 | PSM ATT=51.3%（伪象）、IPW ATT=2.1%（更可靠） |
| 第 8 章 | 生存分析 | Kaplan-Meier、Cox 比例风险模型 |
| 第 9 章 | 干预模拟 | What-if ROI 预估（保守/等级/组合策略） |
