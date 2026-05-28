# Instacart Market Basket Analysis — EDA

**Goal:** Understand how Instacart users shop — order frequency, repeat purchases, basket patterns, and basic buyer segments.

---

## Dataset

|            |                                                                                                             |
| ---------- | ----------------------------------------------------------------------------------------------------------- |
| **Source** | [Instacart Market Basket Analysis (Kaggle)](https://www.kaggle.com/c/instacart-market-basket-analysis/data) |
| **Scale**  | ~3.4M orders · ~206K users · ~50K products                                                                  |
| **Tables** | `orders`, `order_products__prior/train`, `products`, `aisles`, `departments`                                |

---

## Key Questions

1. How many orders does a typical user place?
2. How much time passes between purchases?
3. What share of products get reordered?
4. Which products and categories have the highest reorder rate?
5. What products tend to appear in the same basket?
6. Are there distinct buyer types?

---

## Main Findings

- **Frequent shoppers:** median ~10 orders per user (range 4–100 in this sample).
- **Weekly rhythm:** median gap between orders is ~7 days.
- **High repeat behavior:** ~59% of line items in prior orders are reorders.
- **Volume vs loyalty:** bananas dominate total orders; milk and dairy lead on reorder rate.
- **Category pattern:** dairy, produce, and beverages show the strongest repeat purchase rates.
- **Basket clusters:** produce and dairy items frequently co-occur in the same order.
- **Buyer segments:** light (≤8 orders), regular (9–20), and heavy (20+) — heavy users are fewer but likely drive much of the repeat volume.

---

## Data setup

Download all CSV files from the Kaggle link and place them in the `data/` folder.

Required files: `orders.csv`, `products.csv`, `aisles.csv`, `departments.csv`, `order_products__prior.csv`, `order_products__train.csv`.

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
