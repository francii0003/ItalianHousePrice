# 🏠 Italian House Price Analysis

**Authors:** Gabriele Fiocchi & Francesco Frattini

**Dataset:** [Italy House Prices - Kaggle](https://www.kaggle.com/datasets/tommasoramella/italy-house-prices?select=sale_raw.csv) (scraped from immobiliare.it)

## Overview

This university project explores a dataset of Italian residential properties listed for sale on immobiliare.it. The goal is to analyze which features drive house prices in Italy and build predictive models to estimate prices for unlisted properties.

The project is structured in three main phases: **data cleaning**, **exploratory analysis & visualization**, and **machine learning**.

---

## 🔧 Data Cleaning

The raw dataset required extensive preprocessing:

- Dropped columns with excessive null values or irrelevant content (descriptions, URLs, etc.)
- Cleaned and standardized `m2`, `bagni`, `locali`, `piano`, `prezzo`, `tipologia`, `regione`
- Extracted boolean features from free-text columns (`other_characteristics`, `piano`): balcony, terrace, cellar, garden, furnished, attic, pool, elevator, multi-floor, disability access
- Mapped property types into 4 macro-categories: *Appartamento*, *Appartamento di Lusso*, *Villa*, *Rustico*
- Separated properties with "price on request" into a dedicated dataset (`request_price`) for later ML prediction (test set)
- Filtered out rental listings and properties with ambiguous or unreasonable prices

---

## 📊 Exploratory Analysis & Visualization

Key findings from the analysis:

- **Size vs. Price**: Pearson correlation of **0.55** (log-scale) nationally, rising to **0.84** in Milan: larger homes cost more, especially in dense urban areas.
- **Regional price maps**: Northern Italy and Lazio show significantly higher prices per m². Southern regions are more affordable.
- **Boolean features**: T-tests reveal that pool, garden, terrace, cellar and elevator are the amenities most associated with higher prices. Interestingly, balconies correlate *negatively* (they are common, unlike terraces).
- **Parking spaces**: Significant price premium in urban metropolises (Milan, Turin, Genoa), but no significant effect in seaside cities, and a counter-intuitive negative effect in historic city centers.
- **Luxury small apartments**: Concentrated in high-end tourist destinations (Forte dei Marmi, Courmayeur, Cortina, Capri) and central Milan.
- **Milan deep-dive**: Neighborhoods like San Babila, Cadorna, and Moscova cost up to **6× more per m²** than peripheral areas. Neighborhoods were grouped into 5 price tiers for ML.

---

## 🤖 Machine Learning

Two linear regression models were trained to predict property prices (log-scale, normalized):

### Model 1 – National
- Trained on the full cleaned dataset
- **R² ≈ 0.57** on test set (vs. R² < 0 for null model)
- Key features: `log_m2`, `bagni`, region (Lombardia positive, Calabria/Molise negative)
- Used to estimate prices for all "price on request" listings

### Model 2 – Milan Only
- Trained exclusively on Milan listings, adding neighborhood price tier as a feature
- **R² ≈ 0.91** on test set - significantly better
- Demonstrates the importance of hyper-local geographic features
- Compared against Model 1: the national model tends to *underestimate* Milan prices; the Milan-specific model better captures neighborhood premiums

---

## 🛠️ Libraries Used

```
pandas · numpy · matplotlib · seaborn · scipy · geopandas · scikit-learn · re
```

---

## ▶️ How to Run

1. Clone this repo
2. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/tommasoramella/italy-house-prices?select=sale_raw.csv) and place `sale_raw.csv` (rename to `Italian_house_price.csv`) in the project root
3. Download `limits_IT_regions.geojson` (Italian regions shapefile) and place it in the project root
4. Install dependencies: `pip install pandas numpy matplotlib seaborn scipy geopandas scikit-learn`
5. Run `ItalianHousePrice.ipynb`
