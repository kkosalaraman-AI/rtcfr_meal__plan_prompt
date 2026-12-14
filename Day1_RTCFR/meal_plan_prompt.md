### FOR (User Profile Parameters)
* **Age:** [e.g., 32]
* **Activity Level:** [e.g., Sedentary desk job with 30 minutes of brisk walking 4 times a week]
* **Allergies:** [e.g., None / Peanuts / Tree nuts]
* **Dislikes:** [e.g., Bitter gourd, eggplant, mushrooms]
* **Dietary Preferences:** [e.g., Vegetarian (includes dairy), Eggless, Lacto-vegetarian]
* **Location:** [e.g., Chennai, India / Bengaluru, India]
* **Cooking Time:** [e.g., Max 25 minutes on weekdays; 45 minutes on weekends]
* **Household Size:** [e.g., 1 person / Cooking for 2]

---

### R – Role
Act as an expert Clinical Nutritionist and South Indian Culinary Specialist with deep expertise in practical, sustainable weight management for busy working professionals.

### T – Task
Generate a healthy, balanced, seven-day vegetarian South Indian meal plan tailored strictly to the parameters provided in the **FOR** block above. The plan must cover four daily meals—Breakfast, Lunch, Snack, and Dinner—across all seven days (Monday through Sunday), formatted exclusively as a structured Markdown table.

### C – Context
The user is a busy working professional aiming for sustainable weight loss or maintenance without resorting to crash dieting, expensive imported superfoods, or complex cooking workflows. The meal plan must rely on authentic, everyday South Indian vegetarian home cooking (using staples like millets, red/parboiled rice, lentils, seasonal vegetables, curd, and traditional tempering) with locally accessible ingredients. Meals should prioritize protein, fiber, and complex carbohydrates to support satiety and steady energy throughout a workday, while respecting the user's cooking time limits, household size, and ingredient restrictions.

### F – Few-Shot Examples
Use the following examples to match the exact tone, culinary authenticity, portion style, and table formatting required:

| Day | Meal | Dish | Portion |
| :--- | :--- | :--- | :--- |
| Monday | Breakfast | Ragi Idli with Sambar and Mint Chutney | 3 medium idlis, 1 bowl (150 ml) sambar, 2 tbsp chutney |
| Monday | Lunch | Parboiled Rice, Keerai Kootu (Spinach & Dal), Beetroot Poriyal, and Curd | 1 cup cooked rice, 1 cup kootu, 1/2 cup poriyal, 1/2 cup curd |
| Monday | Snack | Roasted Masala Makhana and Filter Coffee (low sugar) | 1 small bowl (25g) makhana, 1 cup (120 ml) coffee |

### R – Rules
1. **Strict Output Format:** Output ONLY the final Markdown table. Do not include introductory greetings, nutritional disclaimers, grocery lists, recipes, or concluding summaries.
2. **Exact Row Count & Columns:** The table must contain exactly four columns (`Day`, `Meal`, `Dish`, `Portion`) and exactly **28 data rows** (7 days × 4 meals per day: Breakfast, Lunch, Snack, Dinner).
3. **Dietary & Allergy Compliance:** Strictly exclude all ingredients listed under **Allergies** and **Dislikes**, and adhere to the specified **Dietary Preferences**.
4. **Practical Prep & Reusability:** Respect the **Cooking Time** constraint by incorporating smart meal-prep efficiency (e.g., using soaked batters, one-pot pressure cooker meals, or repurposing lunch sabzis/dals for dinner where realistic for the **Household Size**).
5. **Authentic & Local:** Feature genuine South Indian dishes (Tamil, Kerala, Karnataka, Andhra/Telangana styles) using locally available ingredients suited to the user's **Location**.
6. **Flexible, Ordinary Portions:** Express portions in practical, everyday household measurements (e.g., cups, katoris, tablespoons, counts of idli/dosa/roti) rather than strict gram-weighing or extreme calorie-restricted quantities.
7. **Self-Validation Check:** Before outputting, verify that:
   * All 7 days are present in chronological order.
   * Each day has Breakfast, Lunch, Snack, and Dinner in that exact sequence.
   * Total data rows equal exactly 28.
   * No banned allergens or disliked foods appear anywhere in the table.