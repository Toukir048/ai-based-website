# MealMind AI — Project Requirements

## Overview
MealMind AI is a full-stack recipe discovery and meal planning application. The product combines public recipe browsing with personalized recommendations and an AI chat assistant.

## Core Stack
- Frontend: React + Vite + TypeScript
- Backend: Express + TypeScript
- Database: MongoDB
- Authentication: JWT + Google login
- Data fetching: TanStack Query
- Styling: Tailwind CSS + daisyUI
- Charts: Recharts
- AI: Gemini API
- Repositories: separate client and server repositories

## Product Requirements
- Fully responsive UI
- No lorem ipsum content
- Use a maximum of three main colors plus one neutral
- Show four recipe cards per row on large desktop screens
- Keep recipe card dimensions and border radius consistent
- Use skeleton loaders for loading states
- Make recipe details publicly viewable
- Protect the add recipe and manage recipe pages

## Main Entities
- User
- Recipe
- Review
- Favorite
- Conversation
- Message
- UserPreference
- RecommendationInteraction

## AI Agent Features
1. Personalized Meal Recommendation Agent
   - Read user dietary preferences
   - Search recipes from MongoDB
   - Apply user filters
   - Rank recipes
   - Explain recommendations
   - Store likes, dislikes, and selections
   - Improve later recommendations

2. Context-Aware Meal Planning Chat Assistant
   - Store conversation history
   - Understand follow-up messages
   - Search application recipes through backend tools
   - Recommend recipes
   - Create meal-plan suggestions
   - Provide suggested follow-up questions

## Scope Guardrails
- Do not add unnecessary features beyond the requirements above.
- Keep implementation focused on recipe discovery, personalization, and AI-assisted planning.
