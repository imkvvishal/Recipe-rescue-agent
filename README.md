# 🍲 Recipe Rescue Agent

[![React](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6-646cff?logo=vite&logoColor=white)](https://vite.dev/)
[![Google Gemini](https://img.shields.io/badge/AI-Google%20Gemini-8e75b2?logo=googlegemini&logoColor=white)](https://ai.google.dev/)

**Author:** [@imkvvishal](https://github.com/imkvvishal) · **Repository:** [github.com/imkvvishal/Recipe-rescue-agent](https://github.com/imkvvishal/Recipe-rescue-agent)

Turn the ingredients you already have into a practical recipe, with allergy-aware suggestions, estimated nutrition, and ideas for reducing food waste.

Recipe Rescue Agent is a full-stack web app with a React interface and a small Express API. It sends a user's ingredients and optional dietary constraints to Google Gemini for a structured recipe analysis. If the Gemini request fails, the server can return a locally generated, rule-based fallback instead.

> **Important:** Allergy checks and nutrition values are estimates, not medical or dietary guarantees. Always check product labels, cross-contact risks, and authoritative nutrition information before cooking or serving food.

## The problem

Good ingredients are often discarded because it is hard to decide what to cook with an incomplete pantry. Recipe Rescue Agent helps users start with what is on hand, see which additional ingredients a recipe may need, and consider allergy constraints and leftover storage while planning a meal.

## Features

- **Ingredient-based recipe suggestions** with preparation steps, prep and cook times, servings, difficulty, and an estimated ingredient-match percentage.
- **Missing ingredient list** to distinguish pantry items from suggested additions.
- **Allergy and dietary analysis** with a `SAFE`, `WARNING`, or `UNSAFE` result, flagged ingredients, and suggested substitutions.
- **Nutrition estimates** for calories per serving, protein, carbohydrates, fat, and fiber, plus a nutrition tip and possible healthier substitutions.
- **Food-waste guidance** including a score or grade, an expiration-priority note, a preservation tip, and a zero-waste suggestion.
- **Three example presets** to populate the form with sample ingredients and constraints.
- **Input validation**, a backend health indicator, clear/reset controls, and a loading state.
- **Local fallback responses** based on embedded recipes and simple matching/allergy rules when the Gemini request fails.

### How the AI workflow works

The four culinary roles—ingredient matching, allergy checking, nutrition advice, and food-waste reduction—are instructions in **one Gemini prompt and one model request**. The server asks for JSON in a defined response schema. They are not four separately deployed agents or parallel model calls. The multi-step loading animation in the interface is a presentation sequence, not a live view of independent agent execution.

The local fallback is a best-effort demo mode, not a replacement for the Gemini response: it matches against a small set of embedded recipes, or synthesizes a basic recipe when no match is found. Its allergy checks use simple keyword rules and are not comprehensive.

## Tech stack

| Area | Libraries and versions declared in `package.json` |
| --- | --- |
| User interface | React `^19.0.1`, React DOM `^19.0.1`, TypeScript `~5.8.2`, Vite `^6.2.3` |
| Styling | Tailwind CSS `^4.1.14`, `@tailwindcss/vite` `^4.1.14` |
| Icons | Lucide React `^0.546.0` |
| Server | Express `^4.21.2`, Node.js (version is not pinned in `package.json`) |
| Gemini integration | `@google/genai` `^2.4.0`; model ID in `server.ts`: `gemini-3.5-flash` |
| Development and build | `tsx` `^4.21.0`, esbuild `^0.25.0`, `@vitejs/plugin-react` `^5.0.4` |
| Environment configuration | dotenv `^17.2.3` |

## Architecture

```mermaid
flowchart LR
    U[User] --> UI[React + TypeScript UI]
    UI -->|GET /api/health<br/>POST /api/recipe-rescue| API[Express server<br/>port 3000]
    API --> V{Validate ingredients}
    V -->|valid| G[One schema-constrained<br/>Gemini request]
    G -->|success| R[Structured recipe analysis]
    G -->|request or response failure| F[Local recipe matcher<br/>and rule-based fallback]
    V -->|invalid| E[HTTP 400 error]
    F --> R
    R --> UI
    E --> UI
    API -. Development .-> DEV[Vite middleware]
    API -. Production .-> STATIC[Built static frontend]
```

In development, Express serves the Vite middleware and handles API requests in the same process. In production, the built frontend is served as static files by Express, alongside the API.

## Requirements

- Node.js (Node.js 20 LTS is recommended)
- npm
- A Google Gemini API key for live AI-generated responses. The app can still start without a key; recipe requests then use the local fallback when the Gemini client cannot be initialized.

## Installation and setup

### 1. Get the project

```bash
git clone https://github.com/imkvvishal/Recipe-rescue-agent.git
cd Recipe-rescue-agent
```

Or download/clone your own fork and change the repository URL as appropriate.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the environment

Copy the safe placeholder template and edit the local `.env` file:

**PowerShell**

```powershell
Copy-Item .env.example .env
notepad .env
```

**macOS / Linux**

```bash
cp .env.example .env
```

The server prefers `GEMINI_API_KEY1` over `GEMINI_API_KEY`. Replace the `MY_GEMINI_API_KEY_1` placeholder in `GEMINI_API_KEY1` with your key. If you prefer the other variable, remove the placeholder value from `GEMINI_API_KEY1` and set `GEMINI_API_KEY` instead:

```dotenv
GEMINI_API_KEY1=your_private_api_key
# Alternatively, use GEMINI_API_KEY=your_private_api_key
```

Keep real keys only in your local `.env` or your deployment provider's secret manager—never commit or paste them into source code. The repository's `.gitignore` excludes `.env*` files other than `.env.example`.

The template also contains an `APP_URL` placeholder for the hosting environment; the current server code does not read or require `APP_URL`.

## Run the application

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The server uses port `3000` and starts Vite in middleware mode.

### Production build and run

Build the frontend and bundled server:

```bash
npm run build
```

Then start the built server with production mode enabled.

**PowerShell**

```powershell
$env:NODE_ENV = "production"
npm start
```

**macOS / Linux**

```bash
NODE_ENV=production npm start
```

The production server serves the frontend build from `dist/` and listens on port `3000`.

### Type-check

```bash
npm run lint
```

This script runs `tsc --noEmit`. There is currently no test script configured in `package.json`.

## API

The Express server exposes two routes. These endpoints are intended for the app's same-origin frontend.

### `GET /api/health`

Returns basic server status and whether either Gemini key variable is configured. It does not return the key itself.

Example response:

```json
{
  "status": "ok",
  "message": "RecipeRescue multi-agent orchestration backend is online and fully connected.",
  "timestamp": "2025-01-01T12:00:00.000Z",
  "apiKeysConfigured": true
}
```

### `POST /api/recipe-rescue`

Accepts an ingredient list and an optional allergy/dietary constraint string.

Request:

```json
{
  "ingredients": "spinach, eggs, tomatoes",
  "allergies": "peanut allergy"
}
```

`ingredients` must be a string with at least three characters and contain at least one English letter. Invalid input returns HTTP `400` with an `error` message. `allergies` is optional.

Successful responses contain:

```json
{
  "success": true,
  "recipe": {
    "recipeName": "Example dish",
    "ingredientsList": [],
    "instructions": [],
    "prepTime": "10 mins",
    "cookTime": "20 mins",
    "servings": "2",
    "difficultyLevel": "Easy",
    "matchPercentage": 80,
    "missingIngredients": []
  },
  "allergyAnalysis": {
    "status": "SAFE",
    "warningMessage": "Example assessment",
    "substitutions": [],
    "unsafeIngredientsFlagged": []
  },
  "nutritionAdvisor": {
    "caloriesPerServing": "350 kcal",
    "macronutrients": {
      "protein": "20g",
      "carbs": "35g",
      "fat": "12g",
      "fiber": "5g"
    },
    "nutritionTip": "Example tip",
    "healthierSubstitutions": []
  },
  "foodWasteAnalysis": {
    "foodWasteScore": "A",
    "expirationPriorityNote": "Example note",
    "preservationTip": "Example tip",
    "sustainabilityTip": "Example tip"
  }
}
```

When the server uses its local fallback, the response also includes `"isFallback": true` and a `"fallbackReason"`. If both the Gemini call and the fallback fail, the route returns HTTP `500`.

## Screenshots

Replace these placeholders with screenshots of the running application. Add the image files at the matching paths (or update the links).

| Main screen | Recipe results |
| --- | --- |
| ![Recipe Rescue Agent main screen placeholder](docs/screenshots/main-screen.png) | ![Recipe Rescue Agent results placeholder](docs/screenshots/recipe-results.png) |

| Allergy, nutrition, and sustainability details |
| --- |
| ![Recipe Rescue Agent analysis cards placeholder](docs/screenshots/analysis-cards.png) |

## Project structure

```text
.
├── src/
│   ├── App.tsx          # Main React interface and API interactions
│   ├── index.css        # Tailwind CSS entry point
│   ├── main.tsx         # React application bootstrap
│   └── types.ts         # Recipe and analysis response types
├── .env.example         # Safe environment-variable template
├── .gitignore           # Ignores local environment files and generated output
├── index.html           # Vite HTML entry point
├── metadata.json        # App metadata
├── server.ts            # Express API, Gemini request, and local fallback
├── package.json         # Dependencies and npm scripts
├── tsconfig.json        # TypeScript configuration
└── vite.config.ts       # Vite and Tailwind configuration
```

## Possible future enhancements

These are ideas, not features currently implemented:

- Add automated tests for API validation, Gemini responses, and fallback behavior.
- Improve fallback recipe coverage and allergy matching, including explicit warnings about cross-contact and ingredient-label verification.
- Add persistent recipe history, saved favorites, and shareable recipe links.
- Allow users to filter by cuisine, equipment, cooking time, or additional dietary preferences.
- Add nutrition data from a verified data source and label all AI-generated estimates more prominently.
- Add configurable server ports and deployment-specific setup documentation.

## Contributing

Contributions and bug reports are welcome:

1. Fork the repository and create a focused branch.
2. Make a change that matches the existing TypeScript and React patterns.
3. Run `npm run lint` and `npm run build`.
4. Describe the change and any manual testing in your pull request.

For behavior changes, please include a focused test when practical; automated tests are not currently configured in this repository.

## Security and responsible use

- The Gemini key is read by the Express server; do not place it in frontend code, screenshots, issue reports, or commits. The health endpoint reports only whether a key is configured, never its value.
- `.env.example` contains placeholders. Use a local `.env` for a real key; `.gitignore` excludes `.env` files while allowing `.env.example` to be tracked.
- Allergy flags, substitutions, recipe instructions, and nutrition values are generated or heuristic guidance. They are not a substitute for ingredient-label checks, cross-contact controls, professional medical advice, or verified nutrition data.
- The local fallback uses a small embedded recipe list and keyword rules. Its allergy checks are limited and should not be treated as a complete allergen screening system.

## Author and repository

- **Author:** [Vishal (@imkvvishal)](https://github.com/imkvvishal)
- **GitHub repository:** [imkvvishal/Recipe-rescue-agent](https://github.com/imkvvishal/Recipe-rescue-agent)

