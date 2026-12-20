# LookBook-AI

AI-powered outfit recommendation platform. Upload a clothing photo, and LookBook-AI analyzes it, matches items from a product catalog using its own scoring engine, and explains why the outfit works.

> **Status:** in development. Sprint 1 is in progress.

## Planned features

- Clothing image analysis with the Gemini API (category, color, pattern, style, occasion)
- Recommendation engine in Java: filtering, compatibility scoring and budget enforcement
- AI-written explanations for every outfit
- User accounts, profiles and style preferences (Sprint 2)
- AI stylist chat with tool calling (Sprint 2)
- Later: a custom-trained clothing classifier compared against Gemini

## Design principle

AI understands and explains. The backend decides. Gemini interprets images and writes explanations, while the Java backend enforces the budget, filters products and ranks the results.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Tailwind CSS (Vite) |
| Backend | Java 21, Spring Boot |
| Database | PostgreSQL, Flyway |
| AI | Gemini API |
| Tooling | Docker Compose, Maven, GitHub |

## Project structure

```
backend/    Spring Boot application
frontend/   React application
docs/       Documentation and diagrams
```

## Running locally

Prerequisites: JDK 21, Node.js 20+, Docker Desktop.

1. Start the database: `docker compose up -d`
2. Set the environment variable `GEMINI_API_KEY` with your own key from Google AI Studio.
3. Start the backend (port 8090): `cd backend` then `./mvnw spring-boot:run`
4. Start the frontend: `cd frontend`, run `npm install`, then `npm run dev`

Full setup instructions, architecture diagram and screenshots will be added as the project grows.