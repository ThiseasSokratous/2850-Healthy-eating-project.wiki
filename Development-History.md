Development History

This page records how our project developed over time. It shows the main features added during development and explains how each stage contributed to the final system.

---

Development Summary Table

| Order | Commit / Version | Main Change | Notes |
|---|---|---|---|
| 1 | functioning_database | Backend and database foundation | We added the first working backend and database structure, including `users`, `recipes`, `ingredients`, `progress_entries`, and `chat_messages` tables. |
| 2 | nutritionist | Nutritionist role support | We added client / nutritionist role distinction and created the first version of the nutritionist dashboard. |
| 3 | t | Small maintenance update | This was a small project update during development. |
| 4 | Recommended Targets | Recommended nutrition targets and client management | We added client-nutritionist assignment and allowed nutritionists to set recommended protein, carbs, fat, and calorie targets. |
| 5 | Merge branch main | Code merge | We merged previous work into the main branch as part of our Git workflow. |
| 6 | saving copy | Meal Log / Food Diary | We added meal logging, allowing users to record meals, view history, filter records, and edit or delete meal records. |
| 7 | messaging system | Messaging support | We developed and confirmed messaging support between clients and nutritionists. |
| Final | Final Version / Final Push | Final system integration | We integrated food diary, progress tracking, nutritionist dashboard, recommended targets, two-way messaging, recipe management, favourites, ratings, and recipe recommendations. |

---

1. Commit 1: functioning_database

At this stage, we added the first backend and database foundation for the project.

The backend included:

- `Database.kt`
- `UserService.kt`
- `ProgressService.kt`
- `RecipeService.kt`
- `ChatService.kt`

The database included the following main tables:

- `users`
- `recipes`
- `ingredients`
- `progress_entries`
- `chat_messages`

This gave the project a working structure for storing users, recipes, ingredients, progress data, and chat messages.

This was an important early step because many later features depended on saved data. For example, users needed accounts, progress records, recipe information, and messages to be stored between sessions.

Relationship to project requirements:

This stage supported the core requirement for users to monitor their diet and nutrition progress.

It also created the foundation for nutrition specialist features, because progress data and messages could later be used to support advice and encouragement.

Relationship to personas:

This supported Chloe because she needs to record and view her nutrition and health progress.

This also supported David because he needs access to user progress data so he can provide advice based on dietary evidence.

Further development:

After creating the backend and database foundation, the next stage was to add support for a separate nutritionist role and dashboard.

---

2. Commit 2: nutritionist

At this stage, we added support for the nutritionist role.

The system started to distinguish between two user types:

- client
- nutritionist

Users could select a role during registration, and the system could identify whether the logged-in user was a normal client or a nutritionist.

We also added the first version of the `nutritionist.html` dashboard page.

Relationship to project requirements:

The project brief explains that the system should support both members of the public and professionals with expertise in health and nutrition.

This stage supported that requirement by introducing a separate nutritionist user role.

Relationship to personas:

This feature is strongly linked to David’s persona.

David is a nutrition specialist who needs a separate login identity and dashboard to manage users, review progress, and provide advice.

Further development:

After adding the nutritionist role, the next stage was to continue building the nutritionist workflow, including client management and target setting.

---

3. Commit 3: t

This was a small maintenance update during development.

Although this stage did not introduce a major new feature, it was part of the normal development process while preparing the project for later functionality.

Relationship to project requirements:

This update helped maintain the project while development continued.

Relationship to personas:

This stage did not directly change the user experience for Chloe or David, but it formed part of the project’s ongoing Git history.

Further development:

After this update, we continued development by adding recommended nutrition targets and stronger nutritionist-client management.

---

4. Commit 4: Recommended Targets

At this stage, we added recommended nutrition target functionality and improved the relationship between nutritionists and clients.

The system introduced a macro target structure, allowing nutritionists to set recommended targets for clients, including:

- protein
- carbohydrates
- fat
- calories

We also added functionality for clients to choose their nutritionist and for nutritionists to view their assigned clients.

Nutritionists could view a client’s progress data and set recommended macro targets.

Clients could then see the recommended targets set by their nutritionist on the progress page.

Relationship to project requirements:

This stage supported the core project goal of diet monitoring and nutritional advice.

It allowed nutritionists to observe client progress and provide personalised nutrition targets.

This also matched the requirement that health professionals need to manage clients, observe how well clients are doing, and provide advice.

Relationship to personas:

This strongly supported David because he needs to manage clients, review their progress, and set different targets for different users.

This also supported Chloe because she can view recommended targets and better understand how to improve her diet.

Further development:

After adding recommended targets, we continued by merging work into the main branch and then adding a dedicated food diary feature.

---

5. Commit 5: Merge branch main

At this stage, we merged previous work into the main branch as part of our Git workflow.

This helped bring together the work completed so far and kept the project organised.

Relationship to project requirements:

Although this was mainly a Git workflow step, it supported the project by keeping the codebase up to date and ready for further development.

Relationship to personas:

This stage did not directly change the user experience, but it helped prepare the project for the next user-facing feature.

Further development:

After merging the existing work, we moved on to the Meal Log / Food Diary feature.

---

6. Commit 6: saving copy

At this stage, we added the Meal Log / Food Diary feature.

The system introduced food intake logging, allowing users to record specific meal details.

Users could record:

- date
- meal type
- food name
- calories
- protein
- carbohydrates
- fat

Meal types included:

- breakfast
- lunch
- dinner
- snack

The system also supported:

- viewing meal history
- filtering meal records by date
- filtering meal records by meal type
- editing meal records
- deleting meal records

Relationship to project requirements:

This was one of the most important development stages because it directly supported a core requirement from the project brief:

Subscribers should be able to record details of food intake and look back over this food diary.

In other words, users should be able to record what they eat and review their food diary.

Relationship to personas:

This strongly supported Chloe because she needs to record what she eats at each meal and review her eating habits over time.

This also supported David because nutritionists need dietary evidence in order to provide useful advice.

Further development:

After adding the Meal Log / Food Diary feature, we continued by strengthening messaging support between clients and nutritionists.

---

7. Commit 7: messaging system

At this stage, we worked on messaging support between clients and nutritionists.

The system included messaging-related files such as:

- `ChatService.kt`
- `chat.html`
- `chat.js`
- chat-related API routes

These files support communication between clients and nutritionists.

The messaging feature allows clients to contact their nutritionist and allows nutritionists to provide advice, tips, and encouragement.

Relationship to project requirements:

Messaging supports the requirement for nutrition specialists to provide advice and encouragement to clients.

This matches the project requirement that health professionals need ways to support and advise their clients.

Relationship to personas:

This supports David because he needs to send advice, tips, and encouragement to clients.

This also supports Chloe because she can receive feedback and advice from her nutritionist.

Further development:

After working on messaging, we moved toward the final integrated version of the system.

---

8. Final Version / Final Push

This section summarises the final system features included in the final pushed version of the project.

The final version integrated and improved several major features.

The final system included:

- user registration and login
- client and nutritionist role distinction
- meal log / food diary
- progress tracking
- recommended macro targets
- nutritionist dashboard
- two-way messaging
- recipe creation and management
- recipe favourites
- recipe ratings
- recipe recommendations

User features:

Clients can register and log in, record meals, track nutrition progress, view recommended targets, use recipe features, favourite and rate recipes, and communicate with their nutritionist.

Nutritionist features:

Nutritionists can access a separate dashboard, view assigned clients, review client progress, set recommended macro targets, communicate with clients, manage recipes, and recommend recipes to clients.

Meal Log / Food Diary:

The final version includes a clear food diary feature.

Users can record the date, meal type, food name, calories, protein, carbs, and fat for each meal.

Users can also view, filter, edit, and delete meal records.

This directly supports the core project requirement that subscribers should be able to record food intake and review their food diary.

Progress Tracking:

Users can record and view progress data, including weight, calories, protein, carbs, and fat.

This helps users monitor their diet and nutrition trends over time.

Recommended Targets:

Nutritionists can set recommended macro targets for clients.

Clients can view these targets on the progress page and compare them with their own nutrition data.

Messaging:

The final version supports two-way messaging between clients and nutritionists.

Clients can send messages to their assigned nutritionist, and nutritionists can view and reply to client conversations.

Recipe Features:

The final version supports recipe creation, ingredients, macro information, cooking time, difficulty, ingredient filtering, favourites, ratings, and recipe recommendations.

Nutritionists can also manage recipes and recommend recipes to clients.

Relationship to project requirements:

The final version covers the main project goals well: food logging, nutrition tracking, nutritional advice, and nutritionist support.

Recipe management and recipe recommendations also support the secondary project goal of encouraging home cooking.

Relationship to personas:

The final version supports Chloe because she can log meals, view progress, see recommended targets, use recipes, and receive advice.

The final version also supports David because he can view clients, monitor progress, set targets, send messages, and recommend recipes.

Future improvements:

Some areas could be improved further in future development:

- Meal nutrition data could be calculated automatically from food names.
- Recipe recommendations could become more automatic based on missing nutrients.
- Password security could be improved with stronger password hashing.
- Target history could be expanded so previous targets are stored and reviewed over time.
- Nutritionists could be given more detailed views of client food diary evidence.

Follow-up:

After completing the final version, the important features from this page can be linked to other Wiki pages, such as Requirements Gathering, Personas, User Stories, Database Design, Testing Strategy, and Change Log.