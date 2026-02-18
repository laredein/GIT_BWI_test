### 🐒 The Sober Web Scrape of Gorgeous Taarzan

**The Scenario:**
Gorgeous Taarzan is expanding the "Lemonade Intelligence" database which is stored in file named drinks_database.md(which is slightly behind the industry practices). Your **`current`** branch is the gold standard, containing all the core **Lemonade Recipe Data**. 

Taarzan’s scraper brought back two new batches of data:
1. **Branch `sparkling_soda`**: A pristine collection of **Sparkling Soda** recipes. The whole branch is clean.
2. **Branch `fruit_based_drinks`**: A collection of **Fruit-Based Drinks**. While it contains "Apple Juice" and "Grape Juice," it also contains "Red Wine" and "Hard Cider." 

**The Problem:**
Lemonade Intelligence is strictly non-alcoholic! If you use a standard `merge` on Branch `fruit_based_drinks`, you will pollute your professional database with alcoholic recipes. Even though they are fruit-based, they must be excluded.

**Your Mission:**
Use a **Merge** for the sodas and **Cherry-pick** for the juices to ensure only the sober recipes make it into the final cut.
