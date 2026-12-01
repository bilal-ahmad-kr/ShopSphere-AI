# ShopSphere AI — Frontend

This directory will contain the ShopSphere AI web dashboard.

## Planned stack

- React with Vite
- Tailwind CSS
- React Router
- Redux Toolkit
- Axios (or the selected HTTP client)
- Reusable UI components and charting library

## Planned responsibilities

- Authentication screens and protected routes
- Store selection and store-aware dashboard layout
- Dashboard analytics and recent activity
- Product, category, and variant management screens
- Inventory and stock movement screens
- Order, customer, payment-status, and return screens
- Reports and AI assistant interfaces
- Role-aware navigation and action visibility

## Frontend architecture guidelines

- Keep pages, reusable components, features, hooks, services, and state organized separately.
- Keep API calls in service modules rather than embedding request logic throughout UI components.
- Treat the backend as the authority for authentication, authorization, calculations, and tenant isolation.
- Do not store API secrets in frontend environment variables. Anything exposed to the browser is public.
- Handle loading, empty, validation, and API error states consistently.

## Setup

The frontend application and its `package.json` will be created during the implementation phase. Once created, install dependencies from this directory using the package manager and scripts defined in `package.json`.

## Environment

Only public configuration such as the backend API base URL should be exposed to the frontend (for example, a Vite variable prefixed with `VITE_`). Never place the Gemini API key, MongoDB URI, JWT secret, or Cloudinary private credentials here.
