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

- Presentation tier decision: Keep React route components in `octofit-tracker/frontend/src` focused on rendering API state. Use `src/api/client.ts` for URL construction and fetch behavior, and expose loading, empty, success, and accessible error states for each capability.
- Logic tier decision: Keep Express route handlers thin and place validation and multi-model behavior in explicit TypeScript service functions under `octofit-tracker/backend/src/services`. Return deliberate 4xx responses for invalid identifiers or missing records.
- Data tier decision: Define required, typed fields and references in Mongoose schemas under `octofit-tracker/backend/src/models`. Use the shared database configuration and seed stable demo records with upserts without deleting or clearing existing user data.
- Activity tracking approach: Validate `userId` and `teamId` before querying, verify both references exist, and create an activity with computed positive points and an `occurredAt` timestamp. Reject malformed IDs and missing references as 4xx responses.
- Team management approach: Validate the required team name and mascot in the schema and service, default members to an empty array, preserve submitted team fields, and expose member IDs from both create and list responses.
- Leaderboard approach: Aggregate activity points by team, sort descending by total points, assign 1-based ranks, and return only `teamName`, `totalPoints`, and `rank`.
- Workout suggestions approach: Resolve the user by email, derive a matching focus from the user's fitness goal or recent activity pattern, select matching workout records, and include a reason that explains the suggestion. Return a 4xx for an unknown email.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Verifies Mongoose required fields, references, and idempotent seed preservation. Failures mean the schema or seed contract is incomplete before API work begins.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Verifies activities, teams, leaderboard, workout suggestions, and deliberate 4xx responses. Run only after data schemas and seed behavior pass.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Verifies routed data rendering and accessible loading, empty, and error states. Run after the API contract is stable.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Verifies TypeScript correctness for the data and logic tiers.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Verifies TypeScript and Vite production compilation for the presentation tier.
