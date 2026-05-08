Requirements Gathering

This page records the main requirements for the Good Food & Healthy Eating project.

The purpose of this page is to show what the system needs to support, who the system is for, and how the main requirements connect to the personas, user stories, and planned features.

---

1. Project Aim

The aim of the project is to create a web application that supports healthier eating habits.

The main goal of the system is to support diet monitoring and provide nutritional advice based on dietary evidence.

The system should allow subscribers to record food intake, review their food diary, view nutrition trends, and receive useful feedback.

The system should also support nutrition specialists, who need to manage clients, view client progress, set targets, and provide advice or encouragement.

A secondary goal of the project is to support healthy home cooking through recipes, ingredients, and food recommendations.

---

2. Main User Groups

The system is designed for two main user groups:

- subscribers
- nutrition specialists

Subscribers are members of the public who want to improve their diet and track their eating habits.

Nutrition specialists are professionals who support subscribers by reviewing progress, setting targets, and giving advice.

---

3. Subscriber Requirements

Subscribers need the system to help them record, understand, and improve their diet.

Key subscriber requirements include:

- creating an account and logging in
- recording food intake
- viewing food diary history
- viewing nutrition progress and trends
- receiving feedback about diet
- receiving recipe recommendations based on missing nutrients
- receiving healthier ready meal suggestions when cooking is not practical
- using recipes to support healthier food choices
- finding recipes that use specific ingredients
- saving favourite recipes
- rating or commenting on recipes

These requirements connect strongly to Chloe’s persona.

Chloe wants to improve her diet, but she may lack time, confidence, ingredient knowledge, or cooking experience. She also needs a simple way to understand whether she is following nutritional guidelines.

---

4. Nutrition Specialist Requirements

Nutrition specialists need the system to help them manage clients and provide useful support.

Key nutrition specialist requirements include:

- logging in separately from standard users
- viewing assigned clients
- monitoring client progress
- viewing charts, progress bars, and trends
- setting nutrition or weight targets
- identifying when clients are not meeting goals
- sending messages, advice, or encouragement
- giving different targets to different clients

These requirements connect strongly to David’s persona.

David needs a clear and efficient way to monitor clients without manually reviewing large amounts of raw data.

---

5. Core Functional Requirements

The core functional requirements are the features most closely linked to the main project goal of diet monitoring and nutritional advice.

Core requirements include:

- user registration and login
- role distinction between subscriber and nutrition specialist
- food intake logging
- food diary history
- nutrition progress tracking
- charts, progress bars, or trends
- nutrition or weight targets
- nutrition specialist dashboard
- client monitoring
- messaging between nutrition specialists and subscribers

These features support the main purpose of the system: helping subscribers track their diet and allowing nutrition specialists to provide advice based on evidence.

---

6. Secondary Functional Requirements

The secondary requirements support the home cooking and healthy food choice side of the project.

Secondary requirements include:

- recipe recommendations
- recipes with instructions
- ingredient-based recipe search
- favourite recipes
- recipe ratings or comments
- recipe cost information
- recipe preparation time
- recipe difficulty scale
- healthy ready meal suggestions

These features support the secondary project goal of encouraging users to cook healthier meals where possible, while still supporting healthier choices when cooking is not practical.

---

7. Non-Functional Requirements

The system also needs to consider general quality requirements.

Important non-functional requirements include:

- the interface should be clear and easy to use
- users should only access features suitable for their role
- user data should be saved correctly
- users should receive clear feedback after actions
- navigation should be simple for both subscribers and nutrition specialists
- the system should handle basic errors without crashing
- the system should be suitable for demonstration and testing
- the system should support maintainable development as the project grows

These requirements are important because the system is intended for users with different levels of confidence, time, and technical knowledge.

---

8. Prioritisation and MVP Scope

The MVP focuses on the features most closely linked to the main project goal.

Must Have:

- user registration and login
- subscriber and nutrition specialist role distinction
- food intake logging
- food diary history
- nutrition progress tracking
- nutrition or weight targets
- nutrition specialist dashboard
- client monitoring

Should Have:

- messaging between subscribers and nutrition specialists
- charts, progress bars, and trends
- recipe recommendations based on nutritional needs
- ingredient-based recipe search

Could Have:

- healthy ready meal suggestions
- recipe favourites
- recipe ratings or comments
- recipe cost, preparation time, and difficulty information
- more automatic recipe recommendation logic

The MVP prioritises diet tracking, progress monitoring, and nutrition specialist support because these features are central to the main project goal.

Recipe features and ready meal suggestions support the secondary goal of encouraging healthy food choices and home cooking.

---

9. Requirement Links to Personas

Chloe’s needs are supported through:

- food intake logging
- food diary history
- nutrition progress tracking
- recipe recommendations
- healthy ready meal suggestions
- simple and informative trends
- recipe information such as time, cost, and difficulty

David’s needs are supported through:

- separate nutrition specialist login
- assigned client view
- client progress monitoring
- nutrition or weight target setting
- charts, progress bars, and trends
- messaging, tips, and encouragement

The requirements therefore support both sides of the service: the subscriber experience and the nutrition specialist workflow.

---

10. Requirement Links to User Stories

The requirements connect to the main user stories in the following ways:

| Requirement Area | Related User Story |
|---|---|
| Recipe recommendations based on missing nutrients | US1: Automatic Recipe Recommendations |
| Healthy ready meal alternatives | US2: Healthy Ready Meal Suggestions |
| Nutrition and weight targets | US3: Nutrition and Weight Targets |
| Charts, trends, monitoring, and advice | US4: Client Monitoring and Advice |

This shows how the project requirements connect to the user stories and acceptance criteria.

---

11. Requirement Links to System Features

The planned system features connect to the requirements in the following ways:

| Requirement Area | System Feature |
|---|---|
| Subscriber account access | Registration and login |
| Separate user types | Subscriber and nutrition specialist roles |
| Food intake evidence | Meal Log / Food Diary |
| Nutrition monitoring | Progress Tracking |
| Nutrition advice | Recommended Targets |
| Specialist support | Nutritionist Dashboard |
| Advice and encouragement | Messaging |
| Home cooking support | Recipes |
| Ingredient-based decisions | Ingredient Search |
| Recipe interaction | Favourites, Ratings, and Comments |

These links help show that system features were planned around user needs and project requirements.

---

12. Future Development

Some requirements could be developed further in future versions.

Possible future development includes:

- making recipe recommendations more automatic based on missing nutrients
- making ready meal suggestions clearer and more visible
- improving how nutrient deficiencies are explained to subscribers
- adding more detailed progress summaries for nutrition specialists
- adding stronger target history so nutritionists can review changes over time
- improving accessibility and usability after more user testing

These improvements would help the system better support both subscribers and nutrition specialists.