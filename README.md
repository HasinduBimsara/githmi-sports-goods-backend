# Githmi Sports Goods Backend

Node.js and Express REST API for the Githmi Sports Goods application. The code is organized into route, controller, model, middleware, and utility modules, with MongoDB persistence through Mongoose.

## Backend structure

- `routes/` maps HTTP endpoints to controllers.
- `controllers/` contains request handling for users, products, orders, reviews, messages, notifications, and uploads.
- `models/` defines the persisted MongoDB documents.
- `middlewares/` contains authentication and authorization checks.
- `utils/` integrates supporting services such as Firebase Admin, Cloudinary, and email.

## Main API groups

- `/api/user` — account registration, login, profile, and admin user operations.
- `/api/product` — product reads and admin product management.
- `/api/order` — customer orders and admin order management.
- `/api/reviews` — review reads and authenticated review operations.
- `/api/messages` — customer messages and admin replies/status management.
- `/api/upload`, `/api/notifications`, `/api/stats` — supporting application endpoints.
- `/health` — reports application and database readiness.

Authentication and role requirements are defined per route; consult the route modules for the exact policy.

## Run locally

Requirements: Node.js and access to a MongoDB database.

```bash
npm install
npm start
```

Configure MongoDB and any required Firebase, email, Cloudinary, and frontend-origin settings using your local environment or deployment platform. Do not commit credentials or environment files. The repository ignores `.env` files; use a placeholder-only `.env.example` if documenting local configuration.

The CI workflow is in `.github/workflows/ci.yml`.