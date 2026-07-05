# Customer Segmentation for an Online Retailer (Online Retail II)

Behavioural customer segmentation for a UK-based online retailer, built on the **RFM**
model (Recency, Frequency, Monetary) and **K-means** clustering — implemented entirely
**no-code** in KNIME Analytics Platform.

The goal is to divide customers into meaningful segments based on their actual purchasing
behaviour and translate those segments into concrete business recommendations
(differentiated marketing strategies).

> **Note:** this is an analytical / portfolio project. It is not business advice.

---

## 1. Data

- **Source:** downloaded from [Kaggle — Online Retail II UCI](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)
  (uploaded by *mashlyn*); original dataset from the
  [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii).
  Real transactional data from an online retailer.
- **Scope:** transactions from a UK-based online store (2009–2011).
- **Raw size:** 1,067,371 rows.
- **Key columns:** Invoice, StockCode, Description, Quantity, InvoiceDate, Price,
  Customer ID, Country.

One row = one line item on an invoice (a given product within a transaction).

---

## 2. Data Quality Diagnosis

Instead of manually scrolling through 1M+ rows, data quality was diagnosed with a single
**Statistics** node (one pass, full picture of missing and extreme values).

Issues found:

| Issue | Scale | Interpretation |
|---|---|---|
| Missing `Customer ID` | 243,007 rows (~22.8%) | Purchases made without a logged-in account — cannot be attributed to a customer |
| Negative `Quantity` | min = -80,995 | Returns / cancellations (invoices prefixed with "C") |
| Negative / zero `Price` | min = -53,594.36 | Accounting corrections, not real transactions |

---

## 3. Data Cleaning and Design Decisions

Cleaning was treated as a set of **deliberate decisions**, not automatic removal.

- **Missing `Customer ID` → removed.** Segmentation requires customer identification; the
  ~23% loss is acceptable (~824k transactions remain).
- **Invalid `Price <= 0` → removed.** Accounting corrections, not real sales.
- **Returns (`Quantity < 0`) → KEPT.** Rather than deleting returns (which would inflate
  customer value), **Monetary is computed net** (purchases minus returns). A customer who
  buys a lot and returns a lot gets a realistic economic value.
  Deliberate trade-off: a more accurate view of customer value at the cost of slightly
  more complex calculations.

### Cleaning trail (row attrition)

| Step | Rows remaining | Removed |
|---|---|---|
| Raw dataset | 1,067,371 | — |
| Remove missing `Customer ID` | 824,364 | 243,007 |
| Remove invalid prices (`Price <= 0`) | 824,293 | 71 |

**Observation:** invalid prices removed only 71 additional rows — most records with a bad
price also lacked a `Customer ID` and were already dropped. This shows data quality issues
often overlap, so counting them separately and summing would overstate the cleaning scale.

**824,293** transactions proceeded to analysis (returns kept — see decision above).

---

## 4. RFM Model

Each customer is described by three numbers summarising their purchasing behaviour:

- **Recency (R)** — days since the last purchase, relative to a reference date (day after
  the last transaction in the dataset). Lower = more active customer.
- **Frequency (F)** — number of **unique invoices** (`Invoice`), i.e. number of separate
  shopping visits. Invoices were chosen over line-item counts because they better capture
  loyalty ("how often the customer returns") rather than the number of products.
- **Monetary (M)** — total customer value computed **net**: sum of `Quantity × Price`
  across all line items, where returns (negative Quantity) reduce the total. This reflects
  real value instead of inflating it with returned goods.

### Customers with negative net value

After summing net value, **88 customers (~1.5% of 5,939)** had a negative or zero value.
This is not a data error but a consequence of the **limited time window**: some returns
refer to purchases made before the dataset begins, so a return appears without a matching
purchase. The dataset also contains accounting corrections recorded as negative values.

Because these customers' RFM is incomplete (it does not reflect their true relationship
with the store), and extreme negative values could distort K-means (which is sensitive to
outliers), they were **deliberately excluded** from segmentation (`Value > 0`).
**5,843 customers** proceeded to modelling. The "serial returners" group could be a
separate analysis of its own.

---

## 5. Segmentation (K-means)

Before clustering, the RFM features were **normalised** (Min-Max 0–1), because K-means is
distance-based and the raw scales are not comparable (Monetary in the thousands would
dominate Recency and Frequency). Without normalisation the model would cluster almost
entirely by spend.

The number of segments was set to **K = 4**, following the classic RFM model that
distinguishes four customer types: **champions, loyal/growing, at-risk, and lost**. The
distribution of customers across segments was balanced (no empty or marginal segment),
confirming the split is reasonable.

> **Possible extension:** formally determining the optimal K via the elbow method or the
> silhouette score. This version uses K=4 based on established RFM practice and the shape
> of the segment distribution.

---

## 6. Results and Business Interpretation

K-means produced four segments that naturally map onto the classic RFM model. Below is
each segment's profile (comparative reading: for Recency lower = better; for Frequency and
Monetary higher = better) together with a recommended strategy and marketing priority.

Cluster-to-segment mapping (as shown in the charts): `cluster_2` → Champions,
`cluster_3` → Growing, `cluster_1` → At Risk, `cluster_0` → Lost.

| Segment | Size | Profile (R / F / M) | Strategy | Priority |
|---|---|---|---|---|
| **Champions (VIP)** | 3,154 | buy most often, most, most recently | Retain and reward: VIP program, early access to new products, personalisation. **No discounts** — they buy anyway. | Highest — generate most revenue; the priority is not to lose them |
| **Growing (Potential Loyalists)** | 966 | solid, purchased fairly recently | Move them toward VIP: loyalty programs, product recommendations, incentives to buy more often | High — future VIP candidates |
| **At Risk** | 1,104 | buy little, haven't returned in a while | Win-back campaigns, reminders, reactivation offers — **with a profitability check** | Medium — worth fighting for only if campaign cost is low |
| **Lost** | 619 | one old, low-value purchase | One cheap, automated reactivation campaign; if no response — let go | Lowest — low expected return, minimal budget |

**Key takeaway:** segmentation is not only about dividing customers but also about
**allocating the marketing budget** — most attention where the return is highest (Champions
and Growing), sparingly and with calculation where it is low (At Risk and Lost). Not every
customer is worth the same effort.

---

## 7. Visualisations

![KNIME workflow](screenshots/workflow.png)
*Fig. 1: The complete KNIME pipeline — from loading raw data, through cleaning and the RFM
model, to segmentation and visualisation.*

![Value by segment](screenshots/value_by_segment.png)
*Fig. 2: Average customer value by segment. The Champions segment (cluster_2) generates
several times more value than the others.*

![Customer map](screenshots/customer_map.png)
*Fig. 3: Customer map (Frequency × Monetary). Strongly right-skewed distribution — a few
VIP customers reach values many times higher than the majority (Pareto principle).*

---

## 8. Tools and Methods
- **KNIME Analytics Platform** — entirely no-code (visual workflow).
- **RFM model** (Recency, Frequency, Monetary) — behavioural customer profile.
- **K-means** — unsupervised clustering, K=4.
- **Min-Max normalisation** — preparing features for distance-based clustering.

## 9. Repository Structure
```
├── README.md                      # project description (this file)
├── workflow/
│   └── customer_segmentation.knwf # KNIME workflow (downloadable)
└── screenshots/
    ├── workflow.png               # pipeline screenshot
    ├── value_by_segment.png       # value-by-segment chart
    └── customer_map.png           # customer map (scatter)
```

## 10. Possible Extensions
- Formal selection of the number of clusters (elbow method / silhouette).
- Log transformation of RFM features (reducing skew before clustering).
- A separate analysis of the "serial returners" segment (negative net-value customers).
- A product recommender (association rules) to complement the segmentation.

---

*Analytical portfolio project. Data: Online Retail II —
[Kaggle (mashlyn)](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci),
originally from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii).
This analysis does not constitute business advice.*
