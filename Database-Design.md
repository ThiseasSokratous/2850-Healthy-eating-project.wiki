Database Design

This page explains the database design for the Good Food & Healthy Eating web application.

The database is used to store user accounts, meal records, nutrition progress, nutritionist targets, recipes, messages, favourites, ratings, and recipe recommendations.

The design supports the main project goal of diet monitoring and nutritional advice, as well as the secondary goal of supporting healthy home cooking.

---

1. Database Overview

The system uses a database to store information that needs to remain available after the application is closed.

This includes:

- user accounts
- user roles
- food diary entries
- nutrition progress records
- recommended nutrition targets
- recipes
- ingredients
- chat messages
- favourites and ratings
- recipe recommendations

The database is important because most features in the system depend on saved data. For example, a user needs to log in and see their own meals, progress history, recommended targets, recipe recommendations, and messages.

---

2. Main Tables

The main database tables used or designed for the system are listed below.

| Table | Purpose |
|---|---|
| `users` | Stores user account information, including username, password, and role. |
| `meals` | Stores food diary entries created by users. |
| `progress_entries` | Stores nutrition and health progress data, such as weight, calories, protein, carbs, and fat. |
| `macro_targets` | Stores recommended nutrition targets set by nutritionists for clients. |
| `recipes` | Stores recipe information, such as recipe name, ingredients, macros, difficulty, and cooking time. |
| `ingredients` | Stores ingredients linked to recipes. |
| `chat_messages` | Stores messages between clients and nutritionists. |
| `recipe_recommendations` | Stores recipes recommended by nutritionists to clients. |
| `favourites` | Stores recipes favourited by users. |
| `ratings` | Stores user ratings for recipes. |

---

3. users Table

The `users` table stores account information for both normal clients and nutritionists.

Important fields include:

- username
- password
- role

The `role` field is used to distinguish between:

- client
- nutritionist

This allows the system to send users to the correct part of the website after login.

For example:

- a client is taken to the normal user pages
- a nutritionist is taken to the nutritionist dashboard

This table supports user registration, login, and role-based access.

---

4. meals Table

The `meals` table stores food diary records.

Each meal record stores information such as:

- username
- date
- meal type
- food name
- calories
- protein
- carbohydrates
- fat

Meal types include:

- breakfast
- lunch
- dinner
- snack

This table supports the Meal Log / Food Diary feature.

Users can record what they ate, view meal history, filter meal records, edit meals, and delete meals.

This directly supports the project requirement that subscribers should be able to record details of food intake and look back over their food diary.

---

5. progress_entries Table

The `progress_entries` table stores nutrition and health progress records.

Each progress entry can include:

- username
- date
- weight
- calories
- protein
- carbohydrates
- fat

This table supports the Progress Tracking feature.

Users can add progress entries and review their nutrition data over time.

Nutritionists can also use this data to understand how well their clients are doing.

This table is important for both Chloe and David:

- Chloe needs to understand her own nutrition progress.
- David needs to monitor client progress and provide advice.

---

6. macro_targets Table

The `macro_targets` table stores recommended nutrition targets set by nutritionists.

Each target can include:

- client username
- nutritionist username
- protein target
- carbohydrates target
- fat target
- calorie target
- updated date or timestamp

This table supports the Recommended Targets feature.

A nutritionist can set targets for a client, and the client can view those targets on their progress page.

This supports David’s need to set different targets for different clients.

It also supports Chloe because she can see clear nutrition goals and compare them with her own progress.

---

7. recipes Table

The `recipes` table stores recipe information.

Recipe data can include:

- recipe name
- ingredients
- calories
- protein
- carbohydrates
- fat
- cooking time
- difficulty
- public or private status
- owner or creator

This table supports the home cooking part of the project.

Users can view recipes, create recipes, and use recipe information to support healthier eating choices.

In the final version, recipe functionality also supports favourites, ratings, and recipe recommendations.

---

8. ingredients Table

The `ingredients` table stores ingredients linked to recipes.

A recipe can have multiple ingredients.

For example, a chicken bowl recipe may include:

- chicken
- rice
- vegetables
- sauce

This table supports recipe creation and ingredient-based filtering.

It is useful because one recipe can contain many ingredients, and the system needs to store those ingredients clearly.

---

9. chat_messages Table

The `chat_messages` table stores messages between clients and nutritionists.

Each message can include:

- sender or username
- message text
- whether the message was sent by a nutritionist
- timestamp

This table supports the messaging feature.

Clients can send messages to their assigned nutritionist, and nutritionists can reply.

This supports the requirement that nutrition specialists need ways to provide advice and encouragement to clients.

---

10. recipe_recommendations Table

The `recipe_recommendations` table stores recipe recommendations made by nutritionists.

It links together:

- client
- nutritionist
- recipe

This allows a nutritionist to recommend a recipe to a specific client.

This supports the project goal of providing nutritional advice and encouraging healthier food choices.

It also supports the secondary home cooking goal, because users can receive recipe suggestions instead of relying only on ready meals.

---

11. favourites and ratings Tables

The `favourites` table stores recipes that users have saved as favourites.

The `ratings` table stores user ratings for recipes.

These tables support recipe interaction features.

They allow users to:

- save recipes they like
- rate recipes
- view useful recipe feedback

These features are linked to the home cooking part of the project.

---

12. Database Relationships

The main relationships in the database are:

| Relationship | Explanation |
|---|---|
| One user can have many meal records | A client may log many meals over time. |
| One user can have many progress entries | A client may record progress on different dates. |
| One nutritionist can have many clients | A nutritionist may support multiple clients. |
| One client can have recommended targets | A nutritionist can set targets for a client. |
| One recipe can have many ingredients | A recipe usually contains multiple ingredients. |
| One user can have many chat messages | Messages are stored as a conversation history. |
| One nutritionist can recommend many recipes | Nutritionists can recommend recipes to clients. |
| One user can favourite and rate many recipes | Users can interact with multiple recipes. |

These relationships help connect the database design to the main system features.

---

13. How the Database Supports System Features

The database supports the main features of the system in the following ways:

| Feature | Database Support |
|---|---|
| User login and registration | Supported by the `users` table. |
| User roles | Supported by the `role` field in the `users` table. |
| Food diary | Supported by the `meals` table. |
| Progress tracking | Supported by the `progress_entries` table. |
| Recommended targets | Supported by the `macro_targets` table. |
| Nutritionist dashboard | Uses users, progress entries, meals, and targets. |
| Messaging | Supported by the `chat_messages` table. |
| Recipes | Supported by the `recipes` and `ingredients` tables. |
| Favourites and ratings | Supported by the `favourites` and `ratings` tables. |
| Recipe recommendations | Supported by the `recipe_recommendations` table. |

---

14. Link to Personas

This database design supports Chloe because she needs to:

- record meals
- view her food diary
- track nutrition progress
- view recommended targets
- use recipes
- receive advice from a nutritionist

This database design supports David because he needs to:

- view assigned clients
- check client progress
- set nutrition targets
- send messages
- recommend recipes

The database therefore supports both the normal user experience and the nutritionist workflow.

---

15. Future Improvements

The current database design supports the main system features. In future development, some areas could be improved further.

Possible future improvements include:

- calculating meal nutrition values automatically from food names
- improving password security with stronger password hashing
- making recipe recommendations more automatic based on missing nutrients
- storing target history over time
- adding more detailed audit logs
- allowing nutritionists to view full meal diary evidence for each client

These improvements would make the system more secure, more useful for nutritionists, and easier for clients to use.