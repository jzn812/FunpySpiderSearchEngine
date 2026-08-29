---
name: market-cycle
description: 按 Google Drive《市場週期評估表》的指标和高低温含义评估当前市场周期。用户提到市场周期、极端高位/低位、贪婪恐慌、AAII、宏观择时或 Mastering the Market Cycle 时使用。
icon: beaker
color: orange
---

# 市场周期评估

只使用用户网盘里那张表的指标和方向，不要另起一套框架。

## 数据源

1. 用 `drive-files` 打开《市場週期評估表》（共享表格）。只读原表；要改结构先 `copy_file`。
2. 表结构：指标 | 极端高位含义 | 极端低位含义 | 英文检索名。
3. 现价/现况从公开数据源查，并写下来源和日期。查不到的指标标「缺失」，不要编数。

## 记分规则

对每个指标判断更靠近「极端高位」还是「极端低位」，依据是表里的方向，不是自己的直觉。

| 指标 | 极端高位 | 极端低位 | 检索名 |
|---|---|---|---|
| 首次申领失业金人数 | 低 | 高 | United States Initial Jobless Claims |
| Redbook 同店销售指数 | 高 | 低 | United States Redbook Index |
| 消费者信心指数 | 高 | 低 | United States Michigan Consumer Sentiment |
| 经济活动指数 WEI | 高 | 低 | United States Weekly Economic Index |
| 核心通货膨胀率 | 低 | 高 | United States Core Inflation Rate |
| 工业品出厂价格指数 | 高 | 低 | United States Producer Prices Change |
| 央行基准利率 | 低 | 高 | United States Fed Funds Interest Rate |
| ISM 报告（制造业） | 高 | 低 | United States ISM Manufacturing Prices Paid |
| ISM 报告（非制造业） | 高 | 低 | United States ISM Services Prices |
| S&P500 市盈率 | 高 | 低 | S&P 500 PE Ratio |
| 贪婪恐慌指数 | 贪婪 | 恐惧 | CNN Fear and Greed |
| AAII 投资者调查 | 看多 | 看空 | AAII Investor Sentiment Survey |

宏观块和情绪/估值块分开汇总，不要混成一个「总分」却不说明权重。默认：能判定的指标一票一票数，缺失不计入分母。

## 输出

```markdown
# 市场周期评估（截止日期）

## 结论
一句话：偏极端高位 / 中性 / 偏极端低位。列出假设。

## 宏观
| 指标 | 最新值 | 日期 | 靠近 | 依据 |
## 估值与情绪
| 指标 | 最新值 | 日期 | 靠近 | 依据 |

## 缺失
列未查到的指标。

## 不是买卖建议
只描述周期位置，不给具体下单指令。
```

用户要「更新表格」时：复制到其 Drive 再写，不改共享原件。
