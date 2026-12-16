# E-commerce Products API

A Node.js and Express REST API for querying a MongoDB product catalog.

## Features

- Product listing, search and filtering.
- Sorting by product attributes and selecting response fields.
- Pagination with page and limit query parameters.
- A sample product dataset and seed script.

## Tech stack

Node.js, Express, MongoDB, Mongoose and dotenv.

## Getting started

1. Install dependencies using `npm ci`.
2. Create a local `.env` file with your development database connection:

```dotenv
MONGODB_URL=mongodb://localhost:27017/ecommerce
PORT=5001
```

3. Start the API:

```bash
npm run start
```

For development with automatic reload, use `npm run dev`.

The optional `productDB.js` script seeds the database from `products.json`. Review its behavior before running it; use a disposable local database.

## Example requests

```text
GET /api/products
GET /api/products?company=apple&page=1&limit=5
GET /api/products?sort=price
GET /api/products?select=name,price
```

## Structure

- `app.js`: API server
- `routes/`: endpoint definitions
- `controllers/`: product query logic
- `models/`: MongoDB schema
- `db/`: database connection
- `products.json`: demo catalog

Do not commit environment files or installed dependencies.
