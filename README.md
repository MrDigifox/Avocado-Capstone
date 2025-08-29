# Avocado Price Project (2015–2023)

Hass Avocado Board weekly U.S. retail data — full pipeline:
- EDA and preprocessing
- Forecasting: SARIMAX (with holiday flags + supply) vs seasonal-naive
- Tabular models: Linear Regression vs Neural Net (MLP)
- Market clustering (KMeans personas)
- Scenario analysis (what-if): supply shock, Super Bowl promo, organic shift
- Power BI dashboard with performance, clusters, and scenarios

## Research Questions
1) Can SARIMAX with holiday flags + supply beat a 52-week seasonal-naive forecast on 2023?  
2) After removing seasonality, which matters most for weekly price: organic share, total volume, or PLU mix?  
3) Do U.S. cities cluster into 3–5 stable market types?

## Quick Results
- SARIMAX MAPE ≈ 9% vs seasonal-naive ≈ 22% on 2023 (national weekly)  
- Linear Regression beats MLP on city-week price (MAE ≈ 0.17 vs 0.25; R² ≈ 0.636 vs 0.236)  
- KMeans finds 3 useful market clusters (personas)  
- Scenarios: −30% supply → ↑ predicted price; +40% promo weeks → ↓ predicted price; full organic flip shows big shift (treat as exploratory)

## Repo Structure
