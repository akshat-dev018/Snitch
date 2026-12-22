# Snitch — E-Commerce Backend API

A RESTful e-commerce backend built with **Node.js (ESM), Express 5, MongoDB (Mongoose)** featuring JWT access/refresh token rotation, role-based access control (`user` & `seller`), product image uploads via **Multer + ImageKit**, and shopping cart management.

---

## Tech Stack

- **Runtime & Framework**: Node.js (ES Modules), Express 5
- **Database**: MongoDB with Mongoose
- **Authentication**: `jsonwebtoken` (15-min Access Token + 7-day Refresh Token rotation in `httpOnly` cookie), `bcryptjs`
- **Validation**: `express-validator`
- **Media Upload**: `multer` (memory storage, max 5 files / 1 MB each) + `@imagekit/nodejs`
- **Utilities**: `cookie-parser`, `dotenv`, `nodemon`

---

## Project Structure

```text
Snitch/
├── .env.example
├── .gitignore
├── package.json
└── server/
    ├── .gitignore
    ├── services/
    │   └── storage.service.js       # ImageKit file upload helper (uploads to /Snitch)
    └── src/
        ├── server.js                # Connects to MongoDB and starts Express on port 3000
        ├── app/
        │   └── app.js               # JSON, cookie-parser, and /api/* route mounting
        ├── config/
        │   ├── config.js            # Loads MONGO_URI, JWT secrets, IMAGEKIT_PRIVATE_KEY
        │   └── db.js                # Mongoose connection helper
        ├── models/
        │   ├── users.module.js      # User schema (email, name, passwordHash, role, refreshToken)
        │   ├── product.model.js     # Product schema (title, description, images[], price, sizes[], seller, published)
        │   └── cart.model.js        # Cart schema (user, products[{ product, quantity, size }])
        ├── middlewares/
        │   └── auth.middleware.js   # authenticate (Bearer JWT) & authenticateSeller (role === "seller")
        ├── validator/
        │   ├── auth.validator.js
        │   ├── product.validator.js
        │   └── cart.validator.js
        ├── controller/
        │   ├── auth.controller.js
        │   ├── product.controller.js
        │   └── cart.controller.js
        ├── routes/
        │   ├── auth.routes.js
        │   ├── product.routes.js
        │   └── cart.routes.js
        └── utils/
            └── auth.utils.js        # Access & refresh token sign/verify helpers
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB running locally or on Atlas
- An ImageKit account for product image uploads

### Installation & Setup

```bash
npm install
```

Create a `.env` file in the root directory based on `.env.example`:

```env
MONGO_URI=mongodb://localhost:27017/snitch
ACCESS_TOKEN_SECRET=your_access_token_secret_here
REFRESH_TOKEN_SECRET=your_refresh_token_secret_here
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key_here
```

Start the development server (runs on `http://localhost:3000`):

```bash
npm run dev
```

---

## Authentication Flow

1. **Register / Login** returns a short-lived `accessToken` (`15m`) in the JSON response and sets a `refreshToken` (`7d`) in an `httpOnly` cookie (`refreshToken`).
2. Protected endpoints require `Authorization: Bearer <accessToken>`.
3. Calling `POST /api/auth/refresh` verifies the `refreshToken` cookie against the token persisted on the user document, rotates both tokens, and invalidates the old refresh token if a mismatch is detected.
4. Seller endpoints verify `req.user.role === "seller"` via `authenticateSeller`.

---

## API Reference

### Auth (`/api/auth`)

| Method | Endpoint | Auth | Description | Body / Headers |
| --- | --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | Register a new user | `{ email, name, password }` |
| `POST` | `/api/auth/login` | Public | Login and issue access + refresh tokens | `{ email, password }` |
| `POST` | `/api/auth/refresh` | Cookie | Rotate refresh & access tokens | `refreshToken` cookie |
| `GET` | `/api/auth/getme` | Bearer | Fetch current authenticated user profile | `Authorization: Bearer <token>` |

### Products (`/api/products`)

| Method | Endpoint | Auth | Description | Payload |
| --- | --- | --- | --- | --- |
| `POST` | `/api/products` | Seller | Create a product and upload up to 5 images to ImageKit | `multipart/form-data`: `images[]`, `title`, `description`, `price` (JSON `{ amount, currency }`), `sizes` (JSON `[{ size, stock }]`) |
| `GET` | `/api/products` | Bearer | List all published products (`published: true`) | — |
| `GET` | `/api/products/seller` | Seller | List all products for seller management | — |
| `PATCH` | `/api/products/list/:id` | Seller | Publish (`published: true`) a product by MongoDB `_id` | `id` param |
| `PATCH` | `/api/products/unlist/:id` | Seller | Unpublish (`published: false`) a product by MongoDB `_id` | `id` param |

- Supported currencies: `INR`, `USD`
- Supported sizes: `XS`, `S`, `M`, `L`, `XL`, `XXL`

### Cart (`/api/cart`)

| Method | Endpoint | Auth | Description | Body |
| --- | --- | --- | --- | --- |
| `POST` | `/api/cart` | Bearer | Add a product/size to cart or increment quantity (validates stock) | `{ productId, quantity, size }` |
| `GET` | `/api/cart` | Bearer | Retrieve (or initialize) the authenticated user's cart | — |
