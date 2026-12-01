# ShopSphere AI — Backend

This directory will contain the ShopSphere AI REST API and business logic.

## Planned stack

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- JWT authentication and bcrypt password hashing
- Gemini API integration through a backend AI service

## Planned responsibilities

- Authentication, user profiles, and store membership
- Role-based access control
- Store-scoped product, category, variant, and inventory APIs
- Order, customer, payment-status, and return APIs
- Reporting and analytics endpoints
- AI product content generation and store-data assistant endpoints
- Input validation, centralized error handling, logging, and rate limiting

## Architecture and security requirements

- Every store-owned document must include a `storeId`.
- Every request must authenticate the user and verify access to the requested store.
- Never trust a `storeId`, role, price, total, or permission supplied by the client without server-side validation.
- Hash passwords with bcrypt; never store plaintext passwords.
- Validate request bodies and parameters.
- Keep secrets in backend environment variables and provide an `.env.example` without real credentials.
- Apply rate limits and usage tracking to AI endpoints.

## AI integration rules

The request flow should be:

1. Authenticate the user and authorize access to the selected store.
2. Fetch only the data that user is permitted to access.
3. Calculate exact metrics in backend/database logic.
4. Send the minimum necessary verified context to Gemini.
5. Return the model's explanation to the frontend.

The model must not invent financial or inventory figures, bypass tenant isolation, or directly execute destructive database operations. Keep the AI provider behind a service interface so the provider can be changed later.

## Setup

The Express application, `package.json`, and environment example will be added during implementation. Install dependencies from this directory after those files are created.

## Environment variables

Expected server-side configuration will include values such as `PORT`, `MONGODB_URI`, `JWT_SECRET`, `GEMINI_API_KEY`, and Cloudinary credentials. Use a local `.env` file for development and never commit it.
