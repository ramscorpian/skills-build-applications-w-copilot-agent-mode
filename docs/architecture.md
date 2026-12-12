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

Keep presentation, logic, and persistence responsibilities in their respective tiers; do not add authentication.

- Presentation tier decision: Use React pages and the shared API client to display data, with accessible loading, empty, and error states. Use relative `/api` paths through the Vite proxy.
- Logic tier decision: Keep HTTP handling in Express routes and domain behavior in services. Validate requests and return deliberate 4xx responses for invalid input or missing resources.
- Data tier decision: Define validation, references, and defaults in Mongoose schemas. Seed stable demo records with idempotent upserts, preserve unrelated data, and reconcile previous team membership when moving a demo user.
- Activity tracking approach: Validate activity input and resolve the submitted user and team. Compute points and occurrence time, then persist the activity with its references.
- Team management approach: Validate the team name, preserve the submitted name and mascot, and store member references for creation and listing.
- Leaderboard approach: Sum persisted activity points per team, sort totals descending, and assign ranks starting at 1.
- Workout suggestions approach: Find the user by email and use their goal and recent activity to choose and explain a relevant workout; return a deliberate 4xx when no user matches.

## Test plan

Results recorded 2026-12-12:

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend` — **failed: 4/5 tests**. Four model-validation checks fail because expected required-field errors are missing; the seed/idempotency test passes.
- API command: `npm run test:api --prefix octofit-tracker/backend` — **failed: 4/4 tests**. Invalid activity/team requests return 501 instead of 400, the leaderboard is empty, and workout suggestions do not match the user's goal/activity.
- Frontend command: `npm test --prefix octofit-tracker/frontend` — **failed: 15/15 tests**. Expected API content/request behavior and loading, empty, and accessible error states fail across the pages.
- Backend build command: `npm run build --prefix octofit-tracker/backend` — **passed** (`tsc --noEmit`).
- Frontend build command: `npm run build --prefix octofit-tracker/frontend` — **passed** (TypeScript check and Vite production build).
