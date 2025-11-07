# 🧠 Model Architecture — Epicourier AI Recommender

This document describes the **architecture and workflow** of the AI-powered meal recommender implemented in `recommender.py`.
It integrates **Google Gemini**, **Sentence Transformers**, **Supabase**, and **KMeans clustering** to generate personalized and diverse meal plans from a natural language goal.

---

## 🏗️ Overview

The recommender is structured into **five main layers**:

| Layer                          | Responsibility                                                           |
| ------------------------------ | ------------------------------------------------------------------------ |
| **1. Global Setup**            | Initialize device, environment variables, and global API keys            |
| **2. Lazy Loaders**            | Load models and data once using `lru_cache()` to avoid repeated overhead |
| **3. Utilities**               | Format and embed recipe text data                                        |
| **4. Goal Expansion (Gemini)** | Use Gemini to translate diet goals into numeric nutritional targets      |
| **5. Recommendation Pipeline** | Rank recipes by semantic similarity and ensure diversity via clustering  |

---

## 1️⃣ Global Setup

```python
DEVICE = torch.device("cuda" if torch.cuda.is_available() else "cpu")
SUPABASE_URL = os.getenv("NEXT_PUBLIC_SUPABASE_URL")
SUPABASE_KEY = os.getenv("NEXT_PUBLIC_SUPABASE_ANON_KEY")
GEMINI_KEY = os.getenv("GEMINI_KEY")
```

* Automatically selects **GPU if available**
* Loads credentials from `.env`
* Prepares API keys for **Supabase** (data) and **Gemini** (goal expansion)

---

## 2️⃣ Lazy Loaders

Each heavy dependency is wrapped with `@lru_cache()` to ensure that:

* Database connections and model loading happen only **once**
* Memory usage stays stable even across repeated API calls

| Loader                 | Description                                                        |
| ---------------------- | ------------------------------------------------------------------ |
| `load_supabase()`      | Connects to Supabase and returns a client                          |
| `load_recipe_data()`   | Fetches all recipe tables, merges them into one DataFrame          |
| `load_embedder()`      | Loads `sentence-transformers/all-MiniLM-L6-v2` for text embeddings |
| `load_gemini_client()` | Initializes Gemini API client                                      |

**Data Join Flow (from Supabase)**

```
Recipe + (Recipe–Tag_Map ⨝ RecipeTag) + (Recipe–Ingredient_Map ⨝ Ingredient)
```

The merged result includes:

```python
["id", "name", "description", "ingredients", "tags"]
```

---

## 3️⃣ Utility Functions

### 🧩 `make_recipe_text(row)`

Creates a natural-language summary of each recipe:

```
{Recipe name}. Description: ... Ingredients: ... Tags: ...
```

### ⚙️ `get_recipe_embeddings(recipe_data)`

Encodes each recipe text into a **semantic vector** with SentenceTransformer.
Embeddings are computed once and cached.

---

## 4️⃣ Goal Expansion (Gemini)

### ✳️ `nutrition_goal(goal_text)` / `expand_goal(goal_text)`

These functions use **Google Gemini (model: `gemini-2.5-flash`)** to convert a user's natural language goal into **structured nutritional targets**.

Example prompt:

```text
Your task is to translate a user's specific diet goal into target nutritional values.
GOAL: "I want to lose weight but keep high protein intake."
```

Gemini responds with structured nutrient information:

```
calories_kcal: 1800, protein_g: 130, carbs_g: 150, fats_g: 50, ...
```

This textual output is then embedded to align with recipe embeddings.

---

## 5️⃣ Recommendation Pipeline

The pipeline produces a **diverse, goal-aligned meal plan** in three stages:

### (a) Rank Recipes

**Function:** `rank_recipes_by_goal(goal_text, top_k=20)`

1. Compute embeddings for all recipes
2. Embed the Gemini-expanded nutrition goal
3. Compute **cosine similarity** (`util.cos_sim`) between goal and each recipe
4. Rank by similarity and keep top-k candidates

---

### (b) Select Diverse Recipes

**Function:** `select_diverse_recipes(ranked_df, n_meals=3)`

To prevent repetitive recommendations:

* Embeds the top-k recipes again
* Clusters them using **KMeans(n_clusters = n_meals)**
* Selects the top-scoring recipe from each cluster

This ensures diversity while maintaining semantic relevance.

---

### (c) Generate Meal Plan

**Function:** `create_meal_plan(goal_text, n_meals=3)`

Produces a list of `n_meals` recipes with:

* `meal_number`
* `name`, `tags`, and `key_ingredients`
* `reason` for selection
* `similarity_score`
* `recipe` text (summary)

Output format:

```json
[
  {
    "meal_number": 1,
    "name": "Grilled Salmon Bowl",
    "tags": ["high-protein", "low-carb"],
    "key_ingredients": ["salmon", "avocado", "quinoa"],
    "reason": "Selected because it aligns with goal 'muscle gain'...",
    "similarity_score": 0.871,
    "recipe": "Grilled Salmon Bowl. Description: ..."
  },
  ...
]
```

---

## 🧠 Key Design Features

| Feature                        | Description                                                                     |
| ------------------------------ | ------------------------------------------------------------------------------- |
| **Lazy Loading**               | `@lru_cache()` prevents reloading models or DB connections per request          |
| **Hybrid AI Reasoning**        | Combines Gemini LLM reasoning with embedding-based retrieval                    |
| **Vector Similarity Matching** | Measures semantic closeness between goals and recipes                           |
| **Clustering Diversity**       | Ensures variety in recommendations                                              |
| **Stateless & Render-safe**    | Works cleanly in serverless or notebook contexts without global state conflicts |

---

## 📈 Future Extensions

* Integrate **user meal logs** to enable personalized retraining
* Store embeddings in **Supabase Vector** for scalable similarity search
* Use Gemini to explain *why* a recipe meets each nutrient target
* Add **feedback learning loop** (e.g., user ratings influencing embeddings)
