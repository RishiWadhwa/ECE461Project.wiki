# Frontend Design

How the React client in `haas-app/` is built, and why. This covers the MVP merged into `dev` in October 2026, plus the compile-time typing and error-handling changes on the `frontend` branch (not yet merged into `dev`).

## Pages

The app has three pages in one browser window. It has no tabs and no router.

| Page | Shown when | What it does |
| --- | --- | --- |
| **Sign In** (`SignInView`, `NewUserModal`) | Nobody is signed in | Sign in, or create an account from the New User popup (US-01, US-02) |
| **Projects** (`ProjectsView`) | Signed in, no project open | **Create Project** (name, description, ProjectID) or **Access Project** by ID (US-04, US-05) |
| **Hardware** (`ResourcesView`, `HardwareSetCard`) | A project is open | Capacity and availability of HWSet1/HWSet2 across the whole system, plus check-out and check-in for the open project (US-07 to US-10). "← Projects" goes back |

`ConnectionBanner` sits above every page and appears when the server can't be reached.

**For the MVP**, Access Project only opens a project: it checks the ID rules, then that the project exists (a 404 shows "Project not found"). It does not make the user a member. The My Projects list (US-06), the project members card and Join Project are **commented out, not deleted**, and marked `// MVP:` in `ProjectsView.tsx` so they can be turned back on as they were.

## Modules

| Module | Responsibility |
| --- | --- |
| `api.ts` | The only code that talks to the server. One function per route, an 8 s timeout, and errors turned into `ApiError` / `NetworkError`. Calls that send user input only accept validated types |
| `errors.ts` | The error classes (see below) and `errorMessage()`, which turns any error into display text |
| `validation.ts` | Input rules. Throws `ValidationError` with a message per field, and returns the checked value as a validated type |
| `math.ts` | `Integer`, `Double` and `Float` number classes |
| `session.ts` | Queue of in-flight hardware requests, wiped on sign-out |
| `connection.ts` | Tracks whether the server is reachable, and retries every 5 s while offline |
| `mock-api.ts`, `mock-db.ts` | **Dev only.** In-memory copy of the API so the frontend runs before Flask is ready |

## Design decisions

### One API module
Components never call `fetch` directly. Moving from the mock to Flask is one environment variable (`VITE_API_URL`), and route names live in one file. Every value on a page comes from these calls; nothing is hard-coded (R2-2).

### Pages from state, not a router
`App.tsx` picks the page from two values:
- no `userID` shows Sign In;
- no `projectID` shows Projects;
- otherwise it shows Hardware.

This adds no dependency. The trade-off is that the browser's Back button doesn't move between pages. `react-router` can be added later if that becomes a requirement.

### Errors as a class hierarchy, like Java exceptions
All the error types extend `AppError`:
- `ValidationError` carries one message per field (`userID`, `password`, `projectID`, `quantity`), so the page can show it under the right input.
- `ApiError` carries the HTTP status, with `isAuth()`, `isNotFound()`, `isConflict()` and `isServer()` helpers.
- `NetworkError` means no response at all (the server is down, or the request timed out).
- `NumberFormatError` comes from the number classes. It carries a `reason` (`"empty"`, `"decimal"`, `"invalid"` or `"outOfRange"`), so callers can react to the kind of failure without reading the message.

### Rules separate from error types
`errors.ts` defines what an error is; `validation.ts` decides when to throw one. Rule messages live in `validation.ts`; the messages for a quantity that isn't a number live in `HardwareSetCard.tsx` (see below).

| Rule | Value |
| --- | --- |
| userID | at least 3 characters, letters and digits only |
| password | at least 8 characters |
| ProjectID | at least 8 characters, letters and digits only |
| quantity | a whole number, greater than 0, no more than what's available (check-out) |

### Validation on both sides
The client checks input so users get feedback immediately. The server **must** repeat every check, because anyone can call the API directly. The mock API already does, returning 400, so this behavior is tested now.

### Explicit number classes instead of `Number()`
JavaScript's `Number()` accepts input a user wouldn't mean: `""` becomes 0, `"1e3"` becomes 1000, `"0x10"` becomes 16. The frontend and mock API never call it. Instead, `math.ts` has Java-style value classes:

- Each class has a **private constructor** and two factories:
  - `valueOf(text)` for typed text;
  - `of(n)` for numbers from the API.

  Both throw `NumberFormatError`, so any instance that exists is valid.
- `Integer` accepts digits with an optional sign, and nothing beyond `MAX_SAFE_INTEGER`.
- `Double` and `Float` accept plain decimals (`2.5`, `.5`) but **reject exponent notation** (`1e0`). `Float` also rounds to 32-bit precision and rejects values outside the float range.
- `Float.valueOf()` reads text through `Double.valueOf()`, then narrows it, so the text rules live in one place.
- **Only `Integer` is an accepted quantity.** `parseQuantity()` is gone: `HardwareSetCard.tsx` calls `Integer.valueOf()` and picks the message from the error's `reason`. The messages sit in a `Record<NumberFormatReason, string>`, so adding a new reason fails the build until it has a message.

| Typed | Reason | Message |
| --- | --- | --- |
| blank | `empty` | Quantity is required! |
| `2.5`, `5.0` | `decimal` | Quantity must be a whole number, not a decimal! |
| `1e0`, `abc` | `invalid` | Quantity must be a whole number! |
| `99999999999999999` | `outOfRange` | Quantity is too large! |
| `0`, `-3` | — | Quantity must be greater than 0! |
| more than available | — | Only N units available |

### Validated types: unchecked input is a compiler error
Each validator returns its input as a *branded* type that only it can create (the brand is an unexported `unique symbol`, so it exists only for the type checker and costs nothing at runtime):

| Validator | Returns | Only accepted by |
| --- | --- | --- |
| `validateCreds(..., "signIn")` | `SignInCredentials` | `api.login` |
| `validateCreds(..., "signUp")` | `NewUserCredentials` | `api.addUser` |
| `validateProjectID()` | `ProjectID` | `api.joinProject`, `api.createProject` (via `NewProject`) |
| `validateQuantity()` | `Quantity` | `api.checkOut`, `api.checkIn` |

Passing a raw string or `Integer` to these API calls fails `npm run build`, so input can't reach the server without going through its validator. `validateCreds` uses overloads, so sign-in checks alone can't be used to create an account. `Project` keeps a plain string ID, because it also describes what the server sends back.

### Request queue (`session.ts`)
A hashtable (`Map`) keyed by `projectID:hwSet`:
- Check-out/check-in requests for the same set run **one at a time, in order**, so rapid clicks can't race each other.
- A failed request doesn't block the next one.
- On **Sign Out** the map is wiped and any request not yet sent is cancelled, so nothing about the user or project stays in the browser.
- It never stores totals. **The database is the only record** of what each project has checked out.

### Conflict handling
A 409 means the request was valid when typed, but someone else changed the hardware set first. On a 409 or a dropped request, the hardware card re-reads that set's availability before showing the error, so the user retries against current numbers.

## Future features (written, commented out)

- **"Checked Out" stat** on each hardware card, showing the units the open project holds. The JSX in `HardwareSetCard.tsx` and its `.hw-stats-3` style in `index.css` are both commented out.
- It needs a backend endpoint that returns the project's holdings, for example a `checkedOut` field on `get_hw_info`.
- The same value would set the client-side check-in limit. Until then, only the server enforces it (409).

## Testing

`npm test` runs Vitest across 6 files: number classes, validation, errors, the API client, the request queue, and the mock API's routes. `npm run build` typechecks, and `npm run lint` runs oxlint. All three must pass before a PR.
