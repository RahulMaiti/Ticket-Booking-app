# Copilot Instructions for AI Coding Agents

## Project Overview
- **Type:** Node.js backend (Express)
- **Purpose:** Ticket booking app
- **Entry Point:** `index.js`
- **Main Dependency:** `express@^5.1.0`

## Architecture & Structure
- The app is a simple Express server, currently serving a single route (`/`) that returns `Hello World!`.
- Project folders `models/` and `routes/` exist but are empty. These are likely intended for future expansion:
  - Place data models (e.g., Mongoose schemas) in `models/`.
  - Place route handlers (e.g., `user.js`, `booking.js`) in `routes/`.
- All logic currently resides in `index.js`.

## Developer Workflows
- **Start server:** `node index.js`
- **Install dependencies:** `npm install`
- **Testing:** No tests or test framework are set up. The default `npm test` script is a placeholder.

## Project Conventions
- Use Express for all HTTP routing and middleware.
- Organize new endpoints in the `routes/` directory and import them in `index.js`.
- Place all data models in the `models/` directory.
- Use CommonJS (`require`) for imports.

## Integration Points
- No external services or databases are currently integrated.
- Add new dependencies via `npm install <package>` and update `package.json` accordingly.

## Examples
- To add a new route, create a file in `routes/` (e.g., `booking.js`), export an Express router, and import it in `index.js`.
- To add a model, create a file in `models/` (e.g., `Ticket.js`).

## Key Files
- `index.js`: Main server logic and entry point.
- `package.json`: Project metadata and dependencies.
- `models/`, `routes/`: For future expansion.

---

**Note:** Update this file as the project grows, especially when adding new workflows, conventions, or integration points.