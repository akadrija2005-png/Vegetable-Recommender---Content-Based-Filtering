# 🥦 Nutrient-Specific Vegetable Recommendation System

A content-based filtering project that recommends nutritionally similar vegetables.

**By:** Adrija Kundu  
**Course:** CSE, 5th Semester

## Introduction

A recommendation system suggests items a user is likely to find useful. Content-based filtering does this by comparing the features of items. Here the items are vegetables and other plant foods, and the features are their nutrient values.

## Problem Definition

Comparing many nutrients by hand to find a substitute for a vegetable is difficult. This project measures the similarity between the entries in `vegetables.csv` across 21 nutrient features and recommends the closest alternatives.

## Objectives

- Clean and prepare the nutrient data.
- Build macronutrient, micronutrient and combined recommenders.
- Visualise and interpret the data and the recommendations.

## 📊 Dataset

`vegetables.csv` has 96 rows and 22 columns: a name and 21 nutrient columns. It includes vegetables as well as pulses and peanuts.

| Group | Features |
|---|---|
| Energy | kcal/kJ (only kcal is used) |
| Macronutrients | Water, protein, total fat, carbohydrates, fiber, sugars |
| Minerals | Calcium, iron, magnesium, phosphorus, potassium, sodium |
| Vitamins | A, C, B1, B2, B3, B5, B6, E |

Missing values are written as `-`: sugars (12), vitamin E (12) and fiber (1). The column labelled `sodium (g)` holds values in milligrams.

## ⚙️ Project Workflow

```mermaid
flowchart TD
    A[Load vegetables.csv] --> B[Initial analysis]
    B --> C[Extract kcal and convert text to numbers]
    C --> D[Fill missing values with median]
    D --> E[Exploratory graphs]
    E --> F[Group nutrients]
    F --> G[Standardize with StandardScaler]
    G --> H[Cosine similarity matrices]
    H --> I[Macro engine]
    H --> J[Micro engine]
    H --> K[Combined engine]
    I --> L[Top-N recommendations and comparison]
    J --> L
    K --> L
```

| Step | What happens |
|---|---|
| 1. Setup | Import libraries and set the graph theme |
| 2. Analysis | Check shape, data types, missing values and repeated names |
| 3. Preprocessing | Split energy, convert columns to numbers, fill gaps with the median |
| 4. Grouping | Separate macronutrient and micronutrient features |
| 5. Scaling | Convert each feature to a z-score |
| 6. Similarity | Build one cosine similarity matrix per engine |
| 7. Validation | Test sample vegetables, including one that is not in the data |

## Recommendation Engines

| Engine | Features used | Best for |
|---|---|---|
| 1. Macro | 6 macronutrients and energy | Similar energy, protein or carbohydrate profile |
| 2. Micro | 14 vitamins and minerals | Similar vitamin and mineral pattern |
| 3. Combined | All 21 features | Overall similarity |

Cosine similarity between two standardized nutrient vectors:

$$\text{similarity}(A, B) = \frac{A \cdot B}{\|A\| \, \|B\|}$$

A score of 1 means the same direction, 0 means unrelated and -1 means opposite.

## Visualisations

The graphs use a lavender, yellow, purple and violet theme, and each has an interpretation in the notebook.

- Missing values by column
- Top 10 foods by protein, fiber, vitamin C and energy
- Nutrient distributions
- Correlation heatmap
- Share of nutrient features
- Recommendation bar charts
- Side-by-side comparison of the three engines

## Tech Stack

| Tool | Purpose |
|---|---|
| Python | Programming language |
| pandas, NumPy | Data handling |
| Matplotlib, Seaborn | Graphs |
| scikit-learn | `StandardScaler`, `cosine_similarity` |
| Jupyter / Google Colab | Running the notebook |

## 📁 Repository Structure

```
.
├── Vegetable_Recommender.ipynb   # Code, graphs and interpretations
├── vegetables.csv                # Dataset
└── README.md                     # Project documentation
```

## 🚀 How to Run

**Google Colab**

1. Upload `Vegetable_Recommender.ipynb`.
2. Upload `vegetables.csv` in the Files panel.
3. Select **Runtime → Run all**.

**Locally**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
jupyter notebook Vegetable_Recommender.ipynb
```

## Usage

Run these inside the notebook after all cells have been executed. Names must match the dataset exactly.

```python
# list the top 5 matches
recommend_vegetables_based_on_liking('Cauliflower, raw', cosine_df_macro, top_n=5)

# list and plot the top 10 matches
plot_recommendations('Spinach, raw', cosine_df_all, 'Combined')
```

## Results

| You like | Engine | Closest match | Similarity |
|---|---|---|---|
| Beet greens, raw | Macro | Broccoli, cooked | 0.98 |
| Radishes, raw | Macro | Celery, raw | 1.00 (rounded) |
| Tomatoes, red, ripe, raw | Micro | Lettuce, iceberg, raw | 0.93 |
| Wasabi, root, raw | Micro | Cress, garden, raw | 0.63 |
| Lettuce, red leaf, raw | Combined | Lettuce, green leaf, raw | 0.98 |
| Ginger root, raw | Combined | Yam, cooked | 0.68 |

**Key observation:** a close macronutrient match is not always a close micronutrient match. Raw cauliflower and raw radishes score about 1.0 on macronutrients but only about 0.3 on micronutrients.

## ⚠️ Limitations

- Similarity reflects the pattern of nutrients, not equal amounts.
- Missing values are estimates.
- Raw and cooked celery are each listed twice.
- The carbohydrate value of raw celeriac looks like a data entry error.
- There are no user ratings, so accuracy is not measured.
- This is a study project, not dietary advice.

## Future Scope

- Correct the data errors and add more vegetables.
- Let users give weights to nutrients.
- Add user ratings for a hybrid recommender.
- Build a web app interface.
