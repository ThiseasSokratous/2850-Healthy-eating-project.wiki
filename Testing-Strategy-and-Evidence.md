Testing Strategy and Evidence

This page records the testing strategy and testing evidence for the Good Food and Healthy Eating project.

The purpose of testing was to check that the main features matched the project requirements, user stories, acceptance criteria, and the needs of the main personas.

This page focuses on the testing strategy, available testing evidence, unit testing evidence, UI and UX testing evidence, and accessibility checking evidence.

---

1. Testing Aim

The main aims of testing were to check that:

- users could register and log in
- clients could use the meal log and food diary
- clients could view nutrition progress
- clients could view recommended targets
- clients could use recipes, favourites, and ratings
- clients could message a nutritionist
- nutritionists could view clients
- nutritionists could check client progress
- nutritionists could set recommended targets
- nutritionists could reply to client messages
- nutritionists could manage and recommend recipes
- the interface was clear and easy to use
- the system matched the planned user stories and acceptance criteria

Testing was linked to the main personas: Chloe, David, and Balthazar.

---

2. Testing Approach

We planned and used several types of testing.

| Testing Type | Purpose |
|---|---|
| Manual testing | To check the main user journeys through the interface. |
| Acceptance criteria testing | To check whether user stories were supported by the final system. |
| Unit testing | To check smaller parts of the system, such as services and models. |
| Service testing | To check backend service behaviour. |
| Model testing | To check data model behaviour and JSON serialisation. |
| UI and UX testing | To check whether the interface was understandable and usable. |
| Accessibility testing | To check the interface using WAVE and WCAG-related evidence. |

This helped us check the system from both a technical perspective and a user experience perspective.

---

3. Manual Testing Plan

A manual testing template was prepared to record the main user journeys.

The testing template included:

- test area
- user journey
- expected result
- actual result
- pass or fail outcome
- notes about issues found

The planned manual testing journeys included:

| Test Area | User Journey | Expected Result |
|---|---|---|
| Registration | A new user creates an account. | The account should be created successfully. |
| Login | A user logs in with valid details. | The user should be taken to the correct area based on their role. |
| Client role | A client logs in. | The client should access meal logging, progress, recipes, and chat. |
| Nutritionist role | A nutritionist logs in. | The nutritionist should access clients, progress, messages, and recipes. |
| Meal logging | A client records a meal. | The meal should be saved and shown in the food diary. |
| Meal history | A client views previous meals. | Previous meal records should be displayed clearly. |
| Meal filtering | A client filters meal records. | The correct filtered meal records should be shown. |
| Progress tracking | A client views progress. | Nutrition and macro progress should be displayed. |
| Recommended targets | A nutritionist sets targets. | The client should be able to view the recommended targets. |
| Messaging | A client sends a message. | The message should appear in the chat. |
| Nutritionist reply | A nutritionist replies to a client. | The client should be able to view the reply. |
| Recipes | A client views recipes. | Recipe cards and nutrition information should be displayed. |
| Recipe favourites | A client saves a recipe. | The recipe should be added to favourites. |
| Recipe ratings | A client rates a recipe. | The rating should be saved or shown in the recipe area. |
| Recipe management | A nutritionist manages recipes. | Recipes should be created, edited, deleted, or recommended. |

---

4. Acceptance Criteria Testing

Acceptance criteria testing was used to connect testing back to the user stories.

| User Story Area | Acceptance Criteria Checked |
|---|---|
| Food diary | Clients should be able to add meal records with nutrition information. |
| Food diary | Clients should be able to view previous meal records. |
| Food diary | Clients should be able to filter meal records. |
| Progress tracking | Clients should be able to view calories and macro information. |
| Recommended targets | Nutritionists should be able to set recommended macro targets. |
| Recommended targets | Clients should be able to view targets set by a nutritionist. |
| Messaging | Clients should be able to send messages to nutritionists. |
| Messaging | Nutritionists should be able to view and reply to client messages. |
| Recipes | Clients should be able to view recipe information. |
| Recipes | Clients should be able to favourite and rate recipes. |
| Recipes | Nutritionists should be able to manage and recommend recipes. |
| Roles | Clients and nutritionists should have different system views. |

This helped us check that the final system supported the planned requirements.

---

5. Unit Testing Evidence

Unit testing was used to check smaller parts of the system and confirm that important backend services worked as expected.

The unit tests covered several key areas of the project:

| Test File | Main Area Tested | What It Checked |
|---|---|---|
| RatingAndFavoriteServiceTest | Recipe ratings and favourites | Checked that users can rate recipes, update ratings, add favourites, remove favourites, and keep favourites separate between users. |
| ChatServiceTest | Messaging between clients and nutritionists | Checked that messages are saved with the correct sender and text, conversations are returned in chronological order, and nutritionists can see clients who have messaged them. |
| MacroTargetAndRecommendationServiceTest | Macro targets and recipe recommendations | Checked that nutritionists can set and update macro targets, targets stay separate between clients, and recipe recommendations only appear for the correct client. |
| DeleteAccountIntegrationTest | Account deletion and user relationships | Checked that deleting a nutritionist removes that account but does not delete linked client accounts, and that the client is safely unlinked. |
| UserServiceTest | User registration, login, and account management | Checked that new users can register, duplicate usernames are rejected, login works with correct credentials and fails with wrong ones, clients can be linked to nutritionists, and deleting a nutritionist unlinks their clients without deleting them. |
| RecipeServiceTest | Recipe creation, visibility, deletion, and filtering | Checked that recipes are saved with all fields, clients can only see public recipes, owners can delete their own recipes, and ingredient filtering works case-insensitively. |
| ProgressServiceTest | Progress entry logging and retrieval | Checked that progress entries are saved with all fields, entries are only returned for the correct user, entries come back in chronological order, entries can be updated, and entries can be deleted. |
| MealServiceTest | Meal logging, filtering, and management | Checked that meals are saved with all fields, null dates default to today, meals can be filtered by date range and meal type, meals can be updated, and meals can be deleted. |

These tests were useful because they checked important services that support the main user journeys in the system.

The tests also helped show that different parts of the system were kept separate. For example, one user's favourites should not affect another user's favourites, one client's macro targets should not affect another client's targets, and recipe recommendations should only appear for the correct client.

---

6. Rating and Favourite Testing

The rating and favourite tests checked whether recipe interaction features worked correctly.

The tests checked th
[TestsPassing.pdf](https://github.com/user-attachments/files/27521584/TestsPassing.pdf)
[TestsPassing.pdf](https://github.com/user-attachments/files/27521584/TestsPassing.pdf)
at:

- a client can add a valid rating to a recipe
- rating the same recipe again updates the existing rating instead of creating a duplicate
- a recipe with no ratings returns an average rating of zero
- a client can add a recipe to favourites
- a client can remove a recipe from favourites
- one user's favourites do not affect another user's favourites list

This testing links to the recipe features used by clients such as Chloe and Balthazar.

It supports the requirement that users should be able to view, save, and interact with recipes.
[TestsPassing.pdf](https://github.com/user-attachments/files/27521595/TestsPassing.pdf)
---

7. Chat Service Testing

The chat tests checked the messaging feature between clients and nutritionists.

The tests checked that:

- a message is saved with the correct sender
- the message text is stored correctly
- the system correctly records whether the sender is a client or nutritionist
- messages are returned in chronological order
- nutritionists can see clients who have started conversations with them

This testing links directly to the communication feature between clients and nutrition specialists.

It supports Chloe and Balthazar because they need to contact a nutritionist for advice.

It also supports David because he needs to view and reply to client messages.

---

8. Macro Target and Recommendation Testing

The macro target and recommendation tests checked whether nutritionists could support clients with goals and recipe advice.

The tests checked that:

- a nutritionist can set macro targets for a client
- the target stores protein, carbohydrates, fat, and calories correctly
- setting a target again updates the existing target
- different clients have separate target values
- a nutritionist can recommend a recipe to a client
- a client can view recommended recipes
- recommendations do not appear for the wrong client

This testing supports the nutritionist workflow because David needs to set targets and recommend suitable recipes.

It also supports client users because Chloe and Balthazar need personalised advice, target information, and recipe support.

---

9. Delete Account Integration Testing

The delete account integration test checked what happens when a nutritionist account is deleted.

The test created a small linked scenario with:

- a nutritionist account
- a client account
- a nutritionist-client assignment
- progress data
- meal data
- chat messages

The test then deleted the nutritionist account and checked that:

- the nutritionist account was removed
- the client account still existed
- the client was no longer linked to the deleted nutritionist

This was important because deleting one account should not accidentally remove another user's data.

This test helped check that the system handled linked user relationships more safely.

---

10. Model Testing

Model testing focused on checking that important data models behaved correctly.

This was important because the system uses structured data for features such as:

- meals
- ingredients
- recipes
- progress records
- messages

Examples of model testing included checking that model objects could be converted into JSON and then converted back into usable objects.

This helped confirm that data could be stored, sent, and read correctly by the system.

---

11. Service Testing

Service testing focused on the main backend service classes.

| Service | What Was Checked |
|---|---|
| UserService | Whether users and roles could be checked. |
| MealService | Whether meal records could be retrieved. |
| ProgressService | Whether progress entries could be retrieved. |
| ChatService | Whether messages could be added or retrieved. |
| RecipeService | Whether recipes could be created or retrieved. |
| RatingService | Whether recipe ratings could be saved and updated. |
| FavoriteService | Whether favourite recipes could be added and removed. |
| MacroTargetService | Whether nutritionists could set and update macro targets. |
| RecommendationService | Whether recipes could be recommended to the correct client. |

This supported the main system features because these services connect the user interface to the stored data.

---

12. UI and UX Testing

UI and UX testing focused on whether the system was understandable for both user roles.

The interface was checked for:

- clear navigation
- clear page sections
- readable recipe cards
- understandable progress information
- clear login and registration forms
- separate client and nutritionist views
- easy access to chat, recipes, progress, and meal logging

The UI was improved during development to make the final version more polished, clearer, and easier to use.

---

13. Accessibility Testing

Accessibility testing was carried out using WAVE and WCAG-related checks.

The accessibility review looked for issues such as:

- unclear labels
- missing form labels
- contrast issues
- unclear page structure
- unclear buttons or icons
- form fields that were difficult to understand

After reviewing the accessibility feedback, the UI was improved by using:

- clearer headings
- clearer form fields
- more consistent buttons
- improved visual hierarchy
- clearer navigation tabs
- more readable cards and sections

The final UI evidence includes WAVE accessibility screenshots for the client dashboard, recipe collection, progress page, meal log, nutritionist chat, client list, client conversations, and recipe manager pages.

---

14. UX Testing Plan

The UX testing focused on whether users could complete the main tasks without confusion.

The planned UX testing log included:

| Field | Meaning |
|---|---|
| Participant | The person completing the test. |
| Role Tested | Whether the test used the client or nutritionist role. |
| Task | The user journey being tested. |
| Outcome | Whether the task was completed. |
| Time Taken | How long the task took. |
| Errors | Any mistakes or confusion during the task. |
| Notes | Extra comments about usability. |

Example UX tasks included:

- logging in as a client
- logging a meal
- viewing progress
- opening recipes
- saving a favourite recipe
- sending a message to a nutritionist
- logging in as a nutritionist
- viewing client progress
- replying to a message
- managing or recommending a recipe

This testing was designed to check whether the main user journeys were clear and efficient.

---

15. Testing Evidence Available

The testing evidence available for the project includes:

- manual testing template
- user journey testing structure
- acceptance criteria linked to user stories
- unit test code
- rating and favourite testing evidence
- chat service testing evidence
- macro target and recommendation testing evidence
- delete account integration testing evidence
- model testing evidence
- service testing evidence
- UI and UX review evidence
- WAVE accessibility checking evidence
- UI before and after comparison evidence

This evidence shows that testing was considered across functionality, backend behaviour, UI design, and accessibility.

---

16. Link to Personas

Testing was linked to the main personas.

For Chloe, testing focused on whether a client could:

- log meals
- view meal history
- track nutrition progress
- view recommended targets
- use recipes
- save or rate recipes
- communicate with a nutritionist

For David, testing focused on whether a nutritionist could:

- view clients
- check client progress
- set targets
- reply to messages
- manage recipes
- recommend recipes

For Balthazar, testing focused on whether a fitness-focused client could:

- browse recipes
- save favourite recipes
- view nutrition information
- use recipe features quickly
- contact a nutritionist for advice

This helped ensure that the testing strategy matched the needs of the main user groups.

---

17. Issues Found and Improvements

During testing and review, several areas were identified for improvement.

| Issue or Risk | Improvement |
|---|---|
| Some UI areas looked basic in earlier versions. | The final UI was improved with clearer dashboards, spacing, and cards. |
| Some navigation areas could be unclear. | Tab-based navigation was used to separate key features. |
| Some forms needed clearer structure. | Login, registration, and recipe forms were improved. |
| Accessibility issues were identified. | WAVE and WCAG-related feedback was used to improve labels, layout, and structure. |
| Testing was completed close to the deadline. | This was recorded as an improvement point for future projects. |
| Some testing evidence needed clearer explanation. | Unit test and testing evidence was documented in the Wiki. |

---

18. Future Testing Improvements

If we continued the project, we would improve testing by:

- recording final pass and fail results more clearly
- running tests earlier during development
- adding more automated unit tests
- testing invalid user input
- testing more edge cases
- testing on different screen sizes
- testing with more real users
- recording bugs and fixes in a more structured way
- linking every test directly to a user story or acceptance criterion

These improvements would make the testing process stronger and help identify problems earlier.
[DeleteAccountIntegrationTest (3).txt](https://github.com/user-attachments/files/27516150/DeleteAccountIntegrationTest.3.txt)
[MacroTargetAndRecommendationServiceTest (3).txt](https://github.com/user-attachments/files/27516154/Mac
[ChatServiceTest (3).txt](ht
[RatingAndFavoriteServiceTest (2).txt](https://github.com/user-attachments/files/27516163/RatingAndFavoriteServiceTest.2.txt)
tps://github.com/user-attachments/files/27516158/ChatServiceTest.3.txt)
roTargetAndRecommendationServiceTest.3.txt)
