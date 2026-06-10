# Clustering Nifty 50 Stocks Using K-Means

## The Idea

Every investor intuitively knows that not all stocks behave the same — some are steady compounders, some are high-beta rockets, and some are just noise. But how do you *systematically* group them? This project answers that question using **K-Means Clustering** applied to the Nifty 50 universe, distilling a year of price history into two fundamental axes: **annualized returns** and **annualized volatility**.

The goal isn't to build a trading signal — it's to discover structure. Which stocks move together? Which ones are outliers? And how many meaningful groups actually exist in the data?

---

## Architecture & Framework

### Data Pipeline
- **Source:** Yahoo Finance via `yfinance`, pulling 1 year of daily close prices for all Nifty 50 constituents (appended with `.NS` for NSE listing)
- **Cleaning:** Columns with any `NaN` values are dropped to ensure model stability
- **Index:** The Nifty 50 stock list is read from a local CSV

### Feature Engineering
Only two features are constructed — intentionally minimal, to keep the clusters interpretable:

1. **Annualized Returns** — cumulative product of daily percentage changes over the year
2. **Annualized Volatility** — standard deviation of daily returns scaled by `√252`

A scatter plot of these two features before clustering gives an immediate visual sense of how diverse the Nifty 50 landscape actually is.

### Feature Scaling
Before clustering, both features are standardized using `StandardScaler` (zero mean, unit variance). This step is non-negotiable — without it, volatility (which is typically a small decimal) would be drowned out by return differences, and the clusters would be driven entirely by scale artifacts rather than true similarity.

### Clustering
```
Algorithm:   K-Means
k (clusters): 6
Library:      sklearn.cluster.KMeans
Visualization: seaborn scatterplot with hue = cluster label
```

Six clusters were chosen as the initial configuration. The `palette='bright'` setting in the scatter plot ensures the groups are visually distinct and easy to compare at a glance.

### Optimal k — The Elbow Method
To validate (or challenge) the choice of `k=6`, the project computes **model inertia** across `k = 1` to `9` and plots the elbow curve. The "elbow" — the point where adding more clusters stops meaningfully reducing inertia — is where the optimal `k` lives. This gives an empirical basis for cluster count selection rather than arbitrary guessing.

---

## Key Takeaways

1. **Pairs Trading Application** — The most direct use of these clusters is identifying candidate pairs. Stocks in the same cluster share return and volatility profiles, making them natural candidates for a statistical arbitrage (pairs trading) strategy. When the price ratio between two cluster-mates diverges from its historical norm, you go long the underpriced one and short the overpriced one, betting on mean reversion.

2. **Portfolio Construction** — Clustering reveals which stocks are truly diversified from each other and which are behaviorally redundant. Rather than picking 10 stocks from the same de facto cluster, an investor can deliberately sample across clusters to build a genuinely diversified portfolio.

3. **Inertia as a Diagnostic** — Inertia isn't just a number to minimize; it's a guide. Watching how quickly inertia drops as `k` increases tells you how much natural grouping structure the data actually contains. If inertia falls steeply early and flattens out, the data has clear clusters. If it declines smoothly, the separation is more ambiguous.

4. **Generalizability** — Everything here was applied to equities, but the same framework ports directly to other asset classes — futures, commodities, currency pairs, fixed income instruments. The features would change (e.g., carry and duration for bonds), but the methodology is identical.

---

## Nuances Worth Noting

- **Look-ahead free by design** — All features are computed on historical data only, so there's no information leakage.
- **1-year window choice** — A longer window would smooth volatility estimates; a shorter one would make clusters more sensitive to recent regime shifts. The 1-year window strikes a balance between stability and recency.
- **K-Means assumes spherical clusters** — If the underlying structure is non-convex or has unequal densities, DBSCAN or hierarchical clustering might capture it better.
- **Cluster labels are not stable across runs** — The cluster numbers themselves are arbitrary; what matters is which stocks appear together.

---

## Final Remarks

This project is a clean demonstration of unsupervised learning's most natural use case in finance — making sense of a universe of assets without any predefined labels. The two-feature design (returns and volatility) keeps the clusters human-readable and directly actionable. The elbow curve adds rigor to what could otherwise be an arbitrary parameter choice. What emerges isn't just a visualization — it's a map of the market, one that a portfolio manager, a pairs trader, or a risk analyst could each pick up and use differently.
