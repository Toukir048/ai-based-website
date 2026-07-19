# MealMind AI — Database Design

## Collection Overview
Use MongoDB collections that match the main product entities.

### 1. users
- _id
- name
- email
- googleId
- passwordHash (optional for Google-based accounts)
- avatarUrl
- role
- preferencesRef
- createdAt
- updatedAt

### 2. recipes
- _id
- title
- description
- ingredients
- instructions
- cuisine
- mealType
- prepTimeMinutes
- cookTimeMinutes
- servings
- tags
- imageUrl
- createdBy
- isPublic
- createdAt
- updatedAt

### 3. reviews
- _id
- recipeId
- userId
- rating
- comment
- createdAt

### 4. favorites
- _id
- userId
- recipeId
- createdAt

### 5. conversations
- _id
- userId
- title
- createdAt
- updatedAt

### 6. messages
- _id
- conversationId
- senderType
- senderId
- content
- metadata
- createdAt

### 7. user_preferences
- _id
- userId
- dietaryRestrictions
- allergies
- preferredCuisines
- dislikedIngredients
- favoriteMealTypes
- updatedAt

### 8. recommendation_interactions
- _id
- userId
- recipeId
- interactionType
- context
- createdAt

## Relationships
- recipes.createdBy -> users._id
- reviews.recipeId -> recipes._id
- reviews.userId -> users._id
- favorites.userId -> users._id
- favorites.recipeId -> recipes._id
- messages.conversationId -> conversations._id
- user_preferences.userId -> users._id
- recommendation_interactions.userId -> users._id

## Notes
- Index fields used in search and lookup, especially email, recipe title, tags, cuisine, and userId-based queries.
- Keep recipe content public by default unless explicitly marked private.
