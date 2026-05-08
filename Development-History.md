Development History

This page records the main development stages of the Good Food and Healthy Eating project.

Instead of listing individual commits, this page explains the project through feature-based development stages. Some implementation work was completed locally in IntelliJ before being combined with the final project files, so this page focuses on what was developed rather than the visible file history.

---

## Development Summary

| Stage | Area | Main Change |
|---|---|---|
| 1 | Project Foundation | Created the basic project structure and planned the main system features. |
| 2 | User Roles | Added support for client and nutritionist roles. |
| 3 | Database Foundation | Planned and created the main data structure for users, meals, recipes, progress, and messages. |
| 4 | Client Features | Added features for meal logging, progress tracking, recipes, and messaging. |
| 5 | Nutritionist Features | Added features for viewing clients, checking progress, setting targets, and replying to messages. |
| 6 | Recipe Features | Added recipe creation, recipe management, favourites, ratings, and recommendations. |
| 7 | Progress Tracking | Added daily and weekly nutrition progress information. |
| 8 | UI Improvements | Improved the client and nutritionist interfaces and reviewed accessibility. |
| 9 | Final Integration and Testing | Combined the main features, checked user journeys, and prepared the final version. |

---

## 1. Project Foundation

At the start of development, we planned the main purpose of the application.

The aim was to create a healthy eating system that could support both clients and nutritionists.

The early planning focused on:

- healthy eating support
- food diary features
- nutrition progress tracking
- recipe support
- communication between clients and nutritionists
- separate user roles

This stage helped us understand the main direction of the project before implementation started.

---

## 2. User Roles

We added support for two main user roles:

- client
- nutritionist

Clients needed access to features such as meal logging, progress tracking, recipes, and chat.

Nutritionists needed access to client information, client progress, messages, targets, and recipe management.

This was important because the two user types needed different interfaces and different functionality.

---

## 3. Database Foundation

We planned the database structure needed to support the system.

The database design included data for:

- users
- nutritionists
- assignments
- food logs
- nutrition records
- targets
- recipes
- ingredients
- favourites
- reviews
- messages

This stage was important because most of the system features depended on stored data.

For example, clients needed their meal history and progress data to be saved, while nutritionists needed access to client information so they could provide advice.

---

## 4. Client Features

We developed the main client-facing features.

These included:

- logging meals
- viewing meal history
- filtering food diary records
- viewing nutrition progress
- viewing recommended targets
- using recipes
- favouriting and rating recipes
- messaging a nutritionist

These features supported the client persona, Chloe, because she needed a simple way to track her eating habits, view progress, and receive guidance.

---

## 5. Nutritionist Features

We developed the main nutritionist-facing features.

These included:

- viewing clients
- checking client progress
- reviewing daily and weekly macro intake
- setting recommended nutrition targets
- viewing client messages
- replying to clients
- managing recipes
- recommending recipes to clients

These features supported the nutritionist persona, David, because he needed to monitor clients, give advice, and recommend suitable meals.

---

## 6. Recipe Features

We developed recipe features to support healthy home cooking.

The recipe information included:

- meal name
- ingredients
- calories
- protein
- carbohydrates
- fat
- difficulty
- cooking time

The final recipe features included:

- recipe creation
- recipe management
- recipe favourites
- recipe ratings
- recipe recommendations

This helped clients make better food choices and allowed nutritionists to recommend recipes based on client needs.

---

## 7. Progress Tracking

We added progress tracking so users could monitor their nutrition over time.

The system included progress information such as:

- calories
- protein
- carbohydrates
- fat
- weight
- daily progress
- weekly macro information

This helped clients compare their own nutrition data with recommended targets.

It also helped nutritionists understand whether clients were meeting their goals.

---

## 8. UI Improvements

We improved the user interface after the main features were planned and implemented.

The UI improvements focused on:

- clearer navigation
- better dashboard sections
- improved recipe cards
- clearer progress displays
- improved login and registration pages
- separate client and nutritionist interfaces

We also reviewed the UI using WAVE and WCAG-related accessibility checks.

This helped us identify issues such as unclear labels, contrast problems, form accessibility issues, and unclear page structure.

The updated UI made the system easier to use and more professional.

---

## 9. Final Integration and Testing

The final stage focused on combining the main features and checking that the system worked as expected.

The final system included:

- user registration and login
- client and nutritionist role distinction
- meal log and food diary
- progress tracking
- recommended macro targets
- nutritionist dashboard
- two-way messaging
- recipe creation and management
- recipe favourites
- recipe ratings
- recipe recommendations

Final checks included:

- checking the main user journeys
- checking acceptance criteria
- reviewing UI accessibility
- checking client features
- checking nutritionist features
- completing final documentation

By the end of this stage, the main project features were completed and prepared for submission.

---

## Relationship to Project Requirements

The final system supports the main project requirements by allowing clients to:

- record food intake
- review their food diary
- track nutrition progress
- view recommended targets
- use recipes
- communicate with a nutritionist

The system also allows nutritionists to:

- view clients
- check client progress
- set recommended targets
- reply to messages
- manage recipes
- recommend recipes

This means the final project supports both healthy eating tracking and nutritionist advice.

---

## Relationship to Personas

The final system supports Chloe because she can log meals, view progress, use recipes, see recommended targets, and receive advice from a nutritionist.

The final system supports David because he can view clients, monitor progress, set targets, send messages, and recommend recipes.

---

## Future Improvements

Some areas could be improved further in future development:

- Meal nutrition data could be calculated automatically from food names.
- Recipe recommendations could become more automatic based on missing nutrients.
- Password security could be improved with stronger password hashing.
- Target history could be expanded so previous targets can be reviewed.
- Nutritionists could be given more detailed views of client food diary evidence.
- The development process could use more regular saved versions so progress is easier to track.