# MealMind AI — Coding Rules for Future Agents

## Project Rules
- Keep this project in planning mode unless a request explicitly asks for implementation.
- Do not invent features that are not listed in the project requirements.
- Preserve the separate client and server repository structure.
- Use TypeScript in both frontend and backend.
- Use MongoDB as the database.
- Use JWT authentication and Google login.
- Use TanStack Query for client data fetching.
- Use Tailwind CSS with daisyUI for UI styling.
- Use Recharts where analytics or summary visuals are needed.
- Use Gemini API for AI features.

## Product Constraints
- Build a fully responsive experience.
- Do not use lorem ipsum.
- Limit the design palette to three main colors plus one neutral.
- Keep recipe cards visually consistent with fixed dimensions and border radius.
- Show four recipe cards per row on large desktop screens.
- Use skeleton loaders for loading states.
- Keep recipe details public.
- Protect add recipe and manage recipe pages.

## Data and API Expectations
- Follow the entity model in DATABASE_DESIGN.md.
- Follow the endpoint structure in API_DESIGN.md.
- Protect mutation routes with JWT.
- Keep personalization and chat features grounded in user preferences and stored recipe data.

## AI Agent Expectations
- The personalization agent must read preferences, search recipes, apply filters, rank results, explain recommendations, and store interactions.
- The chat assistant must retain conversation history, understand follow-up messages, search recipes through backend tools, recommend recipes, suggest meal plans, and provide follow-up questions.

## Implementation Guidance
- Prefer small, focused changes.
- Keep code simple and maintainable.
- Match the existing documentation before introducing new behavior.
- Update this file if project requirements change.
