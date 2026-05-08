User Stories and Acceptance Criteria

This page records the main user stories and acceptance criteria for the Good Food & Healthy Eating project.

The user stories describe the key needs of subscribers and nutrition specialists. They help connect the system features to user goals, project requirements, and the final implementation.

---

User Story Summary Table

| ID | User Story Area | Main User | Priority |
|---|---|---|---|
| US1 | Automatic recipe recommendations | Subscriber | Should Have |
| US2 | Healthy ready meal suggestions | Subscriber | Could Have |
| US3 | Nutrition and weight targets | Nutrition Specialist | Must Have |
| US4 | Client monitoring and advice | Nutrition Specialist | Must Have |

---

1. US1: Automatic Recipe Recommendations

As a subscriber,  
I can receive automatic recipe recommendations based on nutrients I am lacking,  
so that I can easily improve my diet without having to guess what my body needs to meet nutritional guidelines.

Relationship to persona:

This user story is linked to Chloe. Chloe wants to improve her diet, but she does not always know what to cook or what nutrients she may be missing. Recipe recommendations help her make better food choices.

Acceptance Criteria:

- Given that my logged food diary shows I am not hitting my daily protein target, when I view my dashboard, then the system automatically recommends recipes that are high in protein.
- Given I am viewing my nutritional progress, when I am consistently lacking a specific nutrient, then the system highlights this deficiency and provides a direct link to suitable meals.

Development link:

This story connects to progress tracking, recommended targets, and recipe recommendation features in the final system.

---

2. US2: Healthy Ready Meal Suggestions

As a subscriber,  
I can get suggestions for healthy ready meals,  
so that I can still make good nutritional choices even when I lack the time or energy to cook a full meal from scratch.

Relationship to persona:

This user story is linked to Chloe. Chloe often relies on ready meals because she may not have enough time, confidence, or energy to cook from scratch.

Acceptance Criteria:

- Given that I do not have the time to prepare a home-cooked meal, when I browse for quick food options, then the system suggests healthy ready meals as alternatives.
- Given I am looking at a suggested ready meal, when I select it, then I can log it to my food diary to keep tracking my diet accurately.

Development link:

This story supports the wider home cooking and healthy eating goal. It also connects to meal logging because users should still be able to track their diet even when they choose a ready meal.

---

3. US3: Nutrition and Weight Targets

As a nutrition specialist,  
I can set up specific targets for nutrition or weight,  
so that I can give different assignments for different targets to the pool of subscribers assigned to me.

Relationship to persona:

This user story is linked to David. David needs to support multiple clients and set different nutrition or weight targets depending on each client’s needs.

Acceptance Criteria:

- Given I am managing my clients, when I assign a new nutrition target to a specific subscriber, then that target is saved and active on their profile.
- Given I have set a target for a client, when I check their profile, then I can observe how well my client is doing against that specific goal.

Development link:

This story connects directly to the recommended macro targets feature. Nutritionists can set targets such as protein, carbohydrates, fat, and calories for clients.

---

4. US4: Client Monitoring and Advice

As a nutrition specialist,  
I can monitor the user system using charts, progress bars, and trends,  
so that I can send messages to users providing advice and encouragement.

Relationship to persona:

This user story is linked to David. David wants to quickly identify which clients are not meeting their targets without manually reading raw data.

Acceptance Criteria:

- Given I am reviewing a client’s dietary evidence, when they are not hitting a goal, then the charts and trends clearly show me this shortfall.
- Given I have identified a client needs help, when I use the communication tools, then I can send them specific tips and hints directly to their account.

Development link:

This story connects to the nutritionist dashboard, progress tracking, recommended targets, and messaging features. These features help David monitor clients and provide support.

---

5. Link to Personas

Chloe is a subscriber who wants to improve her diet. She needs to record food intake, review her food diary, understand her nutritional progress, and find practical food options that fit her time, cost, confidence, and cooking ability.

David is a nutrition specialist who manages clients. He needs to view client progress clearly, set targets, identify when clients are not meeting goals, and send advice or encouragement.

The user stories above reflect the needs of these two main personas.

---

6. Link to Final System

The final system supports several parts of these user stories:

| User Story | Related Final Feature |
|---|---|
| US1: Automatic Recipe Recommendations | Recipe recommendations, progress tracking, recommended targets |
| US2: Healthy Ready Meal Suggestions | Meal logging and healthy food choice support |
| US3: Nutrition and Weight Targets | Recommended macro targets set by nutritionists |
| US4: Client Monitoring and Advice | Nutritionist dashboard, progress tracking, messaging |

The final implementation focuses most strongly on nutrition targets, progress tracking, meal logging, messaging, and recipe recommendation features.

---

7. Future Improvements

Some user stories could be developed further in future versions.

Possible future improvements include:

- making recipe recommendations more automatic based on missing nutrients
- adding a clearer ready meal recommendation feature
- linking ready meal suggestions directly to meal logging
- adding more detailed charts and progress summaries for nutritionists
- improving how the system explains nutrient deficiencies to subscribers

These improvements would help the system better meet Chloe’s and David’s needs.