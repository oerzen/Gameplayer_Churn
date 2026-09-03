# 游戏玩家流失预测与生命周期干预策略分析（Gameplayer_Churn）

> 基于 37,354 条玩家行为数据构建端到端流失分析：流失预测、生命周期分层、因果推断与干预收益量化。

## 项目简介

游戏玩家流失是运营的核心挑战。本项目基于玩家行为数据，构建流失预测模型、划分生命周期阶段与流失风险、量化干预策略的潜在收益，并通过因果推断（PSM/IPW）纠正「相关性 = 因果性」的误判，为精细化运营提供数据支撑。

本目录包含同一题目的两个版本实现：

| 子项目 | 定位 | 内容 |
|--------|------|------|
| `Gameplayer_Churn_old/` | 旧版探索 | 单一 Notebook，端到端流失分析（EDA → 建模 → 分层 → 干预），含未来工作方向 |
| `Gameplayer_Churn_new/` | 重构版 | 单一 Notebook，补充因果推断、生存分析与 What-if 干预模拟，含数据与图表目录 |

## 目录结构

```
04/
├── Gameplayer_Churn_old/                        # 旧版：端到端流失分析
│   ├── churn_analysis.ipynb
│   ├── churn.csv
│   └── README.md
└── Gameplayer_Churn_new/                        # 新版：流失预测 + 因果推断 + 干预模拟
    ├── 游戏玩家流失预测与生命周期干预策略分析.ipynb
    ├── 可视化分析报告.md
    ├── data/churn.csv
    ├── figures/       # 8 张分析图表（*.png）
    └── README.md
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

数据规模：37,354 条记录，无缺失值。数据泄露已排除（`first/last_active_month` 与目标变量定义级关联，已从建模中移除）。

## 环境依赖

- Python 3.x
- 核心库：`pandas`、`numpy`、`matplotlib`、`seaborn`、`scipy`
- 机器学习/生存分析/可解释性：`scikit-learn`、`lifelines`、`shap`
- 标准库：`os`、`itertools`、`warnings`

## 运行方式

1. 安装依赖：`pip install pandas numpy matplotlib seaborn scipy scikit-learn lifelines shap`
2. 使用 Jupyter Notebook 打开对应 `.ipynb` 文件，按顺序执行单元格。
3. 新版图表输出到 `figures/` 目录；数据文件旧版位于根目录、新版位于 `data/` 子目录。

## 结果结论

- **整体流失率 78.0%**，活跃天数（`active_days`）是最强预测特征（相关 +0.59）。
- **公会效应**：观测差异 40.7pp，但 IPW 因果推断剥离自选择偏差后真实因果仅约 2.1pp。
- **新手窗口**：7 天内新手（26,909 人）流失率 94.5%，是核心干预窗口。
- **干预收益**：What-if 模拟显示对高风险玩家干预可挽回 3,484 人（+9.3pp），叠加等级与密度优化可挽回 12,564 人（+33.6pp）。
