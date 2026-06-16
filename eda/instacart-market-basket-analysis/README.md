# Instacart Market Basket Analysis — EDA

**Goal:** Understand how Instacart users shop — order frequency, repeat purchases, when they buy, which products are habits vs one-offs, and how baskets evolve over time.

---

## Dataset

|            |                                                                                                             |
| ---------- | ----------------------------------------------------------------------------------------------------------- |
| **Source** | [Instacart Market Basket Analysis (Kaggle)](https://www.kaggle.com/c/instacart-market-basket-analysis/data) |
| **Scale**  | ~3.4M orders · ~206K users · ~50K products                                                                  |
| **Tables** | `orders`, `order_products__prior/train`, `products`, `aisles`, `departments`                                |

---

## Key Questions

1. How many orders does a typical user place, and how often?
2. What share of products get reordered?
3. Which products and categories have the highest reorder rate?
4. What products tend to appear in the same basket?
5. When during the week and day do people shop?
6. Which products are real habits vs one-off "discovery" buys?
7. Do baskets get more repetitive as a customer sticks around?

---

## Main Findings

- **It's a habit, not a hunt.** ~59% of line items are reorders, and that climbs the longer someone shops — from ~27% on their 2nd order to 80%+ for veterans.
- **Fresh staples run the show.** Bananas, milk, and produce dominate both total volume and reorder rate, and they tie most baskets together.
- **Spices are the classic one-off.** High-volume but low-reorder products are almost all pantry condiments (paprika, bay leaves, baking powder) — bought once, used slowly.
- **Shopping has a clear rhythm.** Orders cluster on the two weekend days, late morning to mid-afternoon, and go quiet overnight.
- **Buyer segments differ.** Light shoppers (≤8 orders) are the biggest group; heavy users (20+) are fewer but order far more often and are the most habitual.

---

## Takeaways

Lean on staples for retention and replenishment reminders, time promotions around the weekend-morning peak, and treat low-reorder products as discovery / cross-sell rather than loyalty drivers.

---

## Data setup

Download all CSV files from the Kaggle link and place them in the `data/` folder.

Required files: `orders.csv`, `products.csv`, `aisles.csv`, `departments.csv`, `order_products__prior.csv`, `order_products__train.csv`.

> All files in `data/` are gitignored. `order_products__prior.csv` is large (~550 MB) and is read in chunks in the notebook.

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
