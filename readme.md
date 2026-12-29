# 🥦 Nutrient-Specific Vegetable Recommendation System

A content-based filtering project that recommends nutritionally similar vegetables.

* **By:** Adrija Kundu
* **Course:** CSE, 5th Semester

## Problem Definition
Comparing many nutrients by hand to find a substitute for a vegetable is difficult. This project measures the similarity between the entries in `vegetables.csv` and recommends the closest alternatives.

## Recommendation Engines

| Engine | Based on | Use |
| :--- | :--- | :--- |
| **1. Macro** | Water, protein, fat, carbohydrates, fiber, sugars, energy | Similar energy and macronutrient profile |
| **2. Micro** | Vitamins and minerals | Similar micronutrient profile |
| **3. Combined** | All 21 features | Overall similarity |

## 🔄 Method
Data cleaning → median imputation → standardization (z-score) → cosine similarity → top-N recommendations

## Dataset
`vegetables.csv`: 96 rows and 22 columns (a name and 21 nutrient columns). It includes vegetables as well as pulses and peanuts.

## 🛠️ Tech Stack
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## Files

| File | Description |
| :--- | :--- |
| `Vegetable_Recommender.ipynb` | Code, graphs and interpretations |
| `vegetables.csv` | Dataset |
| `README.md` | Project overview |

## 🚀 How to Run

### Google Colab
1. Upload `Vegetable_Recommender.ipynb`.
2. Upload `vegetables.csv` in the Files panel.
3. Select **Runtime → Run all**.

### Locally
```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
jupyter notebook Vegetable_Recommender.ipynb
```

## Example Usage
```python
recommend_vegetables_based_on_liking('Cauliflower, raw', cosine_df_macro, 5)
```

## Sample Results

| You like | Engine | Closest match | Similarity |
| :--- | :--- | :--- | :--- |
| Beet greens, raw | Macro | Broccoli, cooked | 0.98 |
| Tomatoes, red, ripe, raw | Micro | Lettuce, iceberg, raw | 0.93 |
| Lettuce, red leaf, raw | Combined | Lettuce, green leaf, raw | 0.98 |

## ⚠️ Limitations
- Similarity reflects the pattern of nutrients, not equal amounts.
- Missing values are estimated using the median.
- The dataset has repeated entries (raw and cooked celery) and a likely error in the carbohydrate value of raw celeriac.
- This is a study project, not dietary advice.