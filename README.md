# Product Admin Dashboard

A React dashboard for managing a product catalog. The dashboard provides pages to list, create, and edit products, categories, and brands. It connects to an Express API backed by MongoDB.

[Open the live demo](https://donyamardani.github.io/admin-dashbord-base/)

## Features

- Browse products, categories, and brands in dedicated management pages.
- Create and edit catalog entries through dashboard forms.
- Sign in with a phone number and password or an SMS one-time code, depending on the account.
- Request a password reset through the SMS verification flow.

The live demo opens on the sign-in screen. An account is required to access the dashboard.

## My contribution

I organized the dashboard into nested routes for products, categories, and brands using React Router's `createHashRouter`. Each section has dedicated list, create, and edit screens under a shared dashboard layout.

I used Redux Toolkit to manage authentication state and connected it to the frontend route guards. I also used a shared API request helper and a reusable form-field hook so catalog screens could share request and form logic.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, React Router, Redux Toolkit, and Tailwind CSS |
| Backend | Node.js, Express, MongoDB, and Mongoose |
| Authentication | JWT, bcrypt, and SMS verification |
| API documentation | Swagger UI |
| Frontend deployment | GitHub Actions and GitHub Pages |

## Run locally

You'll need Git, npm, Node.js 22.12 or newer, and access to a MongoDB instance.

### 1. Start the API

```bash
git clone https://github.com/donyamardani/admin-dashbord-base.git
cd admin-dashbord-base/backend
npm ci
```

In `backend/.env`, set the following values for your local environment. Replace the sample JWT secret with a random value.

```dotenv
PORT=5001
DATA_BASE=mongodb://127.0.0.1:27017/product_admin
JWT_SECRET=replace-with-a-random-local-secret
SMS_KEY=your_sms_provider_key
SERVER_URL=for deploy
FRONT_URL=for deploy
```

```bash
npm run dev
```

The API runs on port `5001`. Open [Swagger UI](http://localhost:5001/api-docs) to inspect the available endpoints.

SMS sign-in and password recovery require a configured SMS provider through `SMS_KEY`. For password sign-in, use an account with a password configured in the database connected to this API. To populate an empty catalog, add sample data to your local MongoDB database. Example documents are available in [`backend/Seeds/`](backend/Seeds/).

### 2. Start the dashboard

In a second terminal, open the repository root and run:

```bash
cd dashbord
npm ci
```

Create `dashbord/.env.local` with these settings. Keep the trailing slash on both URLs. The API is mounted under `/api/`, and the backend serves images from its root URL.

```dotenv
VITE_BASE_URL=http://localhost:5001/api/
VITE_BASE_FILE=http://localhost:5001/
```

```bash
npm run dev
```

Open the URL Vite prints. With the default port, the dashboard is available at [http://localhost:5173/admin-dashbord-base/](http://localhost:5173/admin-dashbord-base/).

### Lint and build

From `dashbord/`, run:

```bash
npm run lint
npm run build
```

## Project structure

| Path | Purpose |
| --- | --- |
| [`dashbord/src/Route/index.jsx`](dashbord/src/Route/index.jsx) | Hash-based routes and frontend route guards |
| [`dashbord/src/Pages/`](dashbord/src/Pages/) | Catalog management screens and sign-in forms |
| [`dashbord/src/Store/Slices/AuthSlice.js`](dashbord/src/Store/Slices/AuthSlice.js) | Authentication state |
| [`dashbord/src/Hook/UseFormFields.jsx`](dashbord/src/Hook/UseFormFields.jsx) | Shared form-field logic |
| [`dashbord/src/Utils/FetchData.js`](dashbord/src/Utils/FetchData.js) | Shared API request helper |
| [`backend/Modules/`](backend/Modules/) | Express API modules |
| [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) | Frontend build and GitHub Pages deployment |
