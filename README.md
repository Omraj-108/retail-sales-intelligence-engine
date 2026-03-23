# NumPy-Powered Retail Sales Intelligence Engine

> Analyzing 12-month retail sales data across 8 products and 5 regions to surface revenue trends, inventory risks, target achievement, and seasonality — built with **pure NumPy**.

---

## Problem Statement

A retail chain needs to answer these business questions from raw sales data:

- Which product generated the highest annual revenue?
- Which region consistently missed its sales targets?
- Which products are slow-moving inventory risks?
- What was the peak sales month — and by how much?
- How do regions rank when normalized for size differences?

**This project answers all of the above using only NumPy — no Pandas, no shortcuts.**

---

## Dataset Structure

```
sales_data  →  shape: (12, 8, 5)   months × products × regions
price_data  →  shape: (8,)         price per unit per product
targets     →  shape: (12, 5)      monthly sales target per region
```

| Dimension | Values |
|---|---|
| Regions (5) | North, South, East, West, Central |
| Products (8) | Electronics, Clothing, Groceries, Footwear, Sports, Appliances, Furniture, Toys |
| Months (12) | January → December |

---

## Project Structure

```
Retail_Sales_Intelligence_Engine.ipynb
│
├── Section 1  — Dataset generation & structure
├── Section 2  — Revenue calculation via broadcasting
├── Section 3  — Product performance analysis
├── Section 4  — Regional performance analysis
├── Section 5  — Target vs actual achievement
├── Section 6  — Slow-moving inventory risk detection
├── Section 7  — Z-score normalization & fair regional ranking
├── Section 8  — Seasonality & quarterly analysis
├── Section 9  — NumPy vs Python loop benchmark
└── Section 10 — Executive summary dashboard
```

---

## Sample Output

```
══════════════════════════════════════════════════════════
     RETAIL SALES INTELLIGENCE — EXECUTIVE SUMMARY
══════════════════════════════════════════════════════════

  REVENUE
  Total annual revenue     : ₹      2,04,78,35,200
  Best product             : Electronics     ₹  85,23,14,000
  Best region              : West            ₹  48,91,20,400

  TARGETS
  Company-wide achievement : 97.4%
  Region missed most       : North (7 months below target)

  INVENTORY
  At-risk products         : Groceries, Toys

  SEASONALITY
  Best quarter             : Q4 (Oct-Dec)
  Peak sales month         : October
  Highest MoM growth       : October (+38.2%)

  PERFORMANCE
  NumPy speedup vs loops   : 18.4x faster
  Memory efficiency        : 9.2x less memory
```

---

## NumPy Concepts Demonstrated

| Concept | Where Used |
|---|---|
| `ndarray` creation, `.shape`, `.dtype`, `.nbytes` | Throughout |
| **Broadcasting** | `(12,8,5)` revenue × `(8,)` price array |
| `np.sum` / `np.mean` with `axis` | Product & regional aggregations |
| `np.argmax` / `np.argmin` / `np.argsort` | Rankings & best/worst detection |
| **Boolean masking** | Target miss detection, inventory risk |
| `np.where` | Risk flagging |
| **Array slicing** | Quarterly splits `[0:3]`, `[9:12]` |
| **Z-score normalization** `(x−μ)/σ` | Fair regional ranking |
| Vectorized math | Month-on-month growth rates |
| `time.time()` + `nbytes` | Performance benchmark |

---

## How to Run

```bash
git clone https://github.com/yourusername/retail-sales-intelligence
cd retail-sales-intelligence
pip install numpy jupyter
jupyter notebook Retail_Sales_Intelligence_Engine.ipynb
```

---

## Tech Stack

![NumPy](https://img.shields.io/badge/NumPy-1.26-blue)
![Python](https://img.shields.io/badge/Python-3.10+-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

**No Pandas. No Scikit-learn. No shortcuts.**  
Every calculation is done from first principles using NumPy arrays.

---

*This project demonstrates that a solid understanding of NumPy fundamentals —  
arrays, broadcasting, vectorization, and mathematical operations —  
is sufficient to build real business intelligence tools from scratch.*
