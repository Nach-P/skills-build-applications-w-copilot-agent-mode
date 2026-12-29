# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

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
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Implement focused React route components in `octofit-tracker/frontend/src/components` that use the shared API client, route-relative `/api` paths, and accessible loading, empty, success, and error states.
- Logic tier decision: Keep Express routes thin and place validation and business behavior in explicit TypeScript service functions in `octofit-tracker/backend/src/services`, with service errors mapped by the existing app error handler to deliberate 4xx responses.
- Data tier decision: Define required fields and relationships in Mongoose schemas, and use upsert-based seed data that preserves unrelated application records and reconciles demo team membership.
- Activity tracking approach: Validate Mongoose ObjectIds and verify that the referenced user and team exist before creating an activity; store submitted relationships, type, and minutes, plus positive computed points and an occurrence timestamp.
- Team management approach: Validate the team name and mascot through Mongoose and service input checks, default members to an empty array, and expose member ObjectIds in API responses.
- Leaderboard approach: Aggregate activity points by team in the service layer, sort descending by total points, and add 1-based ranks without adding identity or authentication behavior.
- Workout suggestions approach: Find the seeded or request-matched user by email, derive the primary focus from their fitness goal or recent activity, select matching workout data, and return a deliberate 404 when no user exists.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend` — verifies Mongoose required fields and idempotent seed behavior with sentinel data; failure indicates incomplete schema validation or unsafe seed reconciliation.
- API command: `npm run test:api --prefix octofit-tracker/backend` — verifies Express routes, service behavior, validation status codes, leaderboard ordering, and workout matching; failure indicates an incomplete logic-tier contract.
- Frontend command: `npm test --prefix octofit-tracker/frontend` — verifies route rendering, API requests, loading/empty/error states, and accessible content; failure indicates incomplete presentation behavior or API integration.
- Backend build command: `npm run build --prefix octofit-tracker/backend` — verifies the backend TypeScript implementation and type correctness; failure indicates a type or build-surface issue that must be corrected before progressing.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend` — verifies React/TypeScript compilation and Vite production bundling; failure indicates a presentation build or integration issue.
