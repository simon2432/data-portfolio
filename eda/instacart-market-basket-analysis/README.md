# Instacart Market Basket Analysis — EDA

Exploratory analysis of Instacart grocery orders: what users buy, how often they reorder products, and what patterns show up in shopping baskets.

---

## Dataset

|              |                                                                                                             |
| ------------ | ----------------------------------------------------------------------------------------------------------- |
| **Source**   | [Instacart Market Basket Analysis (Kaggle)](https://www.kaggle.com/c/instacart-market-basket-analysis/data) |
| **Contents** | Orders, products, aisles, departments, and users                                                            |
| **Size**     | ~3M orders, ~200K users                                                                                     |

---

## What the notebook explores

- Purchase and reorder behavior
- Most frequent products and categories
- Basket patterns (what gets bought together)
- Differences between first orders and repeat orders

---

## Data setup

Download the CSV files from the Kaggle link above and place them in the `data/` folder.

> All files in `data/` are gitignored.

## Structure

```
instacart-market-basket-analysis/
├── eda_instacart_market.ipynb
├── README.md
└── data/
    └── .gitkeep
```

---

## Tools

`pandas` · `numpy` · `matplotlib` · `seaborn`
