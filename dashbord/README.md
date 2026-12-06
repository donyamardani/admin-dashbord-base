# Product Admin Dashboard

A React dashboard for managing products, categories, and brands.
The frontend uses Redux Toolkit, and the backend uses Express and MongoDB.

[Live demo](https://donyamardani.github.io/admin-dashbord-base/)

## Features

- View, create, and edit products, categories, and brands
- Sign in through the dashboard's authentication screens
- Connect dashboard forms and lists to the backend API

## My contribution

In this project, I implemented a well-structured routing system using Redux Toolkit and Browser Router. I managed user authentication and authorization—verifying login status and admin privileges—by storing and utilizing tokens. To ensure the codebase remains maintainable and reusable, I employed organized components, a utility file for recurring functions, and Redux stores and slices for state management. This approach helped me avoid redundant code and prevented the project from becoming bloated.

## Run locally

Clone the repository:

```bash
git clone https://github.com/donyamardani/admin-dashbord-base.git
cd admin-dashbord-base
```

Install the backend dependencies:

```bash
cd backend
npm ci
```

Configure the backend environment variables and MongoDB connection,
then run `npm run dev` from the `backend` directory.

In another terminal, open the repository root and install the frontend:

```bash
cd dashbord
npm ci
```
set `VITE_BASE_URL=http://localhost:5000/api/ and VITE_BASE_FILE=http://localhost:5000/upload/` in `dashbord/.env.local`  to your frontendAPI base URL.
Set `DATA_BASE and SERVER_URL and SMS_KEY and PORT=5000 and JWT_SECRET and FRONT_URL` in `dashbord/.env.local` to your backend API base URL.

Then run `npm run dev` from the `dashbord` directory.

for data base you must install mongocompass and in new conectione  conected to localhost://27017 to e-commerce database or new databece import data tester 
