## Software Overview

Epicourier is a full-stack web application that provides personalized meal planning, recipe recommendations, and nutrition tracking.
It consists of a Next.js frontend and a FastAPI backend, connected through Supabase as the primary database.

---

### 🌐 Public Pages (Accessible Without Login)

| Endpoint  | Description                                                                                          |
| --------- | ---------------------------------------------------------------------------------------------------- |
| `/`       | **Landing Page** – Introduces Epicourier, its features, and provides access to authentication pages. |
| `/signin` | **Login Page** – Allows registered users to sign in using email and password.                        |
| `/signup` | **Sign-Up Page** – Enables new users to register for an account.                                     |

---

### 🔒 Protected Routes (Requires Login)

| Endpoint                  | Description                                                                                                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/dashboard/recipes`      | **Recipe List** – Displays all available recipes with search and filtering capabilities. Users can search by keyword, ingredient, or tag.                    |
| `/dashboard/recipes/[id]` | **Recipe Detail** – Shows the recipe’s detailed information: preparation steps, ingredient list, nutrient breakdown, and its environmental **Green Score**.  |
| `/dashboard/calendar`     | **Meal Calendar** – Users can plan daily meals by adding recipes to breakfast, lunch, or dinner slots. Meals can be marked as *completed* after consumption. |
| `/dashboard/recommender`  | **AI Meal Recommender** – Provides personalized meal suggestions using an AI-based recommendation model based on dietary goals and user preferences.         |

---

### ⚙️ Technical Notes

* All protected routes require authentication through Supabase Auth.
* Unauthorized users are automatically redirected to `/signin`.
* The frontend communicates with the FastAPI backend via RESTful endpoints for recipe search, recommendation, and meal management.
* Environment variables are stored securely in `.env` files for both frontend and backend.

---

### 📈 Future Expansion

* **/dashboard/profile** – Planned page for managing personal dietary goals and preference settings.
* **/dashboard/analytics** – Planned dashboard to visualize nutritional balance and consumption history.
