# NovaInvoice Frontend

NovaInvoice is a React and TypeScript web app for managing business entities, buyers, invoices, and FBR e-invoicing. This repository contains the frontend; the Express API lives in the sibling `NovaInvoiceBackend` repository.

## Features

- Role-aware views for developer, administrator, and client accounts.
- Dashboards, entity and buyer management, invoice creation and editing, filtering, and settings.
- Excel import for invoices and Excel exports for invoices, buyers, and entities. The invoice upload form links to the sample format at `public/DI_FORMAT.xlsx`.
- Invoice preview, PDF download, and printing.
- FBR sandbox and production invoice validation and submission through the backend.
- Light and dark themes.

## Requirements

- Node.js 18 or newer and npm.
- A running NovaInvoice backend and MongoDB database.
- A Google Gemini API key only if you use the Gemini service.

## Local setup

From this directory:

```bash
npm install
```

Create a `.env.local` file in this directory:

```dotenv
VITE_BACKEND_URL=http://localhost:5000/
GEMINI_API_KEY=your-gemini-api-key
```

`VITE_BACKEND_URL` must include the trailing slash because the frontend appends `api` to it. The Gemini key is only needed by the Gemini service; do not commit real keys.

Start the development server:

```bash
npm run dev
```

Vite serves the app at `http://localhost:4000` by default. The app uses hash-based routing, so client-side routes work without server rewrite rules.

## Other commands

```bash
npm run build    # Create the production bundle in dist/
npm run preview  # Serve the production bundle locally
```

## Project layout

| Path | Purpose |
| --- | --- |
| `pages/` | Landing, login, dashboard, entity, buyer, invoice, and settings screens |
| `components/` | Shared UI and entity, buyer, invoice, and settings dialogs |
| `hooks/` | Authentication, loading, and helper state |
| `services/` | External service clients, including Gemini |
| `axios.ts` | Backend API client; attaches the login token and selected entity |
| `types.ts` | Shared TypeScript data types |
| `public/DI_FORMAT.xlsx` | Example invoice bulk-upload workbook |

## Authentication and API

The API base URL is `${VITE_BACKEND_URL}api`. After login, the frontend stores the user token in browser local storage and sends it as a Bearer token. When an administrator selects an entity to act for, the client also sends its ID in the `X-Entity-Id` header. A `401` response clears this local session and redirects to the landing page.

Configure CORS and the backend URL for the domains used by your deployment. Frontend routes are guarded by role and selected-entity state, while the backend enforces access independently.

## Notes

- Tailwind CSS and the Plus Jakarta Sans font are loaded from CDNs in `index.html`, so the page needs network access for those assets.
- FBR API keys are entered and stored through the backend settings API; they are not frontend build-time variables.
- Keep `.env.local` and production credentials out of version control.
