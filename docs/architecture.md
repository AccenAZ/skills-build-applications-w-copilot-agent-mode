# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode to finish the application safely.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be valid references. Return `points` and `occurredAt` on created and listed records. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches the user's goal or recent activity pattern, and includes a human-readable reason. |

## Implementation decisions

Record your plan here before editing code.

- **Presentation tier decision:** Build route-level React components for Activities, Teams, Leaderboard, and Workouts under `frontend/src/components`. Centralize fetch logic in `frontend/src/api`, use relative `/api` URLs by default, and render loading, empty, error, and populated states accessibly.
- **Logic tier decision:** Keep HTTP concerns in `backend/src/routes/api.ts` and domain operations in `backend/src/services/octofitService.ts`. Validate request IDs and required fields, map invalid input to `4xx` responses, and let unexpected failures flow through the Express error handler.
- **Data tier decision:** Add required Mongoose validators and ObjectId references to `User`, `Team`, `Activity`, and `Workout`. Use `seed.ts` for representative, repeatable fixtures that preserve unrelated records and re-link seeded users to seeded teams without duplicating seeded records.
- **Activity tracking approach:** Validate `userId`, `teamId`, `type`, and positive `minutes`; verify that both ObjectIds exist; calculate a positive points value and set `occurredAt` on creation; return `user` and `team` ObjectIds as strings through JSON.
- **Team management approach:** Require a non-empty `name` and `mascot`, default `members` to an empty array, and accept valid existing member IDs. Return team name, mascot, and member IDs consistently for create and list operations.
- **Leaderboard approach:** Aggregate activities by team, sum `points`, sort teams descending, and assign a sequential 1-based `rank`. Prefer a team lookup/aggregation that produces no entries for teams without activities.
- **Workout suggestions approach:** Find the user by URL-decoded email, inspect that user's recent activities and fitness goal, select matching Workout documents, and return a reason that references the user's recent activity or goal. Return `404` for an unknown email.

## Test plan

Record the commands you run and what each failure means.

- **Data-tier command:** `npm run test:data --prefix octofit-tracker/backend`
  - Meaning: verifies Mongoose requirements, relationship fields, representative seed data, and idempotent re-seeding. Failures indicate missing validators or broken seed/relationship logic.
- **API command:** `npm run test:api --prefix octofit-tracker/backend`
  - Meaning: verifies the Express `/api/activities`, `/api/teams`, `/api/leaderboard`, and `/api/workouts/suggestions/:userEmail` contracts. Failures indicate route, service, validation, aggregation, or response-shape defects.
- **Frontend command:** `npm test --prefix octofit-tracker/frontend`
  - Meaning: verifies route rendering, loading and empty states, accessible API errors, data display, and the exact workout-suggestion email request.
- **Backend build command:** `npm run build --prefix octofit-tracker/backend`
  - Meaning: runs backend TypeScript type-checking. Failures indicate incorrect types or imports in models, routes, services, scripts, or configuration.
- **Frontend build command:** `npm run build --prefix octofit-tracker/frontend`
  - Meaning: runs frontend TypeScript type-checking and Vite production bundling. Failures indicate component, API-client, route, import, or bundling defects.
- **Implementation order:** run data tests first, then API tests, then backend build; implement and run frontend tests; finish with the frontend build and validation workflow.
