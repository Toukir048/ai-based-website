# MealMind AI — API Design

## Base Conventions
- Use RESTful endpoints
- Return JSON
- Protect mutating routes with JWT authentication
- Public routes are allowed for recipe browsing and public details

## Authentication
- POST /auth/google
- POST /auth/logout
- GET /auth/me

## Recipes
- GET /recipes
- GET /recipes/:id
- POST /recipes
- PUT /recipes/:id
- DELETE /recipes/:id

## Reviews
- POST /recipes/:id/reviews
- PUT /reviews/:id
- DELETE /reviews/:id

## Favorites
- GET /favorites
- POST /favorites
- DELETE /favorites/:id

## Conversations and Messages
- POST /conversations
- GET /conversations/:id
- POST /conversations/:id/messages
- GET /conversations/:id/messages

## Preferences and Recommendations
- GET /preferences
- PUT /preferences
- POST /recommendations/personalized
- POST /assistant/chat

## Response Expectations
- Use consistent success and error envelopes
- Include relevant pagination metadata for list endpoints
- Return clear validation errors for invalid input
