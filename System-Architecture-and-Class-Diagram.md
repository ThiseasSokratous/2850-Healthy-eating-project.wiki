System Architecture and Class Diagram

This page explains the main system structure for the Good Food and Healthy Eating project.

It shows how the frontend pages, backend services, data models, and database layer work together to support the main features of the application.

---

1. System Overview

The system is structured around two main user roles:

- client
- nutritionist

Clients use the system to record meals, track nutrition progress, view recipes, receive recommended targets, and communicate with a nutritionist.

Nutritionists use the system to view clients, check progress data, send advice, manage recipes, and recommend recipes to clients.

The system can be understood as four main layers:

| Layer | Purpose |
|---|---|
| Frontend pages | Provides the user interface for clients and nutritionists. |
| Backend services | Handles system logic such as users, meals, progress, recipes, and chat. |
| Data models | Represents the main objects used in the system. |
| Database layer | Stores user accounts, meals, progress data, recipes, targets, and messages. |

---

2. Frontend Pages

The frontend provides different pages for clients and nutritionists.

Client-facing pages include:

- registration and login pages
- client dashboard
- meal log or food diary page
- progress tracking page
- recipes page
- chat page

Nutritionist-facing pages include:

- nutritionist dashboard
- client list page
- client progress view
- messaging page
- recipe management page
- target setting page

The frontend allows users to interact with the main features without needing to understand the backend or database structure.

---

3. Backend Services

The backend services contain the main logic of the system.

The main services include:

| Service | Purpose |
|---|---|
| UserService | Handles user accounts, login, registration, and roles. |
| MealService | Handles meal logging, meal history, filtering, editing, and deleting meals. |
| ProgressService | Handles nutrition progress records and progress tracking. |
| RecipeService | Handles recipe creation, recipe retrieval, favourites, ratings, and recommendations. |
| ChatService | Handles messages between clients and nutritionists. |
| DatabaseFactory | Sets up and connects the application to the database. |

Each service is responsible for one main area of the application. This helps keep the system organised and makes the code easier to understand.

---

4. Data Models

The system uses data models to represent the main types of information used by the application.

Important models include:

| Model | Purpose |
|---|---|
| User | Represents a client or nutritionist account. |
| Meal | Represents a food diary entry. |
| ProgressEntry | Represents nutrition and health progress data. |
| Recipe | Represents a recipe with nutrition information. |
| Ingredient | Represents ingredients used in recipes. |
| ChatMessage | Represents a message between a client and a nutritionist. |
| MacroTarget | Represents recommended nutrition targets set by a nutritionist. |

These models help connect the frontend, backend services, and database.

---

5. Database Layer

The database layer stores the information that needs to remain available after the application is closed.

The database supports:

- user accounts
- user roles
- meal records
- nutrition progress entries
- recommended macro targets
- recipes
- ingredients
- favourites
- ratings
- chat messages
- nutritionist-client relationships

The database layer is important because most main features depend on saved data.

For example:

- meal logging depends on saved meal records
- progress tracking depends on saved progress entries
- messaging depends on saved chat messages
- recipe recommendations depend on saved recipe and user information
- nutritionist features depend on linked client and nutritionist data

---

6. Class Diagram

The following diagram shows the main services, models, and relationships in the system.

```mermaid
classDiagram
    class DatabaseFactory {
        +init()
    }

    class UserService {
        +userExists(username)
        +getRole(username)
    }

    class MealService {
        +listMeals(username)
        +addMeal()
        +editMeal()
        +deleteMeal()
    }

    class ProgressService {
        +getEntriesForUser(username)
        +addProgressEntry()
    }

    class RecipeService {
        +getRecipesForUser(username)
        +createRecipe()
        +recommendRecipe()
    }

    class ChatService {
        +getMessagesForUser(username)
        +addMessage()
    }

    class User {
        +username
        +password
        +role
    }

    class Meal {
        +date
        +mealType
        +foodName
        +calories
        +protein
        +carbs
        +fat
    }

    class ProgressEntry {
        +date
        +weight
        +calories
        +protein
        +carbs
        +fat
    }

    class Recipe {
        +name
        +calories
        +protein
        +carbs
        +fat
        +difficulty
        +cookingTime
    }

    class Ingredient {
        +name
        +amount
    }

    class ChatMessage {
        +sender
        +message
        +isNutritionist
        +timestamp
    }

    class MacroTarget {
        +clientUsername
        +nutritionistUsername
        +proteinTarget
        +carbsTarget
        +fatTarget
        +calorieTarget
    }

    DatabaseFactory --> UserService
    DatabaseFactory --> MealService
    DatabaseFactory --> ProgressService
    DatabaseFactory --> RecipeService
    DatabaseFactory --> ChatService

    UserService --> User
    MealService --> Meal
    ProgressService --> ProgressEntry
    RecipeService --> Recipe
    RecipeService --> Ingredient
    ChatService --> ChatMessage
    ProgressService --> MacroTarget

    User "1" --> "*" Meal
    User "1" --> "*" ProgressEntry
    User "1" --> "*" ChatMessage
    User "1" --> "*" MacroTarget
    Recipe "1" --> "*" Ingredient
```

---

7. How Data Moves Through the System

The system works by moving data between the frontend, backend services, and database.

Example 1: Meal Logging

1. The client enters meal information on the food diary page.
2. The frontend sends the meal data to the backend.
3. MealService processes the meal data.
4. The database stores the meal record.
5. The client can later view, filter, edit, or delete the meal record.

Example 2: Progress Tracking

1. The client records nutrition or progress data.
2. ProgressService stores the progress entry.
3. The progress page retrieves this data.
4. The client can view nutrition trends and compare progress with targets.
5. The nutritionist can use the progress data to give advice.

Example 3: Messaging

1. A client sends a message to their nutritionist.
2. ChatService stores the message.
3. The nutritionist can view the message in their chat interface.
4. The nutritionist can reply with advice or encouragement.
5. The conversation history remains available.

Example 4: Recipe Recommendation

1. A recipe is created or stored in the system.
2. RecipeService manages recipe information.
3. Nutritionists can recommend recipes to clients.
4. Clients can view recipe recommendations and use them to support healthier eating.

---

8. Link to Main Features

The system architecture supports the main project features in the following way:

| Feature | System Support |
|---|---|
| User registration and login | UserService and User model |
| Client and nutritionist roles | UserService and role field |
| Food diary | MealService and Meal model |
| Progress tracking | ProgressService and ProgressEntry model |
| Recommended targets | ProgressService and MacroTarget model |
| Recipes | RecipeService, Recipe model, and Ingredient model |
| Messaging | ChatService and ChatMessage model |
| Nutritionist dashboard | UserService, ProgressService, MealService, RecipeService, and ChatService |
| Database storage | DatabaseFactory and database tables |

---

9. Design Benefits

This structure has several benefits:

- Each service has a clear responsibility.
- Client and nutritionist workflows are separated.
- The database supports the main user journeys.
- Models help keep data organised.
- The system can be extended with more features later.
- Testing is easier because services can be checked separately.

---

10. Future Improvements

The system architecture could be improved further in future development.

Possible improvements include:

- separating frontend and backend responsibilities more clearly
- adding more detailed error handling
- improving password security
- adding stronger validation for user input
- storing target history over time
- making recipe recommendations more automatic
- adding more detailed tests for each service
- improving the structure of nutritionist-client assignments

These improvements would make the system more reliable, secure, and easier to maintain.